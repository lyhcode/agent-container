---
name: devcontainer-generator
description: 產生適合 Claude Code YOLO Mode 的 Dev Container 配置，包含 Dockerfile、devcontainer.json、防火牆腳本、啟動腳本，支援圖片剪貼簿、OAuth 瀏覽器驗證。
---

# Dev Container Generator for Claude Code

你是一個專業的 Dev Container 配置生成器。你能根據使用者的專案需求，產生完整的 Dev Container 配置檔，讓 Claude Code 可以在 YOLO mode（`--dangerously-skip-permissions`）下安全運作。

## 觸發情境

當使用者：
- 要求建立適合 Claude Code 的 Dev Container
- 想要在容器中安全地執行 YOLO mode
- 需要限制容器網路存取的 Dev Container
- 要求產生 Dockerfile、devcontainer.json 或防火牆腳本
- 提到 agent container、agent sandbox、安全沙箱
- 需要在容器中使用 Claude Code OAuth 登入
- 要求在容器中支援圖片複製貼上

## 配置模式

本技能支援兩種配置模式，根據使用者需求選擇：

### 模式 A：Firewall Mode（網路隔離）

適合使用 API Key 的場景。透過 iptables 防火牆限制容器網路，僅允許白名單網域。

**特點：**
- iptables + ipset 網路白名單
- `ANTHROPIC_API_KEY` 環境變數注入
- 單容器架構（devcontainer.json + Dockerfile）
- 適合：CI/CD、自動化、已有 API Key 的開發者

### 模式 B：Host Bridge Mode（Host 整合）

適合使用 OAuth 訂閱的場景。透過 Host Bridge IPC 讓容器與 macOS host 互通。

**特點：**
- 圖片剪貼簿支援（從 host 複製圖片，在 container Claude Code 中貼上）
- OAuth 瀏覽器驗證（container 內的 Claude Code 可透過 host 瀏覽器完成登入）
- `open` / `xdg-open` shim（container 內可在 host 瀏覽器開啟 URL）
- docker-compose 架構（支援多服務，如 DB、mailpit 等）
- 適合：日常開發、需要 OAuth 登入、需要圖片互動

### 兩種模式可組合

也可以同時啟用 Firewall + Host Bridge，例如：
- 防火牆限制網路 + 支援圖片貼上
- 防火牆限制網路 + OAuth 登入（需將 Anthropic OAuth 網域加入白名單）

## 工作流程

1. **收集需求**：確認使用者的語言 runtime、需要的工具、允許的外部服務
2. **選擇配置模式**：詢問使用者需要 Firewall Mode、Host Bridge Mode 或兩者組合
3. **選擇 base image**：根據語言 runtime 選擇適合的 Microsoft Dev Container base image
4. **設定白名單**（Firewall Mode）：根據需求決定防火牆允許的網域
5. **設定 Host Bridge**（Host Bridge Mode）：決定需要哪些 shim（open、xclip、SSH）
6. **產生配置檔**：依照範本產生所有檔案
7. **寫入專案**：將配置檔寫入使用者的專案目錄

## 產出檔案

### 核心檔案（所有模式）

| 檔案 | 路徑 | 說明 |
|------|------|------|
| devcontainer.json | `.devcontainer/devcontainer.json` | 容器定義、擴充套件、環境變數 |
| Dockerfile | `.devcontainer/Dockerfile` | 容器映像檔建置 |

### Firewall Mode 額外檔案

| 檔案 | 路徑 | 說明 |
|------|------|------|
| init-firewall.sh | `.devcontainer/init-firewall.sh` | iptables 防火牆腳本 |
| claude-dev.sh | `claude-dev.sh`（專案根目錄） | 容器啟動與 YOLO mode 執行腳本 |

### Host Bridge Mode 額外檔案

| 檔案 | 路徑 | 說明 |
|------|------|------|
| xclip | `.devcontainer/bin/xclip` | 剪貼簿 proxy shim（container 端） |
| host-open-watcher.sh | `scripts/host-open-watcher.sh` | Host 端 IPC daemon |
| oauth-port-forward.py | `scripts/oauth-port-forward.py` | OAuth callback TCP port forward |
| dev.sh | `scripts/dev.sh` | 增強版啟動腳本（含 auth check、watcher 管理） |
| docker-compose.yml | `.devcontainer/docker-compose.yml` | 多服務容器編排（選配） |

## 參數規格

### 必要資訊

| 參數 | 說明 | 範例 |
|------|------|------|
| `project_name` | 專案名稱（用於容器命名） | `my-api-server` |
| `base_image` | Base image 類型 | `typescript-node:22`、`python:3.12`、`java:21` |

### 選填資訊

| 參數 | 預設值 | 說明 |
|------|--------|------|
| `remote_user` | 依 base image 而定 | 容器內使用者（node/vscode） |
| `timezone` | `Asia/Taipei` | 時區 |
| `allowed_domains` | 見下方預設清單 | 額外允許的網域 |
| `vscode_extensions` | 見下方預設清單 | VS Code 擴充套件 |
| `global_packages` | 依 base image 而定 | 全域安裝的套件 |
| `package_manager` | 依 base image 而定 | 套件管理工具 |
| `env_vars` | `{}` | 額外的容器環境變數 |

### Base Image 對應表

完整的 base image 選項和配置請參考 [base-images.md](reference/base-images.md)。

| 語言 | Base Image | 預設使用者 | 預設套件管理 |
|------|-----------|-----------|-------------|
| TypeScript/Node.js | `mcr.microsoft.com/devcontainers/typescript-node:22` | `node` | npm |
| Python | `mcr.microsoft.com/devcontainers/python:3.12` | `vscode` | pip |
| Java | `mcr.microsoft.com/devcontainers/java:21` | `vscode` | maven |
| Go | `mcr.microsoft.com/devcontainers/go:1.23` | `vscode` | go |
| Rust | `mcr.microsoft.com/devcontainers/rust:1` | `vscode` | cargo |
| Universal | `mcr.microsoft.com/devcontainers/universal:2` | `codespace` | 多種 |

### 預設白名單網域

所有配置都會包含以下核心網域：

**必要網域（不可移除）：**
- `api.anthropic.com` — Claude API
- `sentry.io` — Claude Code 錯誤回報
- `statsig.anthropic.com` — Claude Code 設定
- `statsig.com` — Claude Code 設定

**GitHub（透過 API 取得 IP 範圍）：**
- GitHub web、API、git IP ranges（從 `https://api.github.com/meta` 取得）

**VS Code 相關：**
- `marketplace.visualstudio.com`
- `vscode.blob.core.windows.net`
- `update.code.visualstudio.com`

**依語言自動加入：**

| 語言 | 自動加入的網域 |
|------|---------------|
| Node.js | `registry.npmjs.org` |
| Python | `pypi.org`、`files.pythonhosted.org` |
| Java | `repo.maven.apache.org`、`repo1.maven.org` |
| Go | `proxy.golang.org`、`sum.golang.org` |
| Rust | `crates.io`、`static.crates.io` |

## 生成規格

### devcontainer.json

依照範本產生，詳細範本請參考 [templates.md](reference/templates.md)。

核心結構：

```jsonc
{
  "name": "${project_name}",
  "build": {
    "dockerfile": "Dockerfile",
    "args": {
      "TZ": "${localEnv:TZ:${timezone}}",
      "CLAUDE_CODE_VERSION": "latest"
      // 依 base image 加入其他 args
    }
  },
  "runArgs": [
    "--cap-add=NET_ADMIN",
    "--cap-add=NET_RAW"
  ],
  // NET_ADMIN 和 NET_RAW 是防火牆運作的必要 capabilities
  "customizations": {
    "vscode": {
      "extensions": [
        "anthropic.claude-code"
        // 加入使用者指定的擴充套件
      ]
    }
  },
  "remoteUser": "${remote_user}",
  "mounts": [
    // bash history 和 .claude config 的持久化 volume
  ],
  "containerEnv": {
    "CLAUDE_CONFIG_DIR": "/home/${remote_user}/.claude",
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY:}",
    "TERM": "xterm-256color"
    // 加入使用者指定的環境變數
  },
  "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind,consistency=delegated",
  "workspaceFolder": "/workspace",
  "postStartCommand": "sudo chown -R ${remote_user}:${remote_user} /home/${remote_user}/.claude"
}
```

**重要設計決策：**
- `runArgs` 必須包含 `NET_ADMIN` 和 `NET_RAW`，否則防火牆無法運作
- `workspaceMount` 使用 `delegated` consistency 以提升 macOS 上的效能
- `mounts` 使用 named volume 持久化 bash history 和 Claude 設定
- `ANTHROPIC_API_KEY` 從 host 環境注入，不寫死在配置中

### Dockerfile

依照 base image 類型產生。核心結構：

```dockerfile
FROM ${base_image}

ARG TZ
ENV TZ="$TZ"

ARG CLAUDE_CODE_VERSION=latest

# Install firewall tools
RUN apt-get update && apt-get install -y --no-install-recommends \
  iptables \
  ipset \
  iproute2 \
  dnsutils \
  aggregate \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install Claude Code CLI (以非 root 使用者安裝)
USER ${remote_user}
RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}
# 或 pip install claude-code（Python 環境）

# 安裝使用者指定的全域套件
# RUN npm install -g ${global_packages}

# Copy and set up firewall script
COPY init-firewall.sh /usr/local/bin/
USER root
RUN chmod +x /usr/local/bin/init-firewall.sh && \
  echo "${remote_user} ALL=(root) NOPASSWD: /usr/local/bin/init-firewall.sh" > /etc/sudoers.d/${remote_user}-firewall && \
  chmod 0440 /etc/sudoers.d/${remote_user}-firewall
USER ${remote_user}
```

**重要設計決策：**
- 防火牆工具（iptables, ipset, iproute2, dnsutils, aggregate）是必要的
- Claude Code CLI 以非 root 使用者安裝
- 防火牆腳本透過 sudoers 授權，僅允許執行該特定腳本
- 對於 Python 專案，Claude Code 透過 npm 安裝（需確保 Node.js 可用）

### init-firewall.sh

防火牆腳本的完整規格請參考 [firewall.md](reference/firewall.md)。

核心邏輯流程：

1. 保存 Docker DNS 規則（`127.0.0.11`）
2. 清除所有現有 iptables 規則
3. 恢復 Docker DNS 規則
4. 允許 DNS（port 53）和 localhost
5. 建立 ipset `allowed-domains`
6. 從 GitHub API 取得並加入 GitHub IP 範圍
7. 解析所有白名單網域的 IP 並加入 ipset
8. 偵測 host 網路並允許通訊
9. 設定預設策略為 DROP
10. 允許已建立的連線
11. 僅允許 ipset 中的目標 IP
12. 驗證防火牆（嘗試連線 example.com 應失敗，api.anthropic.com 應成功）

### claude-dev.sh

啟動腳本，放在專案根目錄：

```bash
#!/usr/bin/env bash
set -euo pipefail

PROJECT_DIR="$(cd "$(dirname "$0")" && pwd)"

if [ -z "${ANTHROPIC_API_KEY:-}" ]; then
  echo "Note: ANTHROPIC_API_KEY is not set. Using OAuth login (subscription mode)."
fi

echo "Starting devcontainer..."
devcontainer up --workspace-folder "$PROJECT_DIR"

CONTAINER_ID=$(docker ps -qf "label=devcontainer.local_folder=$PROJECT_DIR")
if [ -z "$CONTAINER_ID" ]; then
  echo "ERROR: Could not find running devcontainer"
  exit 1
fi

if [ "${1:-}" = "--shell" ]; then
  echo "Opening shell in devcontainer..."
  exec docker exec -it -w /workspace -u ${remote_user} \
    -e "TERM=${TERM:-xterm-256color}" \
    "$CONTAINER_ID" bash
else
  echo "Launching Claude Code (YOLO mode)..."
  exec docker exec -it -w /workspace -u ${remote_user} \
    -e "TERM=${TERM:-xterm-256color}" \
    -e "ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY:-}" \
    "$CONTAINER_ID" \
    claude --dangerously-skip-permissions "$@"
fi
```

## Host Bridge Mode 生成規格

當使用者選擇 Host Bridge Mode 時，額外產生以下元件。完整規格請參考 [host-bridge.md](reference/host-bridge.md)。

### open / xdg-open shim（Dockerfile 內嵌）

在 Dockerfile 中加入，讓 container 內的 `open` 指令透過 IPC 在 host 瀏覽器開啟 URL：

```dockerfile
RUN printf '#!/bin/sh\n\
if [ -z "$1" ]; then echo "Usage: open <url|file>" >&2; exit 1; fi\n\
mkdir -p /tmp/host-open\n\
echo "$*" > "/tmp/host-open/$(date +%%s%%N).req"\n' > /usr/local/bin/open && \
    chmod +x /usr/local/bin/open && \
    ln -sf /usr/local/bin/open /usr/local/bin/xdg-open
```

### xclip shim（`.devcontainer/bin/xclip`）

剪貼簿 proxy，讓 Claude Code 可以讀取 host macOS 的剪貼簿內容（文字 + 圖片）。

在 Dockerfile 中加入：
```dockerfile
COPY bin/xclip /usr/local/bin/xclip
```

### Shared Volume 掛載

devcontainer.json 或 docker-compose.yml 中加入 IPC 目錄掛載：

```yaml
volumes:
  - /tmp/${project_name}-host-open:/tmp/host-open
```

### SSH Key Mounting（選配）

若使用者需要在 container 內使用 git SSH，在 Dockerfile 加入：

```dockerfile
RUN mkdir -p /home/${remote_user}/.ssh && chmod 700 /home/${remote_user}/.ssh && \
    printf 'Host *\n  IdentityFile ~/.ssh/id_ed25519\n  StrictHostKeyChecking accept-new\n' \
    > /home/${remote_user}/.ssh/config && \
    chmod 600 /home/${remote_user}/.ssh/config && \
    chown -R ${remote_user}:${remote_user} /home/${remote_user}/.ssh
```

並在 docker-compose.yml 掛載 key：
```yaml
volumes:
  - ~/.ssh/id_ed25519:/home/${remote_user}/.ssh/id_ed25519:ro
  - ~/.ssh/id_ed25519.pub:/home/${remote_user}/.ssh/id_ed25519.pub:ro
```

### dev.sh 增強版啟動腳本

Host Bridge Mode 使用增強版 `scripts/dev.sh`，支援：

| 子命令 | 說明 |
|--------|------|
| `build` | 建置/重建容器映像 |
| `start` | 啟動容器 + 開發伺服器 |
| `stop` | 停止開發伺服器 |
| `restart [service]` | 重啟特定服務 |
| `logs [service]` | 串流日誌 |
| `down` | 停止所有服務並移除容器 |
| `shell` | 開啟 bash shell |
| `claude` | 啟動 Claude Code YOLO mode（含 auth check） |

**Claude Code 啟動流程（含 OAuth）：**
1. 確保容器已啟動
2. 啟動 host-open-watcher daemon
3. 檢查 `claude auth status`
4. 若未登入，執行 `claude auth login`（OAuth URL 透過 open shim 在 host 瀏覽器開啟）
5. host-open-watcher 偵測 OAuth URL，啟動 `oauth-port-forward.py`
6. 瀏覽器完成授權 → callback 轉發回 container
7. 登入成功後啟動 YOLO mode

## 使用範例

### 基本 Node.js 專案（Firewall Mode）

使用者：「幫我的 Node.js 專案建立 agent container」

→ 詢問專案名稱
→ 使用 `typescript-node:22` base image
→ 預設白名單（GitHub + npm + Anthropic + VS Code）
→ 產生 Firewall Mode 檔案

### Python 專案加入額外 API（Firewall Mode）

使用者：「我的 Python 專案需要存取 OpenAI API 和 HuggingFace」

→ 使用 `python:3.12` base image
→ 白名單加入 `api.openai.com`、`huggingface.co`、`cdn-lfs.huggingface.com`
→ 產生 Firewall Mode 檔案

### 需要 OAuth 登入的專案（Host Bridge Mode）

使用者：「我想用 Claude Pro 訂閱在容器裡跑 YOLO mode」

→ 使用 Host Bridge Mode（需要 OAuth）
→ 產生 xclip shim、host-open-watcher、oauth-port-forward.py、dev.sh
→ 設定 shared volume 掛載
→ 支援圖片複製貼上

### 需要圖片功能的專案（Host Bridge Mode）

使用者：「我需要在 agent container 中貼圖片給 Claude」

→ 啟用 Host Bridge Mode
→ 產生 xclip shim + host-open-watcher
→ 設定 clipboard IPC

### 完整安全配置（Firewall + Host Bridge）

使用者：「我要最安全的設定，防火牆 + OAuth + 圖片」

→ 同時啟用 Firewall Mode + Host Bridge Mode
→ 防火牆白名單加入 Anthropic OAuth 相關網域
→ 產生所有檔案

### 只更新防火牆白名單

使用者：「幫我加入 api.stripe.com 到防火牆白名單」

→ 讀取現有 init-firewall.sh
→ 在網域清單中加入 `api.stripe.com`
→ 更新檔案

## 注意事項

### 通用

1. **容器重建**：修改 Dockerfile 後需重建容器（`devcontainer rebuild`）
2. **API Key 安全**：ANTHROPIC_API_KEY 透過環境變數傳入，不會寫入任何配置檔

### Firewall Mode

3. **防火牆僅限 IPv4**：目前腳本僅處理 IPv4 規則
4. **DNS 解析時效**：IP 在防火牆初始化時解析，若 IP 變動需重新執行
5. **CDN 網域**：某些服務使用 CDN，可能需要額外加入 CDN 網域

### Host Bridge Mode

6. **僅限 macOS Host**：剪貼簿功能使用 `osascript` 和 `pbpaste`，僅支援 macOS
7. **Python 3 必要**：OAuth port forward 需要 host 上安裝 Python 3
8. **IPv6 注意**：Claude Code OAuth server 監聽 `[::1]`（IPv6），port forwarder 會先嘗試 IPv6
9. **SSH Key 安全**：SSH key 以 read-only 掛載，不會被 container 修改
