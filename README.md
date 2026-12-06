# Chat Gauge — Software Showcase

A Windows taskbar allowance meter by Robert Tucker.

**Your allowance, always in sight.**

Chat Gauge keeps a compact allowance indicator along your Windows taskbar, so you can check what remains while working in other apps.

### New in version 1.0.4

- Use Chat Gauge alongside supported ChatGPT browser tabs and sidebars, as well as the compatible desktop app.
- Minimize a previously detected browser and keep the gauge visible on the taskbar.
- Choose the connected account and workspace from **Right-click > User**, including Personal and Business choices.
- See the selected profile in hover text and the expanded Details window.

[![Chat Gauge 1.0.4 — New Features video](https://i.ytimg.com/vi/3upaZOFSxYI/hqdefault.jpg)](https://youtu.be/3upaZOFSxYI)

**[Watch the full New Features update](https://youtu.be/3upaZOFSxYI)** · **[Watch the New Features Short](https://youtube.com/shorts/3K-dgugOMLQ)**

Select the intended profile manually: Chat Gauge does not automatically follow account changes in ChatGPT. The compatible installed, signed-in local service remains required, even when the desktop window is closed.

[Version notes](CHANGELOG.md)

### Watch the original demonstration

[![Watch the Chat Gauge demonstration on YouTube](https://i.ytimg.com/vi/KGGeYRM4k4E/hqdefault.jpg)](https://youtu.be/KGGeYRM4k4E)

**[Watch the full Chat Gauge walkthrough](https://youtu.be/KGGeYRM4k4E)**

[Watch the quick overview (Short)](https://www.youtube.com/shorts/JgntccTKNxs) — allowance readings and the low-allowance warning in a brief introduction.

The preview opens on YouTube. The walkthrough starts with a real writing workflow and the interruption of checking allowance, then shows hovering, the right-click menu, allowance Details, repositioning, and an illustrated low-allowance warning.

### Get the app and stay connected

- **[Chat Gauge on Microsoft Store](https://apps.microsoft.com/detail/9PPP6KQK72T0)**
- **[Robert Tucker's YouTube channel](https://www.youtube.com/@roberttucker9675)** — demonstrations and software updates.
- **[Join Robert's Discord server](https://discord.gg/Qetauj6pH)** — software announcements, questions, and discussion.

Microsoft Store listed Chat Gauge at **$1.49 USD, one-time purchase**, checked December 2, 2026. Regional pricing and availability may differ. There is no Chat Gauge subscription.

### What Chat Gauge does

The triangle shows the **percentage remaining in the five-hour allowance for the account and workspace selected in the User menu**, returned by the compatible installed local Codex service.

Both **five-hour and weekly allowance readings** are available by hovering or opening Details. These are separate allowance windows: the triangle follows the five-hour reading, while the weekly reading is listed separately.

Chat Gauge reports remaining account allowance. It does not measure voice minutes, elapsed time, lifetime usage, every ChatGPT model limit, or a number of messages remaining. It does not provide extra allowance.

### Why I built it

I built Chat Gauge because I wanted to check my remaining Codex allowance while working in other apps, without bringing the main chat window forward.

### Compatibility

Chat Gauge can appear alongside the compatible ChatGPT/Codex desktop app or a detected ChatGPT browser view. Browser activation supports the active **chatgpt.com** tab and ChatGPT sidebar in compatible **English-language Edge/Chrome** windows. Show the supported browser view once before minimizing. Hidden browser chrome and other languages have not been verified.

Allowance readings come from your selected local-service account, rather than the account selected in the browser. Choose the matching profile from **Right-click > User**. Other chatbots are not supported. Chat Gauge is independent software by Robert Tucker and is not affiliated with or endorsed by OpenAI.

### Requirements

- Windows 11 x64.
- The compatible installed ChatGPT/Codex application and its authenticated local Codex service.
- Internet access for current allowance readings.

The desktop window may be closed during supported browser use. The compatible local service must still be installed and signed in; a browser by itself does not supply the readings. No separate API key or separate .NET installation is needed. Free-plan compatibility has not been verified.

### Install and get started

1. Install Chat Gauge from its [Microsoft Store listing](https://apps.microsoft.com/detail/9PPP6KQK72T0).
2. Install the compatible desktop companion and sign in to its local service.
3. Open **Chat Gauge** from Start and confirm the account to monitor when prompted.
4. Open the compatible desktop app, a supported ChatGPT browser tab, or the ChatGPT sidebar.
5. Right-click the triangle and choose **User** to select the intended connected account and workspace. Check the profile label in the hover popup or Details.

Microsoft Store delivers updates for the Store edition.

### Controls

| Action | Result |
| --- | --- |
| **Hover** — rest the pointer on the gauge without clicking | See five-hour and weekly allowance readings. |
| **Left-click** the gauge | Open allowance Details, including available reset information and the last reading time. |
| **Right-click** the gauge | Open the menu, including Details, User, Start with Windows, and Close meter. |
| **Right-click > User** | Select the connected account and workspace whose allowance to display. |
| **Click, hold, and drag horizontally** | Reposition the gauge along the primary taskbar. Its position is remembered. |

### Understanding the readings and warning

- Readings refresh automatically about once a minute.
- **Flashing red:** a fresh five-hour allowance reading is **10% remaining or less**.
- **Gray:** a current reading is unavailable or stale.
- Reset information describes when an allowance renews. It does not reset the app and is not a countdown predicting when a session will end.

The video uses recorded example readings. Its red-flashing warning scene is a labeled illustration, not live account data.

### Startup and closing

Right-click the gauge and use **Start with Windows** if you want automatic startup after sign-in. Windows **Settings → Apps → Startup** also controls this setting.

The gauge stays active while the compatible desktop app or a detected supported ChatGPT browser view is open. After the browser view has been detected, minimizing the browser keeps the gauge active. When no supported desktop or browser view remains open, the gauge closes.

**Close meter** hides the gauge for the current ChatGPT run. Open Chat Gauge from its shortcut to bring it back.

### If the gauge does not appear or update

1. Check that the compatible local service is installed and signed in, and that your internet connection is working.
2. Open a supported desktop or browser view. For browser use, show the active ChatGPT page or sidebar once before minimizing.
3. Open Chat Gauge again from Start.
4. Check **Right-click > User** and confirm that the selected profile matches the account and workspace you want to monitor. Switching accounts in ChatGPT does not change the gauge's selection.
5. If a connection cannot be verified, reconnect rather than relying on an old reading.

Changes to the desktop companion's local service may require a Chat Gauge update.

### Uninstall

Use **Windows Settings → Apps → Installed apps → Chat Gauge → Uninstall**. Windows manages removal of packaged settings. Uninstalling Chat Gauge does not uninstall the desktop companion.

### Actual app view

![Chat Gauge allowance Details](images/chat-gauge-details.png)

*Actual app screenshot from an earlier version; captured readings are examples. The current version also labels the selected profile in hover text and Details.*

### Promotional artwork

![Chat Gauge promotional illustration; gauge enlarged](images/chat-gauge-launch.png)

*Promotional illustration; the gauge is enlarged for visibility.*

### Feedback

Ask questions in [Robert's Discord server](https://discord.gg/Qetauj6pH) or report product issues on [this showcase's Issues](https://github.com/robertemerytucker8825/chat-gauge-showcase/issues). Include your Windows version and steps to reproduce a problem. Do not share credentials, private chats, or account details.

---

Chat Gauge is independent software by Robert Tucker, not affiliated with or endorsed by OpenAI.

This public showcase is dedicated to Chat Gauge. Other apps have their own showcases.
