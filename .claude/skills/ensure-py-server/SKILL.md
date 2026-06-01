---
name: ensure-py-server
description: 确认目标机 py 服务器可用：health check → 文件检查 → 按需重启或调用 setup-py-server，输出 DEPLOY_VARS
argument-hint: ""
allowed-tools: Bash, Skill
---

执行以下步骤确保目标机 py 服务器可用。

---

## 步骤 1：读取目标机信息，检查隧道

```bash
MEMORY_FILE="$HOME/.claude/projects/-home-xwk-workspace-refactui-EndoScopeEVP-2000/memory/project_deploy_target.md"
MEMORY_LINE=$(grep '目标机 IP' "$MEMORY_FILE" 2>/dev/null | head -1)
TARGET_IP=$(echo "$MEMORY_LINE" | grep -oP '(?<=IP：`)[^`]+')
TARGET_PASS=$(echo "$MEMORY_LINE" | grep -oP '(?<=密码：`)[^`]+')
TUNNEL_PORT=18080

[ -z "$TARGET_IP" ] || [ -z "$TARGET_PASS" ] && { echo "❌ 未找到目标机 IP 或密码"; exit 1; }

STATUS=$(curl -s --noproxy '127.0.0.1' --connect-timeout 1 \
  http://127.0.0.1:${TUNNEL_PORT}/health 2>/dev/null \
  | python3 -c "import sys,json; print(json.load(sys.stdin).get('status',''))" 2>/dev/null)

echo "目标机: $TARGET_IP  隧道状态: ${STATUS:-不可用}"
```

若 `STATUS` 为 `ok`，跳过步骤 2 和 3，直接输出变量。

---

## 步骤 2：隧道不可用时，SSH 确认文件是否存在

```bash
EXISTS=$(sshpass -p "$TARGET_PASS" ssh -o StrictHostKeyChecking=no root@$TARGET_IP \
  "[ -f /home/root/EndopPro/testServer.py ] && echo yes || echo no" 2>/dev/null)
echo "testServer.py 存在: $EXISTS"
```

- 若 `EXISTS=yes`：执行步骤 3（重启）
- 若 `EXISTS=no`：调用 `setup-py-server` skill，成功后跳到输出变量

---

## 步骤 3：文件存在，重启服务并重建隧道

```bash
sshpass -p "$TARGET_PASS" ssh -o StrictHostKeyChecking=no root@$TARGET_IP \
  "pkill -f 'python3 testServer.py' 2>/dev/null; cd /home/root/EndopPro && nohup python3 testServer.py > /dev/null 2>&1 &"
pkill -f "ssh.*${TUNNEL_PORT}:127.0.0.1:8080" 2>/dev/null
sshpass -p "$TARGET_PASS" ssh -o StrictHostKeyChecking=no \
  -NL ${TUNNEL_PORT}:127.0.0.1:8080 root@$TARGET_IP &
sleep 1
STATUS=$(curl -s --noproxy '127.0.0.1' --connect-timeout 2 \
  http://127.0.0.1:${TUNNEL_PORT}/health 2>/dev/null \
  | python3 -c "import sys,json; print(json.load(sys.stdin).get('status',''))" 2>/dev/null)
[ "$STATUS" = "ok" ] && echo "✅ 服务器就绪" || { echo "❌ 重启后仍不可用"; exit 1; }
```

---

## 输出变量

```bash
echo "===DEPLOY_VARS==="
echo "TARGET_IP=$TARGET_IP"
echo "TARGET_PASS=$TARGET_PASS"
echo "TUNNEL_PORT=$TUNNEL_PORT"
echo "================="
```
