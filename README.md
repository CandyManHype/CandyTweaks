# CandyTweak

**English** · [Deutsch](README.de.md)   |   Windows x64   |   By CandyManHype

## Set up Windows once, then keep the parts you like

Choose what opens with Windows, what appears in Start and how your PC behaves while you play. CandyTweak brings 98 built-in adjustments, app management and reusable profiles together. Review a proposed setup before it changes your PC.

**[Download CandyTweak for Windows](https://github.com/CandyManHype/CandyTweaks/releases/latest/download/CandyTweaks-Setup.exe)**  ·  [Latest release](https://github.com/CandyManHype/CandyTweaks/releases/latest)  ·  **[Give feedback](https://github.com/CandyManHype/CandyHub/issues/new?title=%5BCandyTweak%5D%20)**

![CandyTweak overview with three starting profiles and a summary of the current system](docs/profile.png)

*Screenshots show example configurations. For the current version, see [Releases](https://github.com/CandyManHype/CandyTweaks/releases/latest).*

*Example overview. The visible count depends on your Windows version, hardware and whether advanced options are shown.*

## Try one change first

1. Open **Interface** and look for the option to show file extensions. Select it and check the pending changes.
2. Choose **Apply changes**. Approve the Windows administrator prompt if required. Follow any instructions to restart Explorer or sign out.
3. Check File Explorer. To undo the tweak, select the reverse change and apply it. The log helps you trace what changed.

For a bigger setup, choose **Recommended**, **Gaming PC** or **Privacy only**. Selecting a profile prepares a list. Check the apps marked for removal before you apply it. Save your own selection as a profile, export it or share a profile code.

## Beyond settings

| Task | How CandyTweak helps |
| --- | --- |
| Start with less clutter | Review installed and preinstalled apps. Disable startup entries, inspect scheduled tasks and services, or stop a background process for the current session. |
| Set up software | Select programs to install through WinGet, check for updates or update installed packages together. |
| Recover disk space | Scan temporary files and caches, review the results and select what to clean. |
| Understand what changed | Save a system baseline with **CandyGuard**. Compare programs, drivers, startup items, services, tasks and other recorded settings after an installation. |
| Keep your preferences | The optional **Watcher** can report when Windows changes an applied tweak or restore it in automatic mode. You can close the main window after making changes. |
| Prepare a fresh install | **Custom ISO** checks the Windows 11 image against Microsoft’s checksums. Choose an edition and decide which components to keep before building a new image. |
| Build your own setup | Add custom tweaks, inspect the log, save profiles and use the command line for repeatable tasks. Review custom definitions before trusting them. |

> [!IMPORTANT]
> Keep the restore point option enabled and check whether Windows created it. Regular tweaks can be undone using their saved values. Removed apps need to be reinstalled, and cleanup deletes files permanently. Some app removals affect all accounts.

## Catalogue

All 98 built-in options in version 2.0.1 are listed below. Availability varies by edition, Windows build and hardware. For example, the battery percentage needs a supported Windows 11 build and a battery. These are individual choices. Start with a few and check their effect.

<details>
<summary><strong>Privacy (35)</strong></summary>

- Minimize telemetry
- Disable telemetry tasks
- Turn off feedback requests
- Turn off tailored experiences
- Turn off Windows Error Reporting
- Don't analyze inking and typing data
- Turn off online speech recognition
- Office: turn off diagnostic data, feedback and surveys
- Visual Studio: turn off usage data
- Turn off .NET and PowerShell telemetry
- Turn off advertising ID
- Turn off ads, tips and app suggestions
- Lock screen: turn off tips and fun facts
- Turn off account notifications in Start
- Turn off Microsoft 365 and account ads in Settings
- Turn off reminders for backup, phone and Microsoft services
- No website recommendations in Start
- OneDrive: stop offering folder backup
- Don't download vendor apps for devices automatically
- Turn off web search (Bing) in Start
- Turn off search highlights
- Turn off cloud content in search
- Turn off activity history
- Don't sync the clipboard across devices
- Block location access for all apps
- Turn off Copilot
- Turn off Recall and Click to Do
- Turn off AI features in Paint and Notepad
- Remove "Ask Copilot" from the right-click menu
- Start the AI service only when needed
- Declutter Edge
- Edge: turn off Copilot and AI features
- Edge: turn off ads, Rewards and sponsored links
- Edge: stop pushing itself as default browser
- Edge no longer creates a desktop shortcut

</details>

<details>
<summary><strong>Interface (31)</strong></summary>

- Align taskbar to the left
- Hide search box in the taskbar
- Hide Task View button
- Turn off widgets
- "End task" when right-clicking the taskbar
- Show battery percentage
- Show seconds in the clock
- Don't show recently opened files
- Don't show most used apps
- More pinned apps in Start
- Hide the "Recommended" section in Start
- Hide the phone panel next to Start
- Show file extensions
- Show hidden files
- File Explorer opens "This PC"
- Remove "Gallery" from the navigation pane
- Compact view in File Explorer
- Drop " - Shortcut" from new shortcuts
- Show full path in the title bar
- Classic right-click menu (like Windows 10)
- Turn off the share bar when dragging files
- Dark mode for Windows and apps
- Always show scrollbars
- Clear sign-in background
- Turn off transparency effects
- Open submenus faster
- Alt+Tab without Edge tabs
- Turn on NumLock at startup
- Hide the Settings home page
- Turn off the snap bar at the top of the screen
- Hide the "Learn about this picture" desktop icon

</details>

<details>
<summary><strong>Gaming (12)</strong></summary>

- Turn off background recording (Game DVR)
- Turn on Game Mode
- Don't open Game Bar with the Xbox button
- Optimizations for windowed games
- Turn on hardware-accelerated GPU scheduling (HAGS)
- Turn off fullscreen optimizations globally
- Turn off mouse acceleration
- Turn off Sticky Keys prompts
- Turn off network throttling for multimedia
- Higher scheduling priority for games (MMCSS)
- "Ultimate Performance" power plan
- Turn off power throttling

</details>

<details>
<summary><strong>System (20)</strong></summary>

- No drivers via Windows Update
- No automatic restart while someone is signed in
- Defer feature updates by 1 year
- Turn off update delivery between PCs
- Turn off Fast Startup
- Turn off hibernation (delete hiberfil.sys)
- Allow long file paths
- Free up reserved storage
- Detailed messages at startup and shutdown
- Set rarely used services to "Manual"
- Start the Google updater only when needed
- Start the Adobe updater and license check only when needed
- Start the Brave updater only when needed
- Start the Dropbox updater only when needed
- Start the Intel Driver & Support Assistant only when needed
- Start the ASUS update check only when needed
- Turn off HP and Dell usage-data services
- Don't let Store apps run in the background
- Turn off SysMain (Superfetch)
- Turn off search indexing

</details>

**About the filename.** The app is called CandyTweak. The repository and installer keep the name CandyTweaks for compatibility. If you have a pre-release build numbered above 2.0.1, the updater will not downgrade it automatically. Check the version after installing manually.

## Installation and licensing

Run **CandyTweaks-Setup.exe** and open CandyTweak from the Windows Start menu. You can install CandyTweak on its own or through [CandyHub](https://github.com/CandyManHype/CandyHub). English is the default. You can switch to German in **Settings**.

- **Individual key** – Activate it in the app it belongs to. Existing individual keys still work.
- **CandyHub key** – Open **Manage licence** in CandyHub, enter your `CSU-` key and choose **Activate offline**. Restart any open apps. One key covers all three apps on this PC under the same Windows account.
- **Need a key?** Use the request option in the app’s activation window. Share your PC ID privately. Downloading the installer again on the same PC does not require another key.

Choose **Check for updates** below the logo to check GitHub. The app verifies the signature on the release information and checks the downloaded file against its checksum.

## What would you change?

**[Give feedback](https://github.com/CandyManHype/CandyHub/issues/new?title=%5BCandyTweak%5D%20)** · [Browse existing reports](https://github.com/CandyManHype/CandyHub/issues)

Which setting or profile did you use, on which Windows build? Mention what changed after applying it and whether undo worked. Please include the app version.

**Give feedback** at the bottom left opens a draft on GitHub. Opening the draft sends its text to GitHub and may save it in browser history. Review it before posting with your GitHub account. Issues are public, reviewed with AI assistance and answered in the same thread. Leave out keys, PC IDs, personal details, private logs and security vulnerabilities.

---

[CandyHub](https://github.com/CandyManHype/CandyHub)  ·  [CandyTool](https://github.com/CandyManHype/CandyTool)  ·  [CandyRacing](https://github.com/CandyManHype/CandyRacing)
