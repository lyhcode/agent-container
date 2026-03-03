# Base Image 參考

## Microsoft Dev Container Images

Microsoft 提供多種預建的 Dev Container base image，皆基於 Debian/Ubuntu，內建常用開發工具。

來源：`mcr.microsoft.com/devcontainers/`

## 各語言配置

### Node.js / TypeScript

| 項目 | 值 |
|------|-----|
| Image | `mcr.microsoft.com/devcontainers/typescript-node:22` |
| 預設使用者 | `node` |
| Home 目錄 | `/home/node` |
| 套件管理 | npm |
| Claude Code 安裝 | `npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}` |
| 建議全域套件 | `typescript`、`tsx` |
| 白名單網域 | `registry.npmjs.org` |

其他可用版本：`typescript-node:20`、`typescript-node:18`

也可使用純 Node.js image：`javascript-node:22`

### Python

| 項目 | 值 |
|------|-----|
| Image | `mcr.microsoft.com/devcontainers/python:3.12` |
| 預設使用者 | `vscode` |
| Home 目錄 | `/home/vscode` |
| 套件管理 | pip |
| Claude Code 安裝 | 需先安裝 Node.js，再 `npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}` |
| 額外 apt 套件 | `nodejs`、`npm` |
| 白名單網域 | `pypi.org`、`files.pythonhosted.org` |

其他可用版本：`python:3.11`、`python:3.10`

### Java

| 項目 | 值 |
|------|-----|
| Image | `mcr.microsoft.com/devcontainers/java:21` |
| 預設使用者 | `vscode` |
| Home 目錄 | `/home/vscode` |
| 套件管理 | Maven / Gradle |
| Claude Code 安裝 | 需先安裝 Node.js，再 `npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}` |
| 額外 apt 套件 | `nodejs`、`npm` |
| 白名單網域 | `repo.maven.apache.org`、`repo1.maven.org` |

其他可用版本：`java:17`、`java:11`

如使用 Gradle：白名單加入 `services.gradle.org`、`plugins.gradle.org`

### Go

| 項目 | 值 |
|------|-----|
| Image | `mcr.microsoft.com/devcontainers/go:1.23` |
| 預設使用者 | `vscode` |
| Home 目錄 | `/home/vscode` |
| 套件管理 | go mod |
| Claude Code 安裝 | 需先安裝 Node.js，再 `npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}` |
| 額外 apt 套件 | `nodejs`、`npm` |
| 白名單網域 | `proxy.golang.org`、`sum.golang.org` |

其他可用版本：`go:1.22`、`go:1.21`

### Rust

| 項目 | 值 |
|------|-----|
| Image | `mcr.microsoft.com/devcontainers/rust:1` |
| 預設使用者 | `vscode` |
| Home 目錄 | `/home/vscode` |
| 套件管理 | cargo |
| Claude Code 安裝 | 需先安裝 Node.js，再 `npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}` |
| 額外 apt 套件 | `nodejs`、`npm` |
| 白名單網域 | `crates.io`、`static.crates.io` |

### Universal (多語言)

| 項目 | 值 |
|------|-----|
| Image | `mcr.microsoft.com/devcontainers/universal:2` |
| 預設使用者 | `codespace` |
| Home 目錄 | `/home/codespace` |
| 內建語言 | Node.js、Python、Java、Go、.NET、PHP、Ruby、Rust |
| Claude Code 安裝 | `npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}`（Node.js 已內建） |
| 白名單網域 | 依使用的語言/套件管理工具而定 |

注意：Universal image 較大（>10GB），建構時間較長。

## VS Code 擴充套件建議

### 通用（所有語言）

```json
[
  "anthropic.claude-code",
  "eamodio.gitlens"
]
```

### Node.js / TypeScript

```json
[
  "dbaeumer.vscode-eslint",
  "esbenp.prettier-vscode"
]
```

### Python

```json
[
  "ms-python.python",
  "ms-python.vscode-pylance"
]
```

### Java

```json
[
  "vscjava.vscode-java-pack",
  "vmware.vscode-spring-boot"
]
```

### Go

```json
[
  "golang.go"
]
```

### Rust

```json
[
  "rust-lang.rust-analyzer"
]
```

## 非 Node.js 專案安裝 Claude Code

Claude Code CLI 是一個 npm 套件。對於非 Node.js 的 base image，需要在 Dockerfile 中額外安裝 Node.js：

```dockerfile
# 方法 1：透過 apt 安裝（版本可能較舊）
RUN apt-get update && apt-get install -y --no-install-recommends \
  nodejs \
  npm \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# 方法 2：透過 nvm 安裝特定版本
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash && \
  export NVM_DIR="$HOME/.nvm" && \
  [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh" && \
  nvm install 22 && nvm use 22 && nvm alias default 22
```

安裝 Node.js 後再安裝 Claude Code：

```dockerfile
USER ${remote_user}
RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}
```
