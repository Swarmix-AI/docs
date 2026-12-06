# General policy settings

Each setting in a policy's General group: appearance, the features Studio shows, and updates, with what it does, its value when no policy sets it, and how policies combine.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/policies/general-settings](https://docs.swarmix.ai/en/run/policies/general-settings).

The **General** group of a policy sets how Studio looks, which features it shows, and how it updates. Open a draft policy in **Settings → Organization → Policies**, then its **General** tab: the headings below are its categories. The second line of each setting is its id. For how policies reach members and how strictly they apply, see [How policies work](./how-policies-work.md).

A setting that no policy sets keeps the value in **No policy sets it**. **Several policies** says which value wins when more than one policy that reaches a member sets the setting. "Highest priority" means the value of the policy with the highest priority. "Whole section" means that the highest-priority policy that sets any setting of the section supplies all of the section's settings.

## Appearance

Each setting has a lock. Locked, members can't change it. Unlocked, it is the starting value and members can change it.

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Theme**<br />`settings.theme` | Studio's colour theme: Overture (dark blue), Graphite (dark grey), Ember (warm amber) or Daylight (light). You can lock it. | Overture | Highest priority |
| **Send Message**<br />`settings.send_key` | The keys that send a chat message: Ctrl + Enter, Shift + Enter or Enter. You can lock it. | Ctrl + Enter | Highest priority |
| **Chat Style**<br />`settings.chat_style` | The layout of chat transcripts: Default, Claude, ChatGPT or Gemini. You can lock it. | Default | Highest priority |
| **Tool Colors**<br />`settings.tool_colors` | How chats colour tool activity and the allow, deny, send and stop buttons: Colorful, Subtle or Monochrome. You can lock it. | Colorful | Highest priority |
| **Multiple Screens**<br />`settings.multi_screen` | Up to three screens in the main window, each with its own project and layout. Off: one screen, and the title bar hides the screen switcher. You can lock it. | On | Highest priority |
| **Navigation**<br />`settings.navigation` | **Project view**: one project at a time, with its agents and tools in the side menu. **Chat view**: an assistant helps you start. You can lock it. | Project view | Highest priority |
| **Show Recent Files**<br />`settings.show_recent_files` | Recently opened files on the Home page. While it is off, Studio doesn't read the computer's list of recent files. You can lock it. | Off | Highest priority |
| **Language**<br />`settings.language` | Studio's language. English is the only choice. You can lock it. | English | Highest priority |

## Feature Gates

These switches apply whenever a policy reaches a member, in each enforcement mode. A switch set to off or hidden in any policy that reaches the member wins.

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Voice Input**<br />`features.voice` | Voice input in chats. You choose whether it is on and whether Studio shows it. | On, shown | Off or hidden in any policy wins |
| **Plugin Marketplace**<br />`features.marketplace` | Whether Studio shows the plugin **Marketplace**. | Shown | Off or hidden in any policy wins |
| **Browse Server**<br />`features.browse_server` | Whether the side menu shows the server browser. | Shown | Off or hidden in any policy wins |
| **Show Intelligence**<br />`features.intelligence` | Whether the side menu shows **Intelligence**. | Shown | Off or hidden in any policy wins |
| **Intelligence — Chat session metrics**<br />`features.intelligence.session_metrics` | Whether solo and crew chats show the current chat's risk gauge and metrics at the top. | Shown | Off or hidden in any policy wins |
| **Intelligence — Teams**<br />`features.intelligence.teams` | Whether admins see the organization's **Teams** view in Intelligence. | Shown | Off or hidden in any policy wins |
| **Intelligence — Offices**<br />`features.intelligence.offices` | Whether admins see the organization's **Offices** view. | Shown | Off or hidden in any policy wins |
| **Intelligence — Board**<br />`features.intelligence.board` | Whether admins see the organization's **Board** view. | Shown | Off or hidden in any policy wins |
| **Intelligence — Effectiveness**<br />`features.intelligence.effectiveness` | Whether admins see the **Effectiveness** view: outcomes, friction and spend. | Shown | Off or hidden in any policy wins |
| **Intelligence — Risk & data**<br />`features.intelligence.risk` | Whether admins see the **Risk & data** view: alerts, tool risk, permissions and sensitive data. | Shown | Off or hidden in any policy wins |
| **Intelligence — Value**<br />`features.intelligence.value` | Whether admins see the **Value** view: value returned, adoption, model fit and maturity. | Shown | Off or hidden in any policy wins |

## Updates

Each setting has a lock. These settings travel together: the highest-priority policy that sets any of them supplies all three. See [Updates](../install/updates.md).

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Auto-Update App**<br />`settings.updates.auto_update_app` | Studio downloads and prepares app updates by itself, and asks the member before it installs one. You can lock it. | On | Highest priority, whole section |
| **Auto-Download Plugins**<br />`settings.updates.auto_download_plugins` | Studio downloads plugin updates in the background and installs them at the next restart. You can lock it. | On | Highest priority, whole section |
| **Download Policy**<br />`settings.updates.download_policy` | **Always** downloads on any connection. **Unmetered only** skips metered connections. You can lock it. | Always | Highest priority, whole section |

## Related

- [How policies work](./how-policies-work.md)
- [Agent policy settings](./agent-settings.md)
- [Chat and session policy settings](./chat-and-session-settings.md)
- [Security policy settings](./security-settings.md)
