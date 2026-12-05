# Chat Gauge — Software Showcase

A Windows taskbar allowance meter by Robert Tucker.

**Your allowance, always in sight.**

Chat Gauge keeps a compact allowance indicator along your Windows taskbar, so you can check what remains while working in other apps.

### Watch the demonstration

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

The triangle shows the **percentage remaining in the active five-hour account allowance** returned by the compatible desktop app's local Codex service.

Both **five-hour and weekly allowance readings** are available by hovering or opening Details. These are separate allowance windows: the triangle follows the five-hour reading, while the weekly reading is listed separately.

Chat Gauge reports remaining account allowance. It does not measure voice minutes, elapsed time, lifetime usage, every ChatGPT model limit, or a number of messages remaining. It does not provide extra allowance.

### Why I built it

I built Chat Gauge because I wanted to check my remaining Codex allowance while working in other apps, without bringing the main chat window forward.

### Compatibility

Compatibility: Chat Gauge supports only allowance readings provided by the compatible ChatGPT/Codex desktop app and its local Codex service. Other chatbots are not supported. Chat Gauge is independent software by Robert Tucker and is not affiliated with or endorsed by OpenAI.

### Requirements

- Windows 11 x64.
- The compatible installed ChatGPT/Codex desktop app, signed in and running with its local Codex service.
- Internet access for current allowance readings.

The desktop companion may remain in the background or minimized. **The browser alone is not sufficient for this release.** No separate API key or separate .NET installation is needed.

### Install and get started

1. Install Chat Gauge from its [Microsoft Store listing](https://apps.microsoft.com/detail/9PPP6KQK72T0).
2. Open the compatible desktop companion and sign in.
3. Open **Chat Gauge** from Start.
4. Find the triangle along the primary Windows taskbar.

Microsoft Store delivers updates for the Store edition.

### Controls

| Action | Result |
| --- | --- |
| **Hover** — rest the pointer on the gauge without clicking | See five-hour and weekly allowance readings. |
| **Left-click** the gauge | Open allowance Details, including available reset information and the last reading time. |
| **Right-click** the gauge | Open the menu: Chat Gauge Details, Start with Windows, and Close meter. |
| **Click, hold, and drag horizontally** | Reposition the gauge along the primary taskbar. Its position is remembered. |

### Understanding the readings and warning

- Readings refresh automatically about once a minute.
- **Flashing red:** a fresh five-hour allowance reading is **10% remaining or less**.
- **Gray:** a current reading is unavailable or stale.
- Reset information describes when an allowance renews. It does not reset the app and is not a countdown predicting when a session will end.

The video uses recorded example readings. Its red-flashing warning scene is a labeled illustration, not live account data.

### Startup and closing

Right-click the gauge and use **Start with Windows** if you want automatic startup after sign-in. Windows **Settings → Apps → Startup** also controls this setting.

The gauge appears while the compatible desktop companion runs. Minimizing that app does not close the gauge; fully exiting it does.

**Close meter** hides the gauge for the current companion-app run. Open Chat Gauge from its shortcut to bring it back.

### If the gauge does not appear or update

1. Check that the compatible desktop companion is open and signed in.
2. Check the internet connection.
3. Open Chat Gauge again from Start.

Changes to the desktop companion's local service may require a Chat Gauge update.

### Uninstall

Use **Windows Settings → Apps → Installed apps → Chat Gauge → Uninstall**. Windows manages removal of packaged settings. Uninstalling Chat Gauge does not uninstall the desktop companion.

### Actual app view

![Chat Gauge allowance Details](images/chat-gauge-details.png)

*Actual app screenshot; captured readings are an example, not a live account reading.*

### Promotional artwork

![Chat Gauge promotional illustration; gauge enlarged](images/chat-gauge-launch.png)

*Promotional illustration; the gauge is enlarged for visibility.*

### Feedback

Ask questions in [Robert's Discord server](https://discord.gg/Qetauj6pH) or report product issues on the [this showcase's Issues](https://github.com/robertemerytucker8825/chat-gauge-showcase/issues). Include your Windows version and steps to reproduce a problem. Do not share credentials, private chats, or account details.

---

Chat Gauge is independent software by Robert Tucker, not affiliated with or endorsed by OpenAI.

This public showcase is dedicated to Chat Gauge. Other apps have their own showcases.
