# agent-container

Claude Code Agent Skills：產生適合 Claude Code YOLO Mode 的 Dev Container 配置。

## 概述

此技能套件幫助開發者快速建立安全的 Dev Container 環境，讓 Claude Code 可以在 `--dangerously-skip-permissions`（YOLO mode）下安全運作。核心概念是透過 iptables 防火牆限制容器的網路存取，僅允許白名單中的網域連線。

## 技能

- **devcontainer-generator**：產生完整的 Dev Container 配置檔（Dockerfile、devcontainer.json、防火牆腳本、啟動腳本）

## 關鍵設計原則

1. **網路隔離**：容器預設 DROP 所有對外連線，僅開放白名單網域
2. **最小權限**：使用非 root 使用者（node/vscode），僅防火牆腳本有 sudo 權限
3. **可自訂**：支援不同 base image、語言 runtime、允許網域
4. **YOLO 安全**：即使 Claude Code 全權操作，也無法存取未授權的服務
