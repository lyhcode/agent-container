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
