---
name: deploy-module
description: 编译指定模块（uiscreen/ai4kui/network）并通过 py 服务器部署到目标机
argument-hint: "<module> — uiscreen | ai4kui | network"
allowed-tools: Bash, Skill
---

按 $1 选择模块，执行编译→停服→上传→启动→PID 轮询→日志验证。

## 步骤 0：按模块载入配置

```bash
MODULE="$1"
case "$MODULE" in
  uiscreen) BIN=uiscreen; SUBDIR=uiscreen_arm_build; TAG='[ui]';
            LOG_DIR=/run/media/sda/log/uiscreen; LOG_PRIMARY='uiqml*'; LOG_FALLBACK=uiscreen.INFO;
            SUCCESS='Load success'; MODE=qml; BUILD_ARG=uiscreen ;;
  ai4kui)   BIN=ai4kui; SUBDIR=ai4kui_arm_build; TAG='[ai4kui]';
            LOG_DIR=/run/media/sda/log/ai4kui; LOG_PRIMARY='*qml*'; LOG_FALLBACK=ai4kui.INFO;
            SUCCESS='Load success'; MODE=qml; BUILD_ARG=ai4kui ;;
  network)  BIN=endonetwork; SUBDIR=network_arm_build; TAG='[net]';
            LOG_DIR=/run/media/sda/log/network; LOG_FILE=endonetwork.INFO;
            SUCCESS='UIProxyModule start work normal'; MODE=direct; BUILD_ARG=network ;;
  *) echo "❌ 未知模块: $MODULE（支持 uiscreen/ai4kui/network）"; exit 1 ;;
esac
```

## 步骤 1：确保 py 服务器就绪

调用 `ensure-py-server` skill；从其输出的 `===DEPLOY_VARS===` 块读取 `TARGET_IP`/`TARGET_PASS`/`TUNNEL_PORT`。失败则终止。

## 步骤 2：编译

```bash
cd /home/xwk/workspace/refactui/EndoScopeEVP_2000
BUILD_OUT=$(./ESEvp_jetson_build.sh $BUILD_ARG 2>&1); RC=$?
if [ $RC -eq 0 ]; then echo "✅ 编译成功";
else echo "$BUILD_OUT" | grep -iE 'error:|undefined|cannot|fatal' | tail -20; echo "❌ 编译失败 (exit=$RC)"; exit 1; fi
```

## 步骤 3-5：停服 / 上传 / 启动（共享辅助函数）

```bash
_exec() { curl -s --noproxy '127.0.0.1' -X POST http://127.0.0.1:${TUNNEL_PORT}/exec \
  -H 'Content-Type: application/json' -d "{\"cmd\": $1}"; }
_out() { python3 -c "import sys,json; print(json.load(sys.stdin)['stdout'].strip())"; }
_rc()  { python3 -c "import sys,json; print(json.load(sys.stdin)['returncode'])"; }
_L()   { _exec "\"echo '[$(date +%T)] $TAG $*' >> /run/media/sda/log/deploy.log\"" > /dev/null; }

# 3) stop_show
RC=$(_exec '"bash /home/root/stop_show.sh"' | _rc)
echo "stop_show 返回码: $RC"; _L "step3 rc=$RC"

# 4) 上传二进制
RESP=$(curl -s --noproxy '127.0.0.1' -X POST \
  "http://127.0.0.1:${TUNNEL_PORT}/upload?dest=/home/root/EndopPro/$BIN" \
  --data-binary @/home/xwk/workspace/refactui/EndoScopeEVP_2000/build/$SUBDIR/$BIN)
SIZE=$(echo "$RESP" | python3 -c "import sys,json; print(json.load(sys.stdin).get('size','?'))" 2>/dev/null)
echo "上传完成: $SIZE bytes"; _L "step4 ${SIZE}B"

# 5) 启动 endop_work.sh（fire & forget）
BEFORE=$(date +%s)
_exec '"setsid bash /home/root/endop_work.sh > /dev/null 2>&1 &"' > /dev/null
_L "step5 triggered"
```

## 步骤 5.5：轮询进程 PID

```bash
PID=""
for i in $(seq 20); do
  PID=$(_exec "\"pgrep -x $BIN | head -1\"" | _out)
  [ -n "$PID" ] && { echo "✅ $BIN PID=$PID"; _L "step5.5 pid=$PID"; break; }
  echo "等待启动... ($i/20)"; sleep 1
done
[ -z "$PID" ] && { _L "timeout"; echo "❌ 未启动，终止"; exit 1; }
```

## 步骤 6：日志验证（按 MODE 分支）

**MODE=qml**（uiscreen / ai4kui）：3 次轮询，每次间隔 10 秒，优先查 qml 日志，回退到 INFO：

```bash
if [ "$MODE" = "qml" ]; then
  FOUND=""
  for a in $(seq 3); do
    sleep 10; echo "查找日志 ($a/3)..."
    LOGFILE=$(_exec "\"ls -t $LOG_DIR/$LOG_PRIMARY 2>/dev/null | head -1\"" | _out)
    [ -z "$LOGFILE" ] && LOGFILE=$(_exec "\"ls -t $LOG_DIR/$LOG_FALLBACK 2>/dev/null | head -1\"" | _out)
    [ -z "$LOGFILE" ] && continue
    echo "日志文件: $LOGFILE"
    R=$(_exec "\"grep -q '$SUCCESS' '$LOGFILE' && echo 1 || echo 0\"" | _out)
    [ "$R" = "1" ] && { echo "✅ 搜索到 $SUCCESS"; _L "step6 ok"; FOUND=1; break; }
  done
  [ -z "$FOUND" ] && { echo "❌ 3 次查找均未找到 $SUCCESS"; _L "step6 fail"; }
fi
```

**MODE=direct**（network）：先等 mtime 刷新，再轮询成功关键字：

```bash
if [ "$MODE" = "direct" ]; then
  LOGPATH="$LOG_DIR/$LOG_FILE"
  for i in $(seq 30); do
    MTIME=$(_exec "\"stat -c %Y '$LOGPATH' 2>/dev/null\"" | _out 2>/dev/null)
    [ -n "$MTIME" ] && [ "$MTIME" -gt "$BEFORE" ] 2>/dev/null && { echo "✅ 日志已刷新"; break; }
    echo "等待日志... ($i/30)"; sleep 1
  done
  FOUND=""
  for i in $(seq 30); do
    FOUND=$(_exec "\"grep -c '$SUCCESS' '$LOGPATH' 2>/dev/null\"" | _out 2>/dev/null)
    if [ -n "$FOUND" ] && [ "$FOUND" != "0" ]; then
      echo "✅ 初始化完成"
      _exec "\"tail -10 '$LOGPATH'\"" | python3 -c "import sys,json; print(json.load(sys.stdin)['stdout'])"
      _L "step6 ok"; break
    fi
    echo "等待初始化... ($i/30)"; sleep 1
  done
  [ -z "$FOUND" ] || [ "$FOUND" = "0" ] && echo "⚠️ 超时，请手动检查日志"
fi
```

## 完成

输出部署结果摘要，标注日志中的成功关键字或任何 `Error` / `failed` / `unavailable`。
