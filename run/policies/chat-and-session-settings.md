# Chat and session policy settings

Each setting in a policy's Chat & Sessions group: attachments, effort levels and limits for each chat.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/policies/chat-and-session-settings](https://docs.swarmix.ai/en/run/policies/chat-and-session-settings).

The **Chat & Sessions** group of a policy sets what members can attach to a chat, the effort levels they can choose, and the limits of each chat. Open a draft policy in **Settings → Organization → Policies**, then its **Chat & Sessions** tab: the headings below are its categories. The second line of each setting is its id. For how policies reach members and how strictly they apply, see [How policies work](./how-policies-work.md).

A setting that no policy sets keeps the value in **No policy sets it**. **Several policies** says which value wins when more than one policy that reaches a member sets the setting. "Highest priority" means the value of the policy with the highest priority. "Whole section" means that the highest-priority policy that sets any setting of the section supplies all of the section's settings.

## Chat

Settings with a lock: locked, members can't change them; unlocked, they are the starting value. The Chat and Sessions settings travel together: the highest-priority policy that sets any of them supplies all of them.

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Allow File Attachments**<br />`settings.chat.file_drop_enabled` | Members can attach files to chat messages. You can lock it. | On | Highest priority, whole section |
| **Allowed File Extensions**<br />`settings.chat.file_drop_allowed_extensions` | The file extensions members can attach, separated by commas, such as `.ts,.py,.md`. Empty: all. You can lock it. | All | Highest priority, whole section |
| **Max File Size (MB)**<br />`settings.chat.file_drop_max_size_mb` | The largest file members can attach, in MB. You can lock it. | No limit | Highest priority, whole section |
| **Send Images Directly to LLM**<br />`settings.chat.images_direct_send` | Meant to choose between sending images to the model and processing them on the computer first. Studio and Hive don't read it, so it changes nothing. You can lock it. | On | Highest priority, whole section |
| **Default Effort Level**<br />`settings.chat.effort_default` | The effort level new chats start with: Low, Medium, High or Max. You can lock it. | The member's choice | Highest priority, whole section |
| **Maximum Effort Level**<br />`settings.chat.effort_max` | The highest effort level members can choose. Studio hides the levels above it. | No limit | Highest priority, whole section |
| **Allow Extended Thinking**<br />`settings.chat.thinking_budget_enabled` | Meant to allow extended thinking. Studio and Hive don't read it, so it changes nothing. You can lock it. | On | Highest priority, whole section |
| **Max Thinking Tokens**<br />`settings.chat.thinking_budget_max_tokens` | Meant to cap the tokens of extended thinking. Studio and Hive don't read it, so it changes nothing. | No limit | Highest priority, whole section |

## Sessions

Once a chat passes a limit, Hive refuses its next turn and Studio names the limit. Hive applies a limit only when a policy locks it, and Studio's policy editor has no lock for these three settings, so a limit you set there doesn't stop chats.

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Max Turns Per Session**<br />`settings.chat.session.max_turns` | The most turns in one chat. | No limit | Highest priority, whole section |
| **Max Cost Per Session (USD)**<br />`settings.chat.session.max_cost_usd` | The most one chat can cost, in US dollars, as Hive counts it. See [Model prices and limits](../ai-providers/model-prices.md). | No limit | Highest priority, whole section |
| **Idle Timeout (minutes)**<br />`settings.chat.session.idle_timeout_min` | The minutes a chat can stay idle. | No limit | Highest priority, whole section |

## Related

- [How policies work](./how-policies-work.md)
- [General policy settings](./general-settings.md)
- [Agent policy settings](./agent-settings.md)
- [Security policy settings](./security-settings.md)
