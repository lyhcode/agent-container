---
name: devcontainer-generator
description: 產生適合 Claude Code YOLO Mode 的 Dev Container 配置，包含 Dockerfile、devcontainer.json、防火牆腳本、啟動腳本。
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

## 工作流程

1. **收集需求**：確認使用者的語言 runtime、需要的工具、允許的外部服務
2. **選擇 base image**：根據語言 runtime 選擇適合的 Microsoft Dev Container base image
3. **設定白名單**：根據需求決定防火牆允許的網域
4. **產生配置檔**：依照範本產生四個檔案
5. **寫入專案**：將配置檔寫入使用者的專案目錄

## 產出檔案

每次執行會產生以下檔案：

| 檔案 | 路徑 | 說明 |
|------|------|------|
| devcontainer.json | `.devcontainer/devcontainer.json` | 容器定義、擴充套件、環境變數 |
| Dockerfile | `.devcontainer/Dockerfile` | 容器映像檔建置 |
| init-firewall.sh | `.devcontainer/init-firewall.sh` | iptables 防火牆腳本 |
| claude-dev.sh | `claude-dev.sh`（專案根目錄） | 容器啟動與 Claude Code 執行腳本 |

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

## 使用範例

### 基本 Node.js 專案

使用者：「幫我的 Node.js 專案建立 agent container」

→ 詢問專案名稱
→ 使用 `typescript-node:22` base image
→ 預設白名單（GitHub + npm + Anthropic + VS Code）
→ 產生四個檔案

### Python 專案加入額外 API

使用者：「我的 Python 專案需要存取 OpenAI API 和 HuggingFace」

→ 使用 `python:3.12` base image
→ 白名單加入 `api.openai.com`、`huggingface.co`、`cdn-lfs.huggingface.com`
→ 產生四個檔案

### Java Spring Boot 專案

使用者：「幫我建立 Spring Boot 的 agent container，需要存取 PostgreSQL RDS」

→ 使用 `java:21` base image
→ 白名單加入 Maven 倉庫 + RDS endpoint
→ 全域安裝 Maven
→ 產生四個檔案

### 只更新防火牆白名單

使用者：「幫我加入 api.stripe.com 到防火牆白名單」

→ 讀取現有 init-firewall.sh
→ 在網域清單中加入 `api.stripe.com`
→ 更新檔案

## 注意事項

1. **防火牆僅限 IPv4**：目前腳本僅處理 IPv4 規則
2. **DNS 解析時效**：IP 在防火牆初始化時解析，若 IP 變動需重新執行
3. **CDN 網域**：某些服務使用 CDN，可能需要額外加入 CDN 網域
4. **容器重建**：修改 Dockerfile 後需重建容器（`devcontainer rebuild`）
5. **API Key 安全**：ANTHROPIC_API_KEY 透過環境變數傳入，不會寫入任何配置檔
