# Agent Container

Claude Code Agent Skills：產生適合 Claude Code YOLO Mode 的 Dev Container 配置。

## 安裝

```bash
claude install-skill github:lyhcode/agent-container
```

## 技能

### devcontainer-generator

產生完整的 Dev Container 配置檔，讓 Claude Code 可以在 `--dangerously-skip-permissions`（YOLO mode）下安全運作。

**兩種配置模式：**

| 模式 | 適合場景 | 特色 |
|------|---------|------|
| **Firewall Mode** | API Key 使用者 | iptables 網路白名單，單容器 |
| **Host Bridge Mode** | OAuth 訂閱使用者 | 圖片剪貼簿、瀏覽器 OAuth、host IPC |

**Firewall Mode 產出：**
- `.devcontainer/devcontainer.json` — 容器定義
- `.devcontainer/Dockerfile` — 容器映像檔
- `.devcontainer/init-firewall.sh` — iptables 防火牆腳本
- `claude-dev.sh` — 容器啟動與 YOLO mode 執行腳本

**Host Bridge Mode 額外產出：**
- `.devcontainer/bin/xclip` — 剪貼簿 proxy（圖片 + 文字）
- `scripts/host-open-watcher.sh` — Host 端 IPC daemon
- `scripts/oauth-port-forward.py` — OAuth callback TCP port forward
- `scripts/dev.sh` — 增強版啟動腳本（含 auth check）
- `.devcontainer/docker-compose.yml` — 多服務容器編排

支援的語言 runtime：
- Node.js / TypeScript
- Python
- Java
- Go
- Rust
- Universal (多語言)

### firewall-whitelist

管理 Agent Container 的防火牆白名單網域。

功能：
- 新增允許的外部網域
- 移除已允許的網域
- 檢視目前的白名單
- 常見服務網域速查（npm, PyPI, OpenAI, AWS, Stripe 等）

## 設計原則

1. **網路隔離** — 容器預設 DROP 所有對外連線，僅開放白名單網域
2. **最小權限** — 使用非 root 使用者，僅防火牆腳本有 sudo 權限
3. **可自訂** — 支援不同 base image、語言 runtime、允許網域
4. **YOLO 安全** — 即使 Claude Code 全權操作，也無法存取未授權的服務

## 授權

MIT License
