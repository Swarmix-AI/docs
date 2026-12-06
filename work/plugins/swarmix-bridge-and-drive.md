# Swarmix Bridge and Swarmix Drive

Connect your own computer to Web Studio with Swarmix Bridge, allow folders, and let cloud agents work in them through Swarmix Drive.

Read this page at [docs.swarmix.ai/en/work/plugins/swarmix-bridge-and-drive](https://docs.swarmix.ai/en/work/plugins/swarmix-bridge-and-drive).

**Swarmix Bridge** is a small app on your own computer. It lets the agents of your [Web Studio](../web-studio/how-web-studio-works.md) work in folders you allow on that computer. **Swarmix Drive** is the plugin that shows those folders when you choose an agent's working folder.

```mermaid
flowchart LR
w["Web Studio in your workspace"] -->|"Swarmix Drive"| b["Swarmix Bridge on your computer"]
b --> f["Folders you allowed"]
```

*Your cloud agents reach your folders through the Bridge.*

> [!NOTE]
> **Before you start**
> Your organization has to allow the Swarmix Bridge plugin. Install **Swarmix Drive** from the [Marketplace](./plugins-and-the-marketplace.md).

## Install Swarmix Bridge

1. In the Marketplace, open **Swarmix Bridge**.
2. Click **Download for** and your system: Windows, macOS or Linux.
3. Run the file on your computer.

The Bridge installs itself in your user folder and starts when you log in. To change that, open the Bridge's window and turn off **Start when I log in**.

## Connect your computer

1. In Studio, open **Settings** → **Your devices**.
2. Under **Computers connected to your cloud Studio**, click **Connect a computer**.
3. On your computer, open the link Studio shows, or type the code in the Bridge under **Pair this computer**.
4. Check the account and organization the Bridge shows, click **Continue in browser**, and confirm in your browser.

The code expires after a few minutes. If it expired, close the dialog and get a new one.

Swarmix emails you when a computer connects to your account, with the computer's name, its system, the organization, the IP address and an approximate place. If you didn't connect it, click **This wasn't me** in the email. The computer loses access at once.

## Allow folders

1. In the Bridge's window, under **Folders**, click **Add folder…** and choose a folder.
2. Under **What agents may do in this folder**, choose **Read only** or **Read and write**.
3. To let agents run commands in the folder, turn on **Agents may run commands here**.

A folder starts read-only. The Bridge also says whether commands stay inside the folder or can reach anything your computer account can.

## Choose a folder for an agent

1. In the agent's settings, open the **Working Directory** folder menu.
2. Choose **Folders on your computer** and pick an allowed folder.
3. To let the agent change files there, turn on **Let agents change files here**.
4. On your computer, the Bridge asks "Let agents change files?". Click **Allow read and write**, or **Keep read only**.

Until you answer on the computer, the folder shows "Waiting for your OK on the computer", and agents can read it.

## Control the Bridge

- **Pause** stops agents from using the computer until you resume.
- **Only while I have Swarmix open** lets agents use the computer only while Swarmix is open in your browser.
- **Activity** lists what Studio and its agents did on the computer. The Bridge keeps it on the computer for 30 days and doesn't send it.
- In **Settings** → **Your devices**, **Disconnect** cuts a computer off at once. Connecting it again needs a new code.

Updates and removal start from Studio and you confirm them on the computer. The Bridge restarts for an update when no agent uses the computer.

## FAQ

**The folder menu says no computer is connected.**

Connect your computer under **Settings** → **Your devices**, and check that the Bridge runs and isn't paused.

**Agents can read but not change files.**

The folder is read-only. Turn on **Let agents change files here** and allow it in the Bridge on your computer.

**Does the desktop app need the Bridge?**

No. Agents in the desktop app already work in folders on your computer.

## Related

- [Work in the browser](../web-studio/work-in-the-browser.md)
- [Your devices](../settings/your-devices.md)
