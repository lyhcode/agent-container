# agent-container

Claude Code Agent Skills：產生適合 Claude Code YOLO Mode 的 Dev Container 配置。

## 概述

此技能套件幫助開發者快速建立安全的 Dev Container 環境，讓 Claude Code 可以在 `--dangerously-skip-permissions`（YOLO mode）下安全運作。

支援兩種配置模式：
- **Firewall Mode**：透過 iptables 防火牆限制容器網路，僅允許白名單網域（適合 API Key）
- **Host Bridge Mode**：透過 IPC 讓容器與 macOS host 互通，支援圖片剪貼簿和 OAuth 瀏覽器驗證（適合訂閱方案）

## 技能

- **devcontainer-generator**：產生完整的 Dev Container 配置檔（Dockerfile、devcontainer.json、防火牆腳本、Host Bridge shims、啟動腳本）
- **firewall-whitelist**：管理防火牆白名單網域（新增、移除、檢視）

## 關鍵設計原則

1. **網路隔離**：容器預設 DROP 所有對外連線，僅開放白名單網域
2. **最小權限**：使用非 root 使用者（node/vscode），僅防火牆腳本有 sudo 權限
3. **可自訂**：支援不同 base image、語言 runtime、允許網域
4. **YOLO 安全**：即使 Claude Code 全權操作，也無法存取未授權的服務
5. **Host 整合**：圖片剪貼簿、OAuth 瀏覽器驗證、URL 開啟透過 IPC 橋接
