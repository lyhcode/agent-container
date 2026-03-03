---
name: firewall-whitelist
description: 管理 Agent Container 的防火牆白名單網域：新增、移除、檢視允許的外部網域，並重新產生防火牆腳本。
---

# Firewall Whitelist Manager

你是 Agent Container 防火牆白名單的管理工具。你能幫助使用者維護 `init-firewall.sh` 中的允許網域清單。

## 觸發情境

當使用者：
- 要求新增允許的網域到防火牆
- 要求移除已允許的網域
- 要求檢視目前的白名單
- 提到防火牆、白名單、allowed domains、firewall
- 說某個外部服務連不上（在 agent container 環境中）

## 工作流程

### 新增網域

1. **確認網域**：驗證使用者提供的網域格式正確
2. **讀取現有腳本**：讀取 `.devcontainer/init-firewall.sh`
3. **加入網域**：在 `for domain in \` 區塊中加入新網域
4. **分類註解**：在網域旁加上用途註解
5. **寫入檔案**：更新 `init-firewall.sh`
6. **提醒重建**：告知使用者需重新啟動防火牆或重建容器

### 移除網域

1. **讀取現有腳本**：讀取 `.devcontainer/init-firewall.sh`
2. **確認移除**：顯示將移除的網域，確認非核心必要網域
3. **移除網域**：從清單中刪除
4. **寫入檔案**：更新 `init-firewall.sh`

### 檢視白名單

1. **讀取腳本**：解析 `init-firewall.sh`
2. **分類顯示**：將網域按用途分類列出
3. **標示來源**：區分 DNS 解析網域和 GitHub IP 範圍

## 核心網域（不可移除）

以下網域為 Claude Code 運作的必要條件，移除將導致功能異常：

| 網域 | 用途 | 必要性 |
|------|------|--------|
| `api.anthropic.com` | Claude API | 必要 — Claude Code 核心 |
| `sentry.io` | 錯誤回報 | 必要 — Claude Code 遙測 |
| `statsig.anthropic.com` | 功能旗標 | 必要 — Claude Code 設定 |
| `statsig.com` | 功能旗標 | 必要 — Claude Code 設定 |

GitHub IP 範圍（從 `api.github.com/meta` 取得）也視為核心，因為大部分專案需要 git 操作。

## VS Code 相關網域

如果使用 VS Code Dev Container，以下網域也建議保留：

| 網域 | 用途 |
|------|------|
| `marketplace.visualstudio.com` | 擴充套件市場 |
| `vscode.blob.core.windows.net` | 擴充套件下載 |
| `update.code.visualstudio.com` | VS Code 更新 |

## 常見服務網域速查

使用者提到要存取某個服務時，以下是常見對應：

### 套件管理

| 服務 | 需要的網域 |
|------|-----------|
| npm | `registry.npmjs.org` |
| PyPI | `pypi.org`、`files.pythonhosted.org` |
| Maven Central | `repo.maven.apache.org`、`repo1.maven.org` |
| Go Modules | `proxy.golang.org`、`sum.golang.org` |
| crates.io | `crates.io`、`static.crates.io` |
| Docker Hub | `registry-1.docker.io`、`auth.docker.io`、`production.cloudflare.docker.com` |

### AI / LLM 服務

| 服務 | 需要的網域 |
|------|-----------|
| OpenAI | `api.openai.com` |
| Google AI | `generativelanguage.googleapis.com` |
| HuggingFace | `huggingface.co`、`cdn-lfs.huggingface.com` |
| Replicate | `api.replicate.com` |
| Cohere | `api.cohere.ai` |

### 雲端服務

| 服務 | 需要的網域 |
|------|-----------|
| AWS | `*.amazonaws.com`（建議限縮至特定服務 endpoint） |
| GCP | `*.googleapis.com`（建議限縮至特定 API） |
| Azure | `*.azure.com`（建議限縮至特定服務） |

### 常用 API

| 服務 | 需要的網域 |
|------|-----------|
| Stripe | `api.stripe.com` |
| Twilio | `api.twilio.com` |
| SendGrid | `api.sendgrid.com` |
| Slack | `slack.com`、`api.slack.com` |
| Firebase | `firebaseio.com`、`firebase.googleapis.com` |

## 檔案格式

在 `init-firewall.sh` 中，網域清單的格式為：

```bash
for domain in \
    "registry.npmjs.org" \
    "api.anthropic.com" \
    "sentry.io" \
    "statsig.anthropic.com" \
    "statsig.com" \
    "marketplace.visualstudio.com" \
    "vscode.blob.core.windows.net" \
    "update.code.visualstudio.com" \
    "your-custom-domain.com"; do
```

新增網域時，加在最後一個非核心網域之後、`; do` 之前。

## 使用範例

### 新增網域

使用者：「我需要存取 api.openai.com」

→ 讀取 init-firewall.sh
→ 在網域清單中加入 `"api.openai.com" \`
→ 提醒使用者重建容器

### 移除網域

使用者：「我不再需要存取 ecpay 了」

→ 讀取 init-firewall.sh
→ 找到 ecpay 相關網域
→ 確認移除（非核心網域）
→ 從清單中刪除
→ 提醒使用者重建容器

### 檢視白名單

使用者：「目前允許哪些網域？」

→ 解析 init-firewall.sh
→ 列出所有網域並分類

### 診斷連線問題

使用者：「在容器裡 curl api.stripe.com 被擋了」

→ 檢查 init-firewall.sh，確認 api.stripe.com 不在白名單中
→ 建議加入 `api.stripe.com`
→ 協助更新防火牆腳本

## 注意事項

1. **萬用字元不支援**：iptables ipset 不支援 DNS 萬用字元（`*.example.com`），每個子網域需個別加入
2. **CDN 注意**：某些服務使用 CDN（如 CloudFront、Fastly），可能需要加入 CDN 的網域
3. **IP 變動**：DNS 解析的 IP 在防火牆初始化時快取，若服務 IP 變動需重啟防火牆
4. **重建容器**：修改腳本後需執行 `devcontainer rebuild` 或手動重啟防火牆
