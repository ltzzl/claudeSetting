---
name: setup-py-server
description: 在目标机上新建 testServer.py（SSH heredoc 写入）、启动服务、建立 SSH 隧道。由 ensure-py-server 在文件不存在时调用。
argument-hint: ""
allowed-tools: Bash
---

从 memory 读取目标机信息，在目标机上写出 py 服务器程序并启动。

---

## 步骤 1：读取目标机信息

```bash
MEMORY_FILE="$HOME/.claude/projects/-home-xwk-workspace-refactui-EndoScopeEVP-2000/memory/project_deploy_target.md"
MEMORY_LINE=$(grep '目标机 IP' "$MEMORY_FILE" 2>/dev/null | head -1)
TARGET_IP=$(echo "$MEMORY_LINE" | grep -oP '(?<=IP：`)[^`]+')
TARGET_PASS=$(echo "$MEMORY_LINE" | grep -oP '(?<=密码：`)[^`]+')
TUNNEL_PORT=18080
REMOTE_SERVER="/home/root/EndopPro/testServer.py"
echo "目标机: $TARGET_IP"
```

---

## 步骤 2：通过 SSH heredoc 在目标机写出 testServer.py

```bash
sshpass -p "$TARGET_PASS" ssh -o StrictHostKeyChecking=no root@$TARGET_IP 'bash -s' << 'ENDSSH'
mkdir -p /home/root/EndopPro
cat > /home/root/EndopPro/testServer.py << 'PYEOF'
#!/usr/bin/env python3
from http.server import BaseHTTPRequestHandler, HTTPServer
import json, subprocess, os

class H(BaseHTTPRequestHandler):
    def log_message(self, f, *a): pass

    def do_GET(self):
        if self.path == '/health':
            self._j(200, {"status": "ok"})
        elif self.path.startswith('/readfile'):
            p = self._q('path')
            if not p: self._j(400, {"error": "missing path"}); return
            try:
                self._j(200, {"status": "ok", "content": open(p, errors='replace').read()})
            except Exception as e: self._j(500, {"error": str(e)})
        else:
            self._j(200, {"status": "ok"})

    def do_POST(self):
        n = int(self.headers.get('Content-Length', 0))
        body = json.loads(self.rfile.read(n))
        if self.path == '/exec':
            try:
                r = subprocess.run(body.get('cmd',''), shell=True, capture_output=True, timeout=60)
                self._j(200, {"status":"ok","stdout":r.stdout.decode(errors='replace'),
                              "stderr":r.stderr.decode(errors='replace'),"returncode":r.returncode})
            except subprocess.TimeoutExpired:
                self._j(200, {"status":"ok","stdout":"","stderr":"timeout","returncode":-1})
            except Exception as e: self._j(500, {"error": str(e)})
        elif self.path.startswith('/upload'):
            d = self._q('dest')
            if not d: self._j(400, {"error": "missing dest"}); return
            try:
                data = self.rfile.read(n - n + int(self.headers.get('Content-Length',0)))
                os.makedirs(os.path.dirname(d), exist_ok=True)
                open(d,'wb').write(data); os.chmod(d, 0o755)
                self._j(200, {"status":"ok","dest":d,"size":len(data)})
            except Exception as e: self._j(500, {"error": str(e)})
        else: self._j(404, {"error": "not found"})

    def _j(self, code, obj):
        b = json.dumps(obj, ensure_ascii=True).encode()
        self.send_response(code)
        self.send_header('Content-Type','application/json')
        self.send_header('Content-Length', len(b))
        self.end_headers(); self.wfile.write(b)

    def _q(self, key):
        from urllib.parse import urlparse, parse_qs
        v = parse_qs(urlparse(self.path).query).get(key,[])
        return v[0] if v else None

if __name__ == '__main__':
    HTTPServer(('127.0.0.1', 8080), H).serve_forever()
PYEOF
chmod +x /home/root/EndopPro/testServer.py
ENDSSH
echo "✅ testServer.py 已写入目标机"
```

---

## 步骤 3：启动服务并建立 SSH 隧道

```bash
sshpass -p "$TARGET_PASS" ssh -o StrictHostKeyChecking=no root@$TARGET_IP \
  "pkill -f 'python3 testServer.py' 2>/dev/null; cd /home/root/EndopPro && nohup python3 testServer.py > /dev/null 2>&1 &"
pkill -f "ssh.*${TUNNEL_PORT}:127.0.0.1:8080" 2>/dev/null
sshpass -p "$TARGET_PASS" ssh -o StrictHostKeyChecking=no \
  -NL ${TUNNEL_PORT}:127.0.0.1:8080 root@$TARGET_IP &
for i in $(seq 10); do
  netstat -tlnp 2>/dev/null | grep -q ":${TUNNEL_PORT}" && break; sleep 0.5
done
STATUS=$(curl -s --noproxy '127.0.0.1' --connect-timeout 2 \
  http://127.0.0.1:${TUNNEL_PORT}/health 2>/dev/null \
  | python3 -c "import sys,json; print(json.load(sys.stdin).get('status',''))" 2>/dev/null)
[ "$STATUS" = "ok" ] && echo "✅ 服务器就绪" || { echo "❌ 服务器不可用"; exit 1; }
```
