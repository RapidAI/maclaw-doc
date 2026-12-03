<!-- compat-anchors -->
<a id="gui-设置详解"></a>

# GUI Settings in Detail

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/gui/settings.md) · [English](settings.md) · [繁體中文](../../../zh-TW/docs/gui/settings.md) · [Монгол](../../../mn-Cyrl/docs/gui/settings.md)


[Back to home](../../README.md) · [GUI overview](index.md) · [AI Assistant and Sessions](chat.md) · [Troubleshooting](troubleshooting.md)

This guide explains every tab of the **Settings** page by UI group, along with common configuration keys and their defaults. Changes usually take effect after clicking **Save** or **Test and Save** within the page; some toggles require an app restart.

---

<a id="设置页总览"></a>

## Settings page overview

Entry: **Settings** in the nav rail. The Settings page is divided into 5 groups on the left, with 30 content tabs in total.

| Group | Tabs |
| --- | --- |
| **Basic Settings** | General Settings, Proxy Settings, UI Configuration, Pet, Coding Settings, LaTeX, PPT Style, PDF Style |
| **AI and Models** | Search Engine, LLM Configuration, Cache Service, AI Models |
| **Data and Memory** | Memory Management, Robot Skill Catalog, Agent Grouping, Shared Output Page, Knowledge Base, MIS Data, Export and Import |
| **System** | Service Redemption, Token Bank, Security Policy, System, Asset Management |
| **Integrations and Connections** | Digital Employees, IM, Email, GitHub & GitLab, Cloud Agent, Hardware |

> Some tabs depend on authorization or feature gating: without Hub desktop Bot permissions, **Robot Skill Catalog**, **Agent Grouping** and **Shared Output Page** may be hidden; without a configured Hub tenant, **Cloud Agent** may be hidden.

---

<a id="配置存储位置"></a>

## Where configuration is stored

| Item | Location |
| --- | --- |
| Main configuration | `~/.maclaw/config.json` |
| Key-value store | `~/.maclaw/config.db` (SQLite) |
| Logs | `~/.maclaw/logs/maclaw.log`, rotating to `maclaw.log.1` above 10 MB |
| Registration log | `~/.maclaw/logs/registration.log` |
| Working directory | Defaults to `~/.maclaw/workspace`; change with `working_directory` |
| Data base directory | `data_dir` changes the base path for logs/data/working directory; `config.db` always stays in `~/.maclaw` |
| UI collapse state | Browser local storage: `maclaw:nav-rail-collapsed.v1`, `maclaw:task-pane-collapsed.v1` |

---

<a id="基础设置"></a>

## Basic settings

<a id="通用设置"></a>

### General Settings

| Config key | Default | Purpose |
| --- | --- | --- |
| `language` | Depends on installation | UI language: `English`, `简体中文`, `繁體中文`, `Монгол` |
| `show_app_entry` | On | Shows the **Mini Programs** entry |
| `show_workflow_entry` | On | Shows the **Workflows** entry |
| `show_utilities_entry` | On | Shows the **Professional Features** entry |
| `survey_enabled` | On | Enables survey interception in IM |
| `recent_task_count` | `5` | Number of recent tasks, range 0–50; `0` hides them |
| `working_directory` | Empty → `~/.maclaw/workspace` | Default working directory for the Agent |
| `office_read_engine` | `officeread` | Office document parsing engine; options: `legacy` / `dual` / `officeread` |
| `office_read_formats` | All 6 | `ppt`、`doc`、`xls`、`docx`、`xlsx`、`pptx` |
| `office_read_fallback` | On | Falls back when the primary engine fails |
| `office_read_emit_markdown` | Off | Whether to output Markdown |
| `tray_task_completion_notify` | On | Tray balloon notification when a task completes |
| `skill_evolution_enabled` | Off | Automatic skill evolution |
| `llm_trajectory_logging` | Off | Logs LLM trajectories; enable only when troubleshooting |
| `log_detail_enabled` | Off | When on, logs detailed information; when off, keeps only error logs |
| `memory_recall_log_enabled` | Off | Logs the memory recall process |
| `gossip_auto_publish` | On | Automatically publishes to the Community Plaza |
| `show_hub_ranking` | On | Shows the Hub ranking entry |
| `show_ai_trace_entry` | Off | Shows the AI trace entry |
| `show_token_usage` | Off | Shows Token usage |
| `pause_env_check` | Off | Pauses the startup environment check (under Advanced) |

> Many toggles in the source follow the rule "on unless explicitly set to `false`." If you don't see these keys in an older configuration, treat them as on.

<a id="代理设置"></a>

### Proxy Settings

| Config key | Description |
| --- | --- |
| `default_proxy_enabled` | Whether to enable a global proxy |
| `default_proxy_protocol` | `http` / `https` / `socks5`; default `http` |
| `default_proxy_host` / `default_proxy_port` | Proxy host and port |
| `default_proxy_username` / `default_proxy_password` | Optional authentication information |
| `default_proxy_bypass` | List of addresses that bypass the proxy |
| `default_proxy_scope_maclaw` / `default_proxy_scope_agent` | Whether to apply separately to MaClaw itself and Agent subprocesses |

The page offers **Test Proxy** and **Save** buttons; the test returns HTTP status, latency and exit IP. Proxy passwords are sensitive—blur them before sharing screenshots.

<a id="ui-配置"></a>

### UI Configuration

| Config key | Default / range | Purpose |
| --- | --- | --- |
| `ui_zoom_factor` | `0` (auto), range `0.5`–`2.0` | UI scaling |
| `chat_font_size` | `14`, range `12`–`24` | Chat font size |
| `chat_font_family` / `coding_font_family` | Depends on system | Chat/code font |
| `chat_bubbles_enabled` | On | Bubble-style chat |
| `preview_auto_open` | On | Automatically open result previews |
| `aiDarkSchemeId` / `aiLightSchemeId` | Depends on theme | Dark/light color scheme |

<a id="编程设置"></a>

### Coding Settings

| Config key | Purpose |
| --- | --- |
| `coding_quality_gate_enabled` | Coding quality gate |
| `acp_host_enabled` / `acp_host_mirror_ui` | ACP host and UI mirroring |
| `coding_route_pref` | Preferred routing for coding tasks |
| `model_routes` | Assign model routes by scenario |
| `coding_checkpoint_sidecar_max_mb` | Maximum size of coding checkpoints |
| `llm_prompt_cache` | Prompt cache |

**Pet**, **LaTeX**, **PPT Style** and **PDF Style** control the desktop pet avatar, LaTeX build environment, presentation style and PDF layout style respectively; just follow the on-screen prompts.

---

<a id="ai-与模型类"></a>

## AI and model settings

<a id="大模型配置"></a>

### LLM Configuration

Main fields:

| Field | Description |
| --- | --- |
| **Assistant Provider** | The LLM provider used by the current Agent |
| **Provider Management** | Add, edit or delete providers |
| **MaClaw Official** | Use the official channel |
| **Test and Save** | Tests connectivity, then saves |
| **OAuth/SSO Login** | One-click login for supported providers |
| **API Protocol** | E.g., `openai`-compatible protocols |
| **Model Name** | The model ID actually called |
| **Connection Settings** | URL, Key, timeout, etc. |
| **Agent Runtime Tuning** | Runtime parameters such as iteration count and concurrency |

The sidebar also supports quick provider/model switching. If a configuration doesn't take effect, use **Test and Save** first, then check [Proxy Settings](#代理设置) and [log troubleshooting](troubleshooting.md).

<a id="缓存服务--ai-模型"></a>

### Cache Service / AI Models

- **Cache Service**: locally caches OpenAI-compatible LLM requests to reduce the cost of repeated requests.
- **AI Models**: manages vector search and embedding models, which affect semantic retrieval in the knowledge base. Image-to-image retrieval requires a shared multimodal encoder and is unavailable without one.
- **Search Engine**: configures the web search provider.

---

<a id="数据与记忆类"></a>

## Data and memory settings

<a id="记忆管理"></a>

### Memory Management

View, edit and manage long-term memory. Common operations:

- Pin important memories so they aren't automatically evicted;
- Archive rarely used memories;
- Use LLM-powered deduplication, semantic merging and compression;
- LRU-based garbage collection; self-identity memories are never evicted.

Memory retrieval weighs recency, importance and relevance; enable `memory_recall_log_enabled` to log the recall process for troubleshooting.

<a id="知识库"></a>

### Knowledge Base

Nine subpages: **Overview / Import / Export / Sync / Enterprise Digital Assets / Search / Sources / Monitor / Quality**. For detailed usage, see [Workbench extensions](workbench.md#知识库).

<a id="mis数据--迁出与迁入"></a>

### MIS Data / Export and Import

- **MIS Data**: connects to enterprise structured data services; data is accessed through Agent business operations rather than raw SQL.
- **Export and Import**: migrates memory and the local knowledge base through your current Hub tenant.

**Robot Skill Catalog**, **Agent Grouping** and **Shared Output Page** relate to Bot/Digital Employee collaboration; see [Workbench extensions](workbench.md#bot--数字员工--专家).

---

<a id="系统类"></a>

## System settings

<a id="安全策略"></a>

### Security Policy

Use this to set the security policy mode and view audit logs. For the directly related chat permission modes, see [AI Assistant, Sessions and Approvals](chat.md#权限模式与审批).

> **Full Control** relaxes confirmations for file operations, commands and internet access, and switching requires acknowledging three risk items. On production or shared computers, keep **Ask** selected.

<a id="系统"></a>

### System

| Config key | Default / range | Purpose |
| --- | --- | --- |
| `heartbeat_interval_sec` | Depends on version | Heartbeat interval |
| `screen_dim_timeout_min` | Depends on version | Screen dim timeout |
| `agent_response_timeout_sec` | `600` (240–600) | Agent response timeout |
| `skill_runner_timeout_sec` | `600` (240–14400) | Skill run timeout |
| `maclaw_llm_timeout_sec` | `600` | LLM call timeout |
| `workstation_mode` | Depends on version | Workstation mode |
| `audio_input_device_id` / `audio_output_device_id` | Depends on system | Audio devices |
| `data_dir` | Empty | Data base directory |
| `system_cleanup` | — | System cleanup entry |

**Service Redemption** lets you view Credits and redeem service codes; **Token Bank** lets you deposit provider token quota in exchange for credits; **Asset Management** shows balance, spending, top-ups and redemption cards.

---

<a id="集成与接入"></a>

## Integrations and connections

| Tab | Purpose |
| --- | --- |
| **Digital Employees** | Manage frequently used Digital Employees |
| **IM** | Configure channels such as QQ bot, Telegram Bot and WeChat |
| **Email** | Incoming/outgoing mail accounts |
| **GitHub & GitLab** | Account connections for skill search, update checks and code cloning |
| **Cloud Agent** | Choose a public/private MaClawSrv or install your own service |
| **Hardware** | Pair hardware devices |

For detailed workflows, see [Connection integrations](workbench.md#连接集成).

---

<a id="源码依据"></a>

## Source basis

- [guiapp/frontend/src/config/settingsTabs.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/config/settingsTabs.ts)
- [guiapp/frontend/src/components/settings/GeneralSettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/GeneralSettingsPanel.tsx)
- [guiapp/frontend/src/components/settings/ProxySettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/ProxySettingsPanel.tsx)
- [guiapp/frontend/src/components/settings/UISettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/UISettingsPanel.tsx)
- [guiapp/frontend/src/components/settings/SystemSettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/SystemSettingsPanel.tsx)
- [corelib/app_config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/app_config.go)
