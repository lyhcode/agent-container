# Host Bridge：容器與 Host 的 IPC 通訊

## 概述

Host Bridge 是一組 shim 腳本和 daemon，讓 container 內的程式可以與 host macOS 互動。透過 shared volume（`/tmp/host-open`）進行 IPC 通訊。

核心元件：

| 元件 | 位置 | 用途 |
|------|------|------|
| `open` shim | container `/usr/local/bin/open` | 在 host 瀏覽器開啟 URL |
| `xdg-open` shim | container `/usr/local/bin/xdg-open` | `open` 的 symlink |
| `xclip` shim | container `/usr/local/bin/xclip` | 讀取 host 剪貼簿（文字 + 圖片） |
| `host-open-watcher.sh` | host 腳本 | 監聽 IPC 目錄，處理請求 |
| `oauth-port-forward.py` | host 腳本 | OAuth callback TCP port forward |

## IPC 通訊機制

```
Container                    Shared Volume              Host
─────────                    ─────────────              ────
open "https://..."    →  寫入 .req 檔案      →  host-open-watcher.sh
                                                  讀取 → /usr/bin/open URL
                                                  偵測 OAuth → 啟動 port forward

xclip -o -t image/png →  寫入 .clipboard-req  →  host-open-watcher.sh
                         等待 .clipboard-resp  ←  osascript 讀取剪貼簿
```

Shared volume 掛載：
```yaml
volumes:
  - /tmp/${PROJECT_NAME}-host-open:/tmp/host-open
```

## open shim（容器端）

安裝在 Dockerfile 中：

```dockerfile
# Host-forwarding shims: open, xdg-open proxy to host macOS via shared volume IPC
RUN printf '#!/bin/sh\n\
if [ -z "$1" ]; then echo "Usage: open <url|file>" >&2; exit 1; fi\n\
mkdir -p /tmp/host-open\n\
echo "$*" > "/tmp/host-open/$(date +%%s%%N).req"\n' > /usr/local/bin/open && \
    chmod +x /usr/local/bin/open && \
    ln -sf /usr/local/bin/open /usr/local/bin/xdg-open
```

**原理：**
1. 將 URL 寫入 `/tmp/host-open/<timestamp>.req` 檔案
2. Host watcher 偵測到 `.req` 檔案後呼叫 macOS 的 `/usr/bin/open`
3. Claude Code 的 OAuth 流程呼叫 `open` 時，會自動在 host 瀏覽器開啟驗證頁面

## xclip shim（容器端）

完整腳本：

```bash
#!/bin/bash
# xclip shim: proxies clipboard read requests to host macOS via shared volume IPC.
# Only handles read operations (-o); write operations are silently ignored.
set -euo pipefail

IPC_DIR="/tmp/host-open"
TIMEOUT=5  # seconds

# ── Parse arguments ──────────────────────────────────────────────────
SELECTION=""
TARGET=""
OUTPUT=false

while [[ $# -gt 0 ]]; do
  case "$1" in
    -selection) SELECTION="${2:-}"; shift 2 ;;
    -t)         TARGET="${2:-}";    shift 2 ;;
    -o)         OUTPUT=true;        shift ;;
    -version)   echo "xclip shim (host-clipboard-proxy)"; exit 0 ;;
    *)          shift ;;
  esac
done

# Only handle read operations (clipboard output)
if [[ "$OUTPUT" != "true" ]]; then
  exit 0
fi

mkdir -p "$IPC_DIR"
REQ_ID="$(date +%s%N)-$$"

# ── Determine request type ───────────────────────────────────────────
if [[ "$TARGET" == "TARGETS" ]]; then
  REQ_TYPE="targets"
elif [[ "$TARGET" == image/* ]]; then
  REQ_TYPE="image"
elif [[ "$TARGET" == "text/plain" || "$TARGET" == "UTF8_STRING" || "$TARGET" == "STRING" || -z "$TARGET" ]]; then
  REQ_TYPE="text"
else
  REQ_TYPE="text"
fi

# ── Send request and wait for response ───────────────────────────────
echo "$REQ_TYPE" > "$IPC_DIR/$REQ_ID.clipboard-req"

RESP_FILE="$IPC_DIR/$REQ_ID.clipboard-resp"
MAX_TICKS=$(( TIMEOUT * 10 ))  # 0.1s per tick
TICK=0
while [[ $TICK -lt $MAX_TICKS ]]; do
  if [[ -f "$RESP_FILE" ]]; then
    cat "$RESP_FILE"
    rm -f "$RESP_FILE"
    exit 0
  fi
  sleep 0.1
  TICK=$(( TICK + 1 ))
done

# Timeout — clean up and fail silently
rm -f "$IPC_DIR/$REQ_ID.clipboard-req"
exit 1
```

**支援的剪貼簿格式：**
- `TARGETS` — 列出可用格式
- `image/png`、`image/*` — 圖片（PNG/TIFF）
- `text/plain`、`UTF8_STRING`、`STRING` — 文字

**Claude Code 圖片貼上流程：**
1. 使用者在 macOS 複製圖片（截圖、從網頁複製等）
2. Claude Code 呼叫 `xclip -selection clipboard -t TARGETS -o` 檢查格式
3. Claude Code 呼叫 `xclip -selection clipboard -t image/png -o` 取得圖片
4. xclip shim 寫入 `.clipboard-req`，等待 `.clipboard-resp`
5. Host watcher 用 `osascript` 讀取 macOS 剪貼簿並回傳

## host-open-watcher.sh（Host 端）

完整腳本：

```bash
#!/usr/bin/env bash
# Host-side watcher: monitors /tmp/${PROJECT_NAME}-host-open for request files
# from the dev container and handles them on the macOS host.
#
# Supported requests:
#   *.req             — run `open <content>` (URLs, files)
#   *.clipboard-req   — proxy clipboard read (targets, image, text)
#
# Environment:
#   CONTAINER_NAME    — Docker container name (for OAuth port forwarding)
set -euo pipefail

WATCH_DIR="/tmp/${PROJECT_NAME}-host-open"
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
LOG_FILE="$WATCH_DIR/watcher.log"
mkdir -p "$WATCH_DIR"

log() {
  local msg="[$(date +%H:%M:%S)] $*"
  echo "$msg" >> "$LOG_FILE"
  echo "$msg" >&2 2>/dev/null || true
}

cleanup() {
  jobs -p 2>/dev/null | xargs kill 2>/dev/null || true
  log "Host watcher stopped."
  exit 0
}
trap cleanup INT TERM

# ── OAuth helpers ────────────────────────────────────────────────────

extract_oauth_port() {
  local url="$1"
  echo "$url" | sed -n 's/.*redirect_uri=http%3A%2F%2Flocalhost%3A\([0-9]*\).*/\1/p'
}

start_oauth_forward() {
  local port="$1"
  if [ -z "${CONTAINER_NAME:-}" ]; then
    log "[oauth] WARNING: CONTAINER_NAME not set, cannot forward port $port"
    return 1
  fi
  python3 "$SCRIPT_DIR/oauth-port-forward.py" "$port" "$CONTAINER_NAME" >> "$LOG_FILE" 2>&1 &
  log "[oauth] Port forward: host:$port -> container:$port (PID $!)"
}

# ── Clipboard helpers ────────────────────────────────────────────────

clipboard_has_image() {
  osascript -e 'clipboard info' 2>/dev/null | grep -q '«class PNGf»\|«class TIFF»'
}

clipboard_save_image() {
  local dest="$1"
  osascript -e '
    set pngData to the clipboard as «class PNGf»
    set filePath to (POSIX file "'"$dest"'")
    set fileRef to open for access filePath with write permission
    set eof fileRef to 0
    write pngData to fileRef
    close access fileRef
  ' 2>/dev/null
  [[ -s "$dest" ]] && return 0

  local tiff_tmp="${dest}.tiff"
  osascript -e '
    set tiffData to the clipboard as «class TIFF»
    set filePath to (POSIX file "'"$tiff_tmp"'")
    set fileRef to open for access filePath with write permission
    set eof fileRef to 0
    write tiffData to fileRef
    close access fileRef
  ' 2>/dev/null
  if [[ -s "$tiff_tmp" ]]; then
    sips -s format png "$tiff_tmp" --out "$dest" &>/dev/null
    rm -f "$tiff_tmp"
    [[ -s "$dest" ]] && return 0
  fi
  return 1
}

# ── Main loop ────────────────────────────────────────────────────────

OAUTH_FORWARDED_PORTS=""

log "Host watcher started. Watching $WATCH_DIR"
[ -n "${CONTAINER_NAME:-}" ] && log "  Container: $CONTAINER_NAME (OAuth port-forward enabled)"

while true; do
  # ── Handle `open` requests ──────────────────────────────────────
  for f in "$WATCH_DIR"/*.req; do
    [ -f "$f" ] 2>/dev/null || continue
    target=$(cat "$f" 2>/dev/null || true)
    rm -f "$f"
    if [ -n "$target" ]; then
      oauth_port=$(extract_oauth_port "$target")
      if [ -n "$oauth_port" ]; then
        case " $OAUTH_FORWARDED_PORTS " in
          *" $oauth_port "*)
            log "[open] OAuth URL (port $oauth_port already forwarded, skipping)"
            ;;
          *)
            log "[open] OAuth URL detected (callback port: $oauth_port)"
            start_oauth_forward "$oauth_port" || true
            OAUTH_FORWARDED_PORTS="$OAUTH_FORWARDED_PORTS $oauth_port"
            sleep 0.5
            ;;
        esac
      fi
      log "[open] $target"
      /usr/bin/open "$target" &
    fi
  done

  # ── Handle clipboard requests ───────────────────────────────────
  for f in "$WATCH_DIR"/*.clipboard-req; do
    [ -f "$f" ] 2>/dev/null || continue
    req_type=$(cat "$f" 2>/dev/null || true)
    req_id=$(basename "$f" .clipboard-req)
    rm -f "$f"

    resp_file="$WATCH_DIR/$req_id.clipboard-resp"
    tmp_file="${resp_file}.tmp"

    case "$req_type" in
      targets)
        {
          echo "TARGETS"
          if clipboard_has_image; then
            echo "image/png"
          fi
          echo "text/plain"
          echo "UTF8_STRING"
          echo "STRING"
        } > "$tmp_file"
        mv "$tmp_file" "$resp_file"
        log "[clipboard] TARGETS query"
        ;;
      image)
        if clipboard_save_image "$tmp_file"; then
          mv "$tmp_file" "$resp_file"
          log "[clipboard] image extracted ($(wc -c < "$resp_file") bytes)"
        else
          touch "$resp_file"
          log "[clipboard] no image on clipboard"
        fi
        ;;
      text)
        pbpaste > "$tmp_file" 2>/dev/null || true
        mv "$tmp_file" "$resp_file"
        log "[clipboard] text extracted"
        ;;
      *)
        touch "$resp_file"
        log "[clipboard] unknown request: $req_type"
        ;;
    esac
  done

  sleep 0.1
done
```

## oauth-port-forward.py（Host 端）

OAuth 驗證流程需要 port forwarding：

1. Claude Code 在 container 內啟動 OAuth 流程
2. 呼叫 `open` 在 host 瀏覽器打開 Anthropic 授權頁面
3. 使用者在瀏覽器完成授權
4. 瀏覽器 redirect 到 `http://localhost:<port>/callback`
5. 這個 port 在 container 內，但 host 需要轉發給它

**TCP Port Forward 架構：**

```
Host Browser                Host Python              Container
────────────                ───────────              ─────────
GET /callback  →  127.0.0.1:PORT  →  docker exec node →  [::1]:PORT
                  (oauth-port-forward.py)              (Claude OAuth server)
```

完整腳本：

```python
#!/usr/bin/env python3
"""OAuth callback port forwarder.

Listens on host localhost:PORT and forwards TCP connections to the same
port inside a Docker container via `docker exec -i ... node`.

Handles multiple connections (browsers may pre-connect, request favicon, etc.)
Auto-exits when the container-side OAuth server shuts down, or on timeout.
"""
import os
import socket
import subprocess
import sys
import threading
import time

TAG = "[oauth-proxy]"

def log(msg):
    elapsed = time.time() - _start_time
    print(f"{TAG} [{elapsed:7.1f}s] {msg}", flush=True)

def handle_connection(conn, addr, port, container):
    """Forward one TCP connection to the container via docker exec + node."""
    conn_id = f"{addr[0]}:{addr[1]}"

    # Claude Code listens on [::1] (IPv6). Try ::1 first, fallback to 127.0.0.1.
    node_code = (
        f"function tryConnect(hosts){{if(!hosts.length){{process.stderr.write('ALL_HOSTS_FAILED\\n');process.exit(1)}}"
        f"const h=hosts[0];process.stderr.write('TRYING:'+h+'\\n');"
        f"const c=require('net').connect({port},h);"
        "c.on('connect',()=>{process.stderr.write('CONNECTED:'+h+'\\n');wire(c)});"
        "c.on('error',(e)=>{"
        "  process.stderr.write('CONNECT_ERROR:'+h+':'+e.message+'\\n');"
        "  tryConnect(hosts.slice(1));"
        "});"
        "}"
        "function wire(c){"
        "process.stdin.pipe(c);c.pipe(process.stdout);"
        "c.on('end',()=>{"
        "  process.stderr.write('SERVER_END\\n');"
        "  process.stdout.end();"
        "  process.stdout.on('finish',()=>process.exit(0));"
        "});"
        "c.on('error',(e)=>{"
        "  process.stderr.write('SERVER_ERROR:'+e.message+'\\n');"
        "  process.exit(1);"
        "});"
        "process.stdin.on('end',()=>{"
        "  process.stderr.write('STDIN_END\\n');"
        "  c.end();"
        "});"
        "}"
        "tryConnect(['::1','127.0.0.1']);"
    )
    try:
        proc = subprocess.Popen(
            ["docker", "exec", "-i", container, "node", "-e", node_code],
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
        )
    except OSError as e:
        log(f"  [{conn_id}] docker exec failed: {e}")
        conn.close()
        return

    def read_node_stderr():
        try:
            for line in proc.stderr:
                msg = line.decode("utf-8", errors="replace").strip()
                if msg:
                    log(f"  [{conn_id}] node: {msg}")
        except (OSError, ValueError):
            pass

    threading.Thread(target=read_node_stderr, daemon=True).start()

    bytes_to_container = 0
    bytes_to_browser = 0

    def browser_to_container():
        nonlocal bytes_to_container
        try:
            while True:
                data = conn.recv(8192)
                if not data:
                    break
                bytes_to_container += len(data)
                if bytes_to_container == len(data):
                    first_line = data.split(b'\r\n')[0].split(b'\n')[0]
                    log(f"  [{conn_id}] -> {first_line.decode('utf-8', errors='replace')}")
                proc.stdin.write(data)
                proc.stdin.flush()
        except (BrokenPipeError, ConnectionError, OSError) as e:
            log(f"  [{conn_id}] browser->container error: {type(e).__name__}: {e}")
        finally:
            try:
                proc.stdin.close()
            except OSError:
                pass

    def container_to_browser():
        nonlocal bytes_to_browser
        try:
            while True:
                data = os.read(proc.stdout.fileno(), 8192)
                if not data:
                    break
                bytes_to_browser += len(data)
                if bytes_to_browser == len(data):
                    first_line = data.split(b'\r\n')[0].split(b'\n')[0]
                    log(f"  [{conn_id}] <- {first_line.decode('utf-8', errors='replace')}")
                conn.sendall(data)
        except (BrokenPipeError, ConnectionError, OSError) as e:
            log(f"  [{conn_id}] container->browser error: {type(e).__name__}: {e}")
        finally:
            try:
                conn.close()
            except OSError:
                pass

    threading.Thread(target=browser_to_container, daemon=True).start()
    container_to_browser()

    try:
        rc = proc.wait(timeout=5)
    except subprocess.TimeoutExpired:
        proc.kill()
        rc = -1

    log(f"  [{conn_id}] done: {bytes_to_container}B sent, {bytes_to_browser}B received, node exit={rc}")


def container_port_alive(container, port):
    """Check if the OAuth server is still listening inside the container."""
    try:
        r = subprocess.run(
            ["docker", "exec", container, "node", "-e",
             f"const c=require('net').connect({port},'::1');"
             "c.on('connect',function(){process.exit(0)});"
             "c.on('error',function(){"
             f"  const c2=require('net').connect({port},'127.0.0.1');"
             "  c2.on('connect',function(){process.exit(0)});"
             "  c2.on('error',function(){process.exit(1)})"
             "})"],
            capture_output=True, timeout=5,
        )
        return r.returncode == 0
    except (subprocess.TimeoutExpired, OSError):
        return False


def main():
    global _start_time
    _start_time = time.time()

    if len(sys.argv) < 3:
        print(f"Usage: {sys.argv[0]} <port> <container>", file=sys.stderr)
        sys.exit(1)

    port = int(sys.argv[1])
    container = sys.argv[2]
    max_lifetime = 600  # 10 minutes

    srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.settimeout(10)
    try:
        srv.bind(("127.0.0.1", port))
    except OSError as e:
        log(f"Cannot bind port {port}: {e}")
        sys.exit(1)
    srv.listen(5)

    log(f"Listening on 127.0.0.1:{port} -> {container}:{port}")
    conn_count = 0

    try:
        while time.time() - _start_time < max_lifetime:
            try:
                conn, addr = srv.accept()
            except socket.timeout:
                if conn_count > 0 and not container_port_alive(container, port):
                    log(f"Container port {port} closed (auth done).")
                    break
                continue

            conn_count += 1
            log(f"Connection #{conn_count} from {addr[0]}:{addr[1]}")
            threading.Thread(
                target=handle_connection,
                args=(conn, addr, port, container),
                daemon=True,
            ).start()
    except KeyboardInterrupt:
        log("Interrupted")
    finally:
        srv.close()

    log(f"Port {port} released ({conn_count} connections).")


if __name__ == "__main__":
    main()
```

## Dockerfile 加入 Host Bridge

在 Dockerfile 中加入以下段落：

```dockerfile
# Host-forwarding shims: open, xdg-open, and xclip proxy to host macOS via shared volume IPC
RUN printf '#!/bin/sh\n\
if [ -z "$1" ]; then echo "Usage: open <url|file>" >&2; exit 1; fi\n\
mkdir -p /tmp/host-open\n\
echo "$*" > "/tmp/host-open/$(date +%%s%%N).req"\n' > /usr/local/bin/open && \
    chmod +x /usr/local/bin/open && \
    ln -sf /usr/local/bin/open /usr/local/bin/xdg-open
COPY bin/xclip /usr/local/bin/xclip
```

## docker-compose.yml 掛載

```yaml
volumes:
  - /tmp/${PROJECT_NAME}-host-open:/tmp/host-open
```

## SSH Key Mounting（選配）

若需要在 container 內使用 git SSH：

**Dockerfile：**
```dockerfile
# SSH: create .ssh dir with correct permissions and default config
RUN mkdir -p /home/${REMOTE_USER}/.ssh && chmod 700 /home/${REMOTE_USER}/.ssh && \
    printf 'Host *\n  IdentityFile ~/.ssh/id_ed25519\n  StrictHostKeyChecking accept-new\n' \
    > /home/${REMOTE_USER}/.ssh/config && \
    chmod 600 /home/${REMOTE_USER}/.ssh/config && \
    chown -R ${REMOTE_USER}:${REMOTE_USER} /home/${REMOTE_USER}/.ssh
```

**docker-compose.yml：**
```yaml
volumes:
  - ~/.ssh/id_ed25519:/home/${REMOTE_USER}/.ssh/id_ed25519:ro
  - ~/.ssh/id_ed25519.pub:/home/${REMOTE_USER}/.ssh/id_ed25519.pub:ro
```

## 注意事項

1. **僅限 macOS Host**：剪貼簿功能使用 `osascript` 和 `pbpaste`，僅支援 macOS
2. **Python 3 必要**：OAuth port forward 需要 host 上有 Python 3
3. **IPv6**：Claude Code OAuth server 監聽 `[::1]`（IPv6 localhost），port forwarder 會先嘗試 IPv6
4. **安全性**：SSH key 以 read-only 掛載，不會被 container 修改
5. **IPC 目錄清理**：watcher 會自動清理處理過的 .req/.resp 檔案
