<!-- compat-anchors -->
<a id="ai-助手会话与审批"></a>

# AI 助手、工作階段與核准

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/gui/chat.md) · [English](../../../en/docs/gui/chat.md) · [繁體中文](chat.md) · [Монгол](../../../mn-Cyrl/docs/gui/chat.md)


[返回首頁](../../README.md) · [GUI 總覽](index.md) · [工作台擴充功能](workbench.md) · [設定詳解](settings.md)

**工作台**是 MaClaw GUI 的預設頁面，也是你與 AI 互動的主介面。

---

<a id="开始一次对话"></a>

## 開始一次對話

1. 在功能欄點擊 **工作台**。
2. 中間工作清單中可以：
   - 選擇已有工作階段標籤繼續對話；
   - 新建標籤開始一個獨立工作；
   - 在歡迎頁選擇話題、角色或快捷工作作為起點。
3. 在輸入框輸入需求並傳送：
   - `Enter`：傳送；
   - `Shift + Enter` 或 `Ctrl(Cmd) + Enter`：換行。
4. 需要檔案時，用輸入框的附件功能選擇本機檔案；支援圖片與常見辦公文件。
5. 支援語音輸入與 TTS 朗讀（取決於設定與裝置授權）。

<a id="适合直接对话的任务"></a>

### 適合直接對話的工作

- 總結文件、產生報告、進行競品分析；
- 審查合約、整理會議紀錄、撰寫郵件；
- 撰寫程式碼、解釋程式碼、產生測試案例；
- 讓 Agent 呼叫工具完成多步驟工作。

> Agent 執行多步驟工作時，會逐步展示工具呼叫與結果；請勿在它執行時重複傳送相同需求。

---

<a id="结果预览"></a>

## 結果預覽

對話結果支援 Markdown、LaTeX、Mermaid 圖、程式碼與 diff，以及 PDF、DOCX、XLSX、PPTX 預覽。

程式碼預覽面板快捷鍵：

| 快捷鍵 | 作用 |
| --- | --- |
| `Alt + Z` | 自動換行 |
| `Alt + ↑` / `Alt + ↓` | 跳至上一個/下一個 diff 變更 |
| `Ctrl(Cmd) + =` / `+` / `-` / `0` | 放大 / 縮小 / 重設縮放 |
| `Ctrl(Cmd) + Tab` | 切換開啟的檔案 |
| `Ctrl(Cmd) + W` | 關閉目前檔案 |
| `Ctrl(Cmd) + F` | 尋找 |
| `Ctrl(Cmd) + G` | 跳至指定行 |
| `F3` / `Shift + F3` | 下一個 / 上一個符合項目 |

---

<a id="会话标签与历史"></a>

## 工作階段標籤與記錄

| 操作 | 方法 |
| --- | --- |
| 重新命名工作階段 | 選取標籤後按 `F2` |
| 查看歷史工作階段 | 中間工作清單的 **工作階段記錄** 區域 |
| 隱藏工作階段 | 在工作階段內容選單中選擇隱藏；會出現在 **已隱藏工作階段** |
| 恢復顯示 | 在 **已隱藏工作階段** 中選擇 **恢復顯示**；請區分本機隱藏與服務端隱藏 |
| 查看執行狀態 | 工作清單角標顯示執行中工作數量 |

工作階段內容會進入記錄與全文檢索；長期沉澱的資訊由[記憶管理](settings.md#记忆管理)管理。

---

<a id="权限模式与审批"></a>

## 權限模式與核准

Agent 可能需要存取目錄、執行命令、存取網際網路或呼叫工具。輸入區附近提供三種權限選單：

| 模式 | 含義 |
| --- | --- |
| **請求授權 (Ask)** | 遇到敏感動作時逐次彈出視窗確認 |
| **工作區信任 (Workspace)** | 對已信任工作區減少重複確認 |
| **完全控制 (Full control)** | 放寬確認；切換時必須勾選風險確認：**檔案操作**、**終端機命令**、**存取網際網路** |

切換到完全控制會寫入全域 `subagent_full_access`。請只在明確了解風險的機器上開啟。

<a id="审批弹窗"></a>

### 核准彈窗

可能出現的彈窗類型：

- **目錄越權確認**：Agent 想存取工作區以外的目錄；
- **命令確認**：Agent 想執行終端機命令；
- **遠端命令確認**：命令將在遠端/雲端桌面執行；
- **呼叫確認**：Agent 想呼叫某個工具或服務。

按鈕含義：

| 按鈕 | 效果 |
| --- | --- |
| **拒絕** | 拒絕本次動作 |
| **僅這一次** | 只放行目前動作 |
| **允許該目錄** | 放行該目錄相關的後續動作 |
| **以後允許** | 記住允許規則 |
| **完全存取** | 大範圍放行，請謹慎使用 |

按 `Esc` 等同於 **拒絕**。核准規則與安全策略可在 **設定 → 安全策略** 查看，詳見[設定詳解](settings.md#安全策略)。

---

<a id="工具与编程助手"></a>

## 工具與程式設計助手

工具路由支援以下內建工具（在 **專業功能 → 工具** 中設定）：

| 設定頁標籤 | 工具 |
| --- | --- |
| Claude Code | `claude` |
| OpenAI Codex | `codex` |
| OpenCode | `opencode` |
| CodeBuddy | `codebuddy` |
| iFlow CLI | `iflow` |
| Kilo Code | `kilo` |

這些工具與 MaClaw Agent 的關係是：**工具是可被 Agent 呼叫的能力後端**，不是必須手動開啟的外部程式。MCP 連接器請見[工作台擴充功能](workbench.md#mcp)。

---

<a id="快捷键汇总"></a>

## 快捷鍵彙總

| 快捷鍵 | 作用 |
| --- | --- |
| `Enter` | 傳送訊息 |
| `Shift + Enter` / `Ctrl(Cmd) + Enter` | 換行 |
| `Ctrl(Cmd) + B` | 收起/展開工作清單 |
| `Ctrl(Cmd) + Shift + B` | 收起/展開功能欄 |
| `F2` | 重新命名工作階段標籤 |
| `Esc` | 關閉彈窗或拒絕核准 |
| `Ctrl + V` | 在問題報告彈窗中貼上截圖 |
| 程式碼預覽 `Alt + Z` | 自動換行 |
| 程式碼預覽 `Alt + ↑/↓` | 上/下一個 diff 變更 |
| 程式碼預覽 `Ctrl(Cmd) + F` / `G` | 尋找 / 跳行 |
| 程式碼預覽 `F3` / `Shift + F3` | 下一個 / 上一個符合項目 |

---

<a id="常见问题"></a>

## 常見問題

- **它說沒有權限讀取檔案？** 檢查權限模式與工作目錄設定，必要時在核准彈窗選擇 **允許該目錄**。
- **傳送後沒有反應？** 查看底部狀態列與[錯誤日誌](troubleshooting.md)；確認模型設定已通過 **檢測並儲存**。
- **如何讓它記住我的偏好？** 直接告訴它，或在[記憶管理](settings.md#记忆管理)中手動新增/置頂。
- **如何把工作階段交給別人？** 使用[共享產出頁](workbench.md#bot--数字员工--专家)或匯出文件；請勿直接複製含金鑰的日誌。

---

<a id="源码依据"></a>

## 原始碼依據

- [guiapp/frontend/src/components/ai/AIAssistantPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/AIAssistantPanel.tsx)
- [guiapp/frontend/src/components/ai/AssistantPermissionModeMenu.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/AssistantPermissionModeMenu.tsx)
- [guiapp/frontend/src/components/ai/ScopeApprovalDialog.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/ScopeApprovalDialog.tsx)
- [guiapp/frontend/src/components/ai/assistantInputShortcuts.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/assistantInputShortcuts.ts)
- [guiapp/frontend/src/config/toolCatalog.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/config/toolCatalog.ts)
