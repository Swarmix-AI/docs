# Security policy settings

Each setting in a policy's Security group: privacy and Data Shield, risk and audit, restrictions, desktop automation, the Hub, connections and Hive's transform pipeline.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/policies/security-settings](https://docs.swarmix.ai/en/run/policies/security-settings).

The **Security** group of a policy sets Data Shield and usage data, what Hive records and asks about, what members can do with Studio and other apps, and how Hive changes requests to AI providers. Open a draft policy in **Settings → Organization → Policies**, then its **Security** tab: the headings below are its categories. The second line of each setting is its id. For how policies reach members and how strictly they apply, see [How policies work](./how-policies-work.md).

A setting that no policy sets keeps the value in **No policy sets it**. **Several policies** says which value wins when more than one policy that reaches a member sets the setting. "Highest priority" means the value of the policy with the highest priority. "Whole section" means that the highest-priority policy that sets any setting of the section supplies all of the section's settings.

## Privacy & Security

Each setting has a lock. Hive applies the Data Shield values when the policy locks them, and members can't change them. **Detection Categories**, **Allow List** and **Custom Patterns** lock the member's own lists. The Data Shield settings travel together: the highest-priority policy that sets any of them supplies all of them.

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Intelligence**<br />`settings.telemetry` | Studio sends usage data to Swarmix for Intelligence. Locked off, members can't turn it on. Locked on, members can still turn it off. You can lock it. | On | Highest priority |
| **Chat metrics bar**<br />`settings.intelligence.session_metrics_visible_to_user` | Shows the chat metrics bar at the top of chats. Members can hide it unless you lock it. You can lock it. | On | Locked wins, then highest priority |
| **Data Shield**<br />`settings.data_shield.enabled` | Data Shield masks sensitive data before a request reaches an AI provider. See [Data Shield](../../security/data-shield.md). You can lock it. | Off | Highest priority, whole section |
| **Require AI Detection Model**<br />`settings.data_shield.require_model` | Each computer downloads the AI detection model, Piiranha, about 200 MB. You can lock it. | Off | Highest priority, whole section |
| **AI-Powered Detection**<br />`settings.data_shield.ml_enabled` | AI detection alongside the pattern rules. You can lock it. | Off | Highest priority, whole section |
| **Keyword Context Detection**<br />`settings.data_shield.keyword_context` | Masks values next to words such as password, token or api_key. You can lock it. | On | Highest priority, whole section |
| **High-Entropy Detection**<br />`settings.data_shield.high_entropy` | Flags long random-looking strings, such as hashes and encoded secrets. You can lock it. | Off | Highest priority, whole section |
| **Minimum Entropy Threshold**<br />`settings.data_shield.min_entropy` | How random a string must be to count, in bits per character. You can lock it. | 3.2 | Highest priority, whole section |
| **Minimum Token Length**<br />`settings.data_shield.min_length` | The shortest string, in characters, that random-string detection checks. You can lock it. | 20 | Highest priority, whole section |
| **Detection Categories**<br />`settings.data_shield.categories` | Locks the kinds of data each member's Data Shield detects, such as email, phone or credit card. You can lock it. | Off | Highest priority, whole section |
| **Allow List**<br />`settings.data_shield.allow_list` | Locks each member's list of values Data Shield leaves unmasked. You can lock it. | Off | Highest priority, whole section |
| **Custom Patterns**<br />`settings.data_shield.custom_patterns` | Locks each member's own detection patterns. You can lock it. | Off | Highest priority, whole section |
| **ML Confidence Threshold**<br />`settings.data_shield.min_confidence` | The lowest confidence, from 0.1 to 1.0, at which AI detection masks a value. You can lock it. | 0.5 | Highest priority, whole section |
| **Transcript Sync**<br />`settings.transcript_sync` | Chat transcripts sync between the member's devices, encrypted end to end. See [Transcript sync](../../work/settings/transcript-sync.md). You can lock it. | Off | Highest priority |

## Risk & Audit

Each setting combines on its own, toward more oversight. See [Risk & Audit](../../work/settings/risk-and-audit.md).

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Disclosure text**<br />`settings.audit.disclosure_text` | The notice members read about the recording of agent sessions. Empty: Studio's own text. | Studio's text | Highest priority |
| **Record answers**<br />`settings.audit.record_answers` | Records the text members type in answer to agent questions. Off: the record shows only that a question was answered. | Off | On in any policy wins |
| **Fail closed**<br />`settings.audit.fail_closed` | Refuses a tool call that can't be recorded in the audit trail. | Off | On in any policy wins |
| **Always ask at risk**<br />`settings.audit.approval_required_at` | Calls at this risk or higher ask the person each time, in each permission mode: Off, Low and higher, Medium and higher, High and higher, Critical only. See [How Hive checks agent actions](../../work/chats/how-hive-checks-agent-actions.md). | Off | Lowest level wins |
| **Highlight at risk**<br />`settings.audit.highlight_at` | Calls at this risk or higher are marked on the approval card, in the chat and in the list of recent high-risk calls. | Off | Lowest level wins |

## Restrictions

Studio and Hive apply these rules under **Enforced**.

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Block Data Export**<br />`restrictions.block_local_data_export` | Members can't export data to the computer. | Off | Off in any policy wins |
| **Block Clipboard**<br />`restrictions.block_clipboard_from_app` | Members can't copy content out of Studio. | Off | Off in any policy wins |
| **Hidden UI Sections**<br />`restrictions.hidden_sections` | Navigation sections Studio hides: Voice, Developer Tools, Danger Zone. | None | Highest priority |
| **Allowed Server Addresses**<br />`restrictions.allowed_server_urls` | The Swarmix servers members can sign in to, as exact addresses such as `https://swarmix.corp.example.com:8443`. Studio signs a member out of a server not on the list. | No limit | Highest priority |
| **Blocked Plugins**<br />`restrictions.plugins.blocked_plugins` | Plugins that members can't install or load. See [Tools and external services](./tools-and-services.md). | None | Lists add up |

## Desktop Automation

These rules apply to plugins that read or operate other apps on the computer, such as Witness. See [Tools and external services](./tools-and-services.md).

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Read Other Apps**<br />`restrictions.os_automation.ui_automation` | Plugins can read other apps' windows and controls through the accessibility interface. | On | Off in any policy wins |
| **Operate Other Apps**<br />`restrictions.os_automation.ui_control` | Plugins can click, type and choose in other apps' windows. | On | Off in any policy wins |
| **Synthesized Input**<br />`restrictions.os_automation.synthesized_input` | Plugins can type with simulated keystrokes when they can't set a control's value directly. | On | Off in any policy wins |
| **COM Automation (Windows)**<br />`restrictions.os_automation.com_automation` | Plugins can drive running COM servers such as Word or Excel on Windows. | On | Off in any policy wins |
| **Allowed COM ProgIDs**<br />`restrictions.os_automation.com_prog_ids` | Plugins can drive only these COM servers, such as `Word.Application`, within each plugin's own list. An empty list allows none. | No limit | Only entries in every list |
| **Apple Events (macOS)**<br />`restrictions.os_automation.apple_events` | Plugins can automate Mac apps such as Word or Excel through Apple Events. | On | Off in any policy wins |
| **Allowed Mac Apps**<br />`restrictions.os_automation.apple_event_bundle_ids` | Plugins can automate only these Mac apps, by bundle id such as `com.microsoft.Word`, within each plugin's own list. An empty list allows none. | No limit | Only entries in every list |
| **Blocked Apple Events Commands**<br />`restrictions.os_automation.apple_event_blocked_commands` | Commands no plugin can send to a Mac app, by their name in the app's scripting dictionary, such as `do script`. | None | Highest priority with Desktop Automation |

## Hub Access

Hive applies these rules under **Enforced**.

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Hub Enabled**<br />`hub.enabled` | Hive connects to the Hub, which links the add-ins to the member's Hive. See [Add-ins and Hub](../add-ins-and-hub.md). | On | Off in any policy wins |
| **Allowed Hub Endpoints**<br />`hub.allowed_endpoints` | Hive connects only to these Hub endpoints, by slug. An empty list allows none. | No limit | Only entries in every list |

## Connectors

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Allowed Connections**<br />`connectors` | The organization's connections a member sees. An empty list allows none. See [Connections](../connections.md). | No limit | Only entries in every list |

## Transform Pipeline

The transform pipeline is how Hive changes an agent's requests to its AI provider: filters, compression and limits. You set these settings for each AI provider. Settings with a lock: locked, members can't change them. They are agent settings: the highest-priority policy that sets any agent setting supplies all of them. See [Agent policy settings](./agent-settings.md).

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Enable Transform Pipeline**<br />`agents.vendor_config.*.transform.enabled` | Turns Hive's transform pipeline on for agents that use this AI provider. You can lock it. | The AI provider's setting | Highest priority, all agent settings |
| **Log Full Payload**<br />`agents.vendor_config.*.transform.log_full_payload` | Hive logs each request in full. You can lock it. | The AI provider's setting | Highest priority, all agent settings |
| **Cache Originals**<br />`agents.vendor_config.*.transform.cache_originals` | Hive keeps the original of each changed request, to replay and debug. You can lock it. | The AI provider's setting | Highest priority, all agent settings |
| **Block Raw File Content**<br />`agents.vendor_config.*.transform.block_raw_file_content` | Hive keeps uncompressed file content from reaching the AI provider. You can lock it. | The AI provider's setting | Highest priority, all agent settings |
| **Minimum Compression Level**<br />`agents.vendor_config.*.transform.min_compression_level` | The least compression agents can use: None, Light, Standard or Aggressive. | No minimum | Highest priority, all agent settings |
| **Mandatory Filters**<br />`agents.vendor_config.*.transform.mandatory_filters` | Content filters Hive applies for each agent, whatever the AI provider's settings. | None | Highest priority, all agent settings |
| **Mandatory Protected Tools**<br />`agents.vendor_config.*.transform.mandatory_protected_tools` | Tools whose results Hive always compresses. | None | Highest priority, all agent settings |
| **Max Request Tokens**<br />`agents.vendor_config.*.transform.max_request_tokens` | Hive blocks a request above this many tokens. | No limit | Highest priority, all agent settings |
| **Max Cache TTL**<br />`agents.vendor_config.*.transform.max_cache_ttl_seconds` | The most seconds Hive keeps the originals. | No limit | Highest priority, all agent settings |
| **Max Audit Records**<br />`agents.vendor_config.*.transform.max_audit_records` | The most audit entries Hive keeps in memory. | No limit | Highest priority, all agent settings |
| **Min Log Lines**<br />`agents.vendor_config.*.transform.min_log_lines` | The fewest lines before Hive treats content as log output. | No minimum | Highest priority, all agent settings |
| **Binary Detection Threshold**<br />`agents.vendor_config.*.transform.max_binary_threshold` | The share of control characters, from 0.0 to 1.0, above which Hive treats content as binary. | No limit | Highest priority, all agent settings |

## Related

- [How policies work](./how-policies-work.md)
- [General policy settings](./general-settings.md)
- [Agent policy settings](./agent-settings.md)
- [Chat and session policy settings](./chat-and-session-settings.md)
