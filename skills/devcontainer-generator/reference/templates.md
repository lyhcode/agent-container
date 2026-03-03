# Dev Container 配置範本

## devcontainer.json 完整範本

### Node.js / TypeScript

```jsonc
{
  "name": "${PROJECT_NAME}",
  "build": {
    "dockerfile": "Dockerfile",
    "args": {
      "TZ": "${localEnv:TZ:Asia/Taipei}",
      "CLAUDE_CODE_VERSION": "latest",
      "GIT_DELTA_VERSION": "0.18.2",
      "ZSH_IN_DOCKER_VERSION": "1.2.0"
    }
  },
  "runArgs": [
    "--cap-add=NET_ADMIN",
    "--cap-add=NET_RAW"
  ],
  "customizations": {
    "vscode": {
      "extensions": [
        "anthropic.claude-code",
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode",
        "eamodio.gitlens"
      ],
      "settings": {
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.codeActionsOnSave": {
          "source.fixAll.eslint": "explicit"
        },
        "terminal.integrated.defaultProfile.linux": "zsh",
        "terminal.integrated.profiles.linux": {
          "bash": { "path": "bash", "icon": "terminal-bash" },
          "zsh": { "path": "zsh" }
        }
      }
    }
  },
  "remoteUser": "node",
  "mounts": [
    "source=${PROJECT_NAME}-bashhistory-${devcontainerId},target=/commandhistory,type=volume",
    "source=${PROJECT_NAME}-config-${devcontainerId},target=/home/node/.claude,type=volume"
  ],
  "containerEnv": {
    "NODE_OPTIONS": "--max-old-space-size=4096",
    "CLAUDE_CONFIG_DIR": "/home/node/.claude",
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY:}",
    "POWERLEVEL9K_DISABLE_GITSTATUS": "true",
    "TERM": "xterm-256color"
  },
  "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind,consistency=delegated",
  "workspaceFolder": "/workspace",
  "postStartCommand": "sudo chown -R node:node /home/node/.claude",
  "waitFor": "postStartCommand"
}
```

### Python

```jsonc
{
  "name": "${PROJECT_NAME}",
  "build": {
    "dockerfile": "Dockerfile",
    "args": {
      "TZ": "${localEnv:TZ:Asia/Taipei}",
      "CLAUDE_CODE_VERSION": "latest"
    }
  },
  "runArgs": [
    "--cap-add=NET_ADMIN",
    "--cap-add=NET_RAW"
  ],
  "customizations": {
    "vscode": {
      "extensions": [
        "anthropic.claude-code",
        "ms-python.python",
        "ms-python.vscode-pylance",
        "eamodio.gitlens"
      ],
      "settings": {
        "python.defaultInterpreterPath": "/usr/local/bin/python",
        "terminal.integrated.defaultProfile.linux": "zsh"
      }
    }
  },
  "remoteUser": "vscode",
  "mounts": [
    "source=${PROJECT_NAME}-bashhistory-${devcontainerId},target=/commandhistory,type=volume",
    "source=${PROJECT_NAME}-config-${devcontainerId},target=/home/vscode/.claude,type=volume"
  ],
  "containerEnv": {
    "CLAUDE_CONFIG_DIR": "/home/vscode/.claude",
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY:}",
    "TERM": "xterm-256color"
  },
  "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind,consistency=delegated",
  "workspaceFolder": "/workspace",
  "postStartCommand": "sudo chown -R vscode:vscode /home/vscode/.claude",
  "waitFor": "postStartCommand"
}
```

### Java

```jsonc
{
  "name": "${PROJECT_NAME}",
  "build": {
    "dockerfile": "Dockerfile",
    "args": {
      "TZ": "${localEnv:TZ:Asia/Taipei}",
      "CLAUDE_CODE_VERSION": "latest"
    }
  },
  "runArgs": [
    "--cap-add=NET_ADMIN",
    "--cap-add=NET_RAW"
  ],
  "customizations": {
    "vscode": {
      "extensions": [
        "anthropic.claude-code",
        "vscjava.vscode-java-pack",
        "vmware.vscode-spring-boot",
        "eamodio.gitlens"
      ],
      "settings": {
        "java.configuration.updateBuildConfiguration": "automatic",
        "terminal.integrated.defaultProfile.linux": "zsh"
      }
    }
  },
  "remoteUser": "vscode",
  "mounts": [
    "source=${PROJECT_NAME}-bashhistory-${devcontainerId},target=/commandhistory,type=volume",
    "source=${PROJECT_NAME}-config-${devcontainerId},target=/home/vscode/.claude,type=volume"
  ],
  "containerEnv": {
    "CLAUDE_CONFIG_DIR": "/home/vscode/.claude",
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY:}",
    "TERM": "xterm-256color"
  },
  "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind,consistency=delegated",
  "workspaceFolder": "/workspace",
  "postStartCommand": "sudo chown -R vscode:vscode /home/vscode/.claude",
  "waitFor": "postStartCommand"
}
```

## Dockerfile 範本

### Node.js / TypeScript

```dockerfile
FROM mcr.microsoft.com/devcontainers/typescript-node:22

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

# Install Claude Code CLI and tooling
USER node
RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION} typescript tsx

# Copy and set up firewall script
COPY init-firewall.sh /usr/local/bin/
USER root
RUN chmod +x /usr/local/bin/init-firewall.sh && \
  echo "node ALL=(root) NOPASSWD: /usr/local/bin/init-firewall.sh" > /etc/sudoers.d/node-firewall && \
  chmod 0440 /etc/sudoers.d/node-firewall
USER node
```

### Python

```dockerfile
FROM mcr.microsoft.com/devcontainers/python:3.12

ARG TZ
ENV TZ="$TZ"

ARG CLAUDE_CODE_VERSION=latest

# Install firewall tools and Node.js (for Claude Code CLI)
RUN apt-get update && apt-get install -y --no-install-recommends \
  iptables \
  ipset \
  iproute2 \
  dnsutils \
  aggregate \
  nodejs \
  npm \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install Claude Code CLI
USER vscode
RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}

# Copy and set up firewall script
COPY init-firewall.sh /usr/local/bin/
USER root
RUN chmod +x /usr/local/bin/init-firewall.sh && \
  echo "vscode ALL=(root) NOPASSWD: /usr/local/bin/init-firewall.sh" > /etc/sudoers.d/vscode-firewall && \
  chmod 0440 /etc/sudoers.d/vscode-firewall
USER vscode
```

### Java

```dockerfile
FROM mcr.microsoft.com/devcontainers/java:21

ARG TZ
ENV TZ="$TZ"

ARG CLAUDE_CODE_VERSION=latest

# Install firewall tools and Node.js (for Claude Code CLI)
RUN apt-get update && apt-get install -y --no-install-recommends \
  iptables \
  ipset \
  iproute2 \
  dnsutils \
  aggregate \
  nodejs \
  npm \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install Claude Code CLI
USER vscode
RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}

# Copy and set up firewall script
COPY init-firewall.sh /usr/local/bin/
USER root
RUN chmod +x /usr/local/bin/init-firewall.sh && \
  echo "vscode ALL=(root) NOPASSWD: /usr/local/bin/init-firewall.sh" > /etc/sudoers.d/vscode-firewall && \
  chmod 0440 /etc/sudoers.d/vscode-firewall
USER vscode
```

## claude-dev.sh 範本

```bash
#!/usr/bin/env bash
set -euo pipefail

PROJECT_DIR="$(cd "$(dirname "$0")" && pwd)"

if [ -z "${ANTHROPIC_API_KEY:-}" ]; then
  echo "Note: ANTHROPIC_API_KEY is not set. Using OAuth login (subscription mode)."
fi

echo "Starting devcontainer..."
devcontainer up --workspace-folder "$PROJECT_DIR"

# Get the container ID
CONTAINER_ID=$(docker ps -qf "label=devcontainer.local_folder=$PROJECT_DIR")
if [ -z "$CONTAINER_ID" ]; then
  echo "ERROR: Could not find running devcontainer"
  exit 1
fi

if [ "${1:-}" = "--shell" ]; then
  echo "Opening shell in devcontainer..."
  exec docker exec -it -w /workspace -u ${REMOTE_USER} \
    -e "TERM=${TERM:-xterm-256color}" \
    "$CONTAINER_ID" bash
else
  echo "Launching Claude Code (YOLO mode)..."
  exec docker exec -it -w /workspace -u ${REMOTE_USER} \
    -e "TERM=${TERM:-xterm-256color}" \
    -e "ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY:-}" \
    "$CONTAINER_ID" \
    claude --dangerously-skip-permissions "$@"
fi
```

**注意**：範本中的 `${PROJECT_NAME}`、`${REMOTE_USER}` 等變數在產生時需替換為實際值。

---

## Host Bridge Mode 範本

以下範本適用於需要 OAuth 登入或圖片剪貼簿的場景。

### devcontainer.json（docker-compose 版）

當使用 Host Bridge Mode 搭配 docker-compose 時：

```jsonc
{
  "name": "${PROJECT_NAME}",
  "dockerComposeFile": "docker-compose.yml",
  "service": "app",
  "workspaceFolder": "/workspace",
  "forwardPorts": [],
  "remoteUser": "${REMOTE_USER}"
}
```

### docker-compose.yml

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - ..:/workspace:cached
      - node_modules:/workspace/node_modules
      - claude_config:/home/${REMOTE_USER}/.claude
      - /tmp/${PROJECT_NAME}-host-open:/tmp/host-open
      # SSH keys (optional)
      # - ~/.ssh/id_ed25519:/home/${REMOTE_USER}/.ssh/id_ed25519:ro
      # - ~/.ssh/id_ed25519.pub:/home/${REMOTE_USER}/.ssh/id_ed25519.pub:ro
    environment:
      TERM: xterm-256color
    command: sleep infinity

  # 以下為選配服務，依專案需求加入
  # db:
  #   image: postgres:16-alpine
  #   environment:
  #     POSTGRES_USER: ${DATABASE_USER:-postgres}
  #     POSTGRES_PASSWORD: ${DATABASE_PASSWORD:-postgres}
  #     POSTGRES_DB: ${DATABASE_NAME:-app}
  #   volumes:
  #     - pgdata:/var/lib/postgresql/data
  #   healthcheck:
  #     test: ["CMD-SHELL", "pg_isready -U ${DATABASE_USER:-postgres}"]
  #     interval: 5s
  #     timeout: 5s
  #     retries: 5

volumes:
  node_modules:
  claude_config:
  # pgdata:
```

### Dockerfile（Host Bridge Mode）

```dockerfile
FROM mcr.microsoft.com/devcontainers/typescript-node:22

ARG TZ=Asia/Taipei
ENV TZ="$TZ"

# System packages
RUN apt-get update && apt-get install -y --no-install-recommends \
    jq \
    && rm -rf /var/lib/apt/lists/*

# Global npm packages
RUN npm install -g @anthropic-ai/claude-code@latest

# Pre-create .claude dir so Docker volume inherits correct ownership
RUN mkdir -p /home/node/.claude && chown node:node /home/node/.claude

# Host-forwarding shims: open, xdg-open, and xclip proxy to host macOS via shared volume IPC
RUN printf '#!/bin/sh\n\
if [ -z "$1" ]; then echo "Usage: open <url|file>" >&2; exit 1; fi\n\
mkdir -p /tmp/host-open\n\
echo "$*" > "/tmp/host-open/$(date +%%s%%N).req"\n' > /usr/local/bin/open && \
    chmod +x /usr/local/bin/open && \
    ln -sf /usr/local/bin/open /usr/local/bin/xdg-open
COPY bin/xclip /usr/local/bin/xclip

# SSH: create .ssh dir with correct permissions (optional)
# RUN mkdir -p /home/node/.ssh && chmod 700 /home/node/.ssh && \
#     printf 'Host *\n  IdentityFile ~/.ssh/id_ed25519\n  StrictHostKeyChecking accept-new\n' \
#     > /home/node/.ssh/config && \
#     chmod 600 /home/node/.ssh/config && \
#     chown -R node:node /home/node/.ssh

USER node
```

### dev.sh 增強版啟動腳本

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_DIR="$(cd "$SCRIPT_DIR/.." && pwd)"
COMPOSE_FILE="$PROJECT_DIR/.devcontainer/docker-compose.yml"
DC="docker compose -f $COMPOSE_FILE -p $(basename "$PROJECT_DIR")"

# ── Preflight ────────────────────────────────────────────────────────
preflight() {
  if ! command -v docker &>/dev/null; then
    echo "Docker is not installed." >&2; exit 1
  fi
  if ! docker info &>/dev/null 2>&1; then
    echo "Docker daemon is not running." >&2; exit 1
  fi
}

# ── Ensure containers are up ─────────────────────────────────────────
ensure_up() {
  if ! $DC ps --status running --format '{{.Service}}' 2>/dev/null | grep -q '^app$'; then
    echo "Starting dev containers..."
    $DC up -d
  fi
  start_open_watcher
}

# ── Run command in app container ─────────────────────────────────────
dexec() {
  $DC exec -T -w /workspace app "$@"
}

# ── Host open watcher (forwards open/clipboard from container to host) ──
OPEN_WATCHER_PIDFILE="/tmp/${PROJECT_NAME}-host-open.pid"
OPEN_WATCH_DIR="/tmp/${PROJECT_NAME}-host-open"

start_open_watcher() {
  mkdir -p "$OPEN_WATCH_DIR"
  if [ -f "$OPEN_WATCHER_PIDFILE" ]; then
    local old_pid
    old_pid=$(cat "$OPEN_WATCHER_PIDFILE")
    if kill -0 "$old_pid" 2>/dev/null; then
      return  # already running
    fi
    rm -f "$OPEN_WATCHER_PIDFILE"
  fi
  local container_name
  container_name=$($DC ps --format '{{.Name}}' app 2>/dev/null | head -1)
  CONTAINER_NAME="${container_name:-}" "$SCRIPT_DIR/host-open-watcher.sh" &
  echo $! > "$OPEN_WATCHER_PIDFILE"
  echo "Host open watcher started (PID $(cat "$OPEN_WATCHER_PIDFILE"))."
}

stop_open_watcher() {
  if [ -f "$OPEN_WATCHER_PIDFILE" ]; then
    local pid
    pid=$(cat "$OPEN_WATCHER_PIDFILE")
    if kill -0 "$pid" 2>/dev/null; then
      kill "$pid" 2>/dev/null || true
      echo "Host open watcher stopped."
    fi
    rm -f "$OPEN_WATCHER_PIDFILE"
  fi
}

# ── Commands ─────────────────────────────────────────────────────────
cmd_build() { $DC build; }

cmd_start() {
  ensure_up
  echo "Dev containers are running."
}

cmd_down() {
  stop_open_watcher
  $DC down
}

cmd_shell() {
  ensure_up
  $DC exec -w /workspace app bash
}

cmd_claude() {
  ensure_up

  AUTH_STATUS=$($DC exec -T app claude auth status 2>&1 || true)
  if echo "$AUTH_STATUS" | grep -q '"loggedIn": true'; then
    echo "Claude Code is authenticated."
  else
    echo "Claude Code is not logged in. Starting authentication..."
    echo "A browser URL will be shown — copy and paste it to complete login."
    $DC exec app claude auth login
  fi

  echo "Launching Claude Code in YOLO mode..."
  $DC exec -w /workspace app claude --dangerously-skip-permissions
}

# ── Usage ────────────────────────────────────────────────────────────
usage() {
  cat <<EOF
Usage: $(basename "$0") <command> [options]

Commands:
  build       Build/rebuild container image
  start       Start containers
  down        Stop everything including containers
  shell       Open a bash shell in the app container
  claude      Start containers + Claude Code YOLO mode

Examples:
  $(basename "$0") build
  $(basename "$0") start
  $(basename "$0") claude
EOF
}

# ── Main ─────────────────────────────────────────────────────────────
preflight

case "${1:-}" in
  build)   cmd_build ;;
  start)   cmd_start ;;
  down)    cmd_down ;;
  shell)   cmd_shell ;;
  claude)  cmd_claude ;;
  *)       usage ;;
esac
```

**注意**：
- `${PROJECT_NAME}` 和 `${REMOTE_USER}` 在產生時需替換為實際值
- dev.sh 可依專案需求擴充子命令（如 logs、restart、status）
- host-open-watcher.sh 和 oauth-port-forward.py 的完整範本請參考 [host-bridge.md](host-bridge.md)
