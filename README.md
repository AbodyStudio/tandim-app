<p align="center">
  <img src="images/tandim.png" width="760" alt="Tandim: Miro, a purple fur ball, waves hello. The free desktop agent that works in plain sight.">
</p>

<h1 align="center">Tandim</h1>

<p align="center"><b>The free desktop agent that works in plain sight.</b><br>For Windows and Mac. Arabic and Moroccan Darija supported.</p>

<p align="center">
  <a href="downloads/v1.5.6"><img alt="Version 1.5.6" src="https://img.shields.io/badge/version-1.5.6-2F5BEA"></a>
  <img alt="Windows and Mac" src="https://img.shields.io/badge/Windows%20%7C%20Mac-free-2F5BEA">
  <a href="https://www.paypal.com/paypalme/abodystudio"><img alt="Donate with PayPal" src="https://img.shields.io/badge/Donate-PayPal-0070E0?logo=paypal&logoColor=white"></a>
</p>

Tandim puts a small animated character on your screen instead of a chat window. Miro, a purple fur ball, flies to each button, field and file it works on, shows each click, says what it is doing, and asks before anything risky. It opens apps, tidies folders, fills in web pages and drafts emails on Windows and Mac. Bigger jobs, like a sheet of prospects and an email to each, run as **missions**: a plan you approve first, then step by step.

Tandim uses what is already on your computer: your own browsers, the inboxes you are already signed in to, your apps and folders. It has no browser of its own and **never asks for a password**.

Tandim thinks with your own **Claude** plan (through Claude Code) or **ChatGPT** plan (through Codex CLI), signed in with your own account: no API key. With no internet it still works, using quick commands, speech on the computer and an optional free model on the computer (Ollama).

Website: https://tandim.app/

## Download

Version 1.5.6, released 19 December 2026. Free, with no account and no ads.

| System | File | Size |
|---|---|---|
| Windows 10 (2004 or later) and 11, 64-bit: installer (recommended) | [Tandim-v1.5.6-win-x64-setup.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.6/Tandim-v1.5.6-win-x64-setup.zip) | 114 MB |
| Windows, no install (portable) | [Tandim-v1.5.6-win-x64-portable.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.6/Tandim-v1.5.6-win-x64-portable.zip) | 157 MB |
| macOS 13 or later, Apple silicon (M1 and newer) | [Tandim-v1.5.6-mac-arm64.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.6/Tandim-v1.5.6-mac-arm64.zip) | 120 MB |
| macOS 13 or later, Intel | [Tandim-v1.5.6-mac-x64.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.6/Tandim-v1.5.6-mac-x64.zip) | 127 MB |

The files are in the [`downloads/v1.5.6`](downloads/v1.5.6) folder. SHA-256 of each file:

```
ca615e4fc04d4c48ee1931dbabb094f43e9b5c23fcf593ea58b6debadda8d323  Tandim-v1.5.6-win-x64-setup.zip
593a4dc89e8326ecb044eaf5f2e380a17feed88fcd1e99ff69e47442c1a7982d  Tandim-v1.5.6-win-x64-portable.zip
9df810238f9a1fda7e202e65ef55a2d784e23e25d5492e18ef18aa219d7be231  Tandim-v1.5.6-mac-arm64.zip
2a350a870327f1a961f79fda5fe1cf1ac1cb8c6bb1bc3365bca9b8aeaa1a0920  Tandim-v1.5.6-mac-x64.zip
```

New in 1.5.6: **Tandim updates itself.** When a new version is out, Miro asks, then downloads it, checks it, installs it over the old one and starts again, with your settings. No uninstalling, and never during a task. Check any time in Settings > About. Coming from 1.5.5 or older? Download 1.5.6 once: on Windows run the new Setup (it installs over the old one and keeps your settings); on a Mac replace Tandim in Applications.

### The first time you open it

Tandim is not code-signed yet, so your computer warns you once.

- **Windows:** unzip the file and run Tandim Setup. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**.
- **Mac:** double-click the zip and drag Tandim into Applications, then open it. When macOS says it cannot check Tandim, click Done. Open **System Settings > Privacy & Security**, scroll down, and next to "Tandim was blocked" click **Open Anyway**.

Then Get started opens and sets up Claude Code or Codex with you, one click each.

### What you need

- Windows 10 (version 2004 or later) or Windows 11, 64-bit, or macOS 13 Ventura or later.
- A Claude plan (Pro or Max) for Claude Code, or a ChatGPT plan for Codex CLI. Tandim installs them and signs you in with your own account. Or, with no plan and no internet, a free model on your computer (Ollama).
- A microphone if you want to talk to Miro. Speech is heard on your computer.

## What you can ask Miro to do

Say it ("Hi Miro, ...") or type it, in your own words. Miro does the work on your screen, step by step, and asks before anything risky.

| | What Miro does | Try saying |
|---|---|---|
| **Files and folders** | Tidies, finds, moves, copies, renames and creates files and folders. Deleting asks you first, and Undo puts things back. | "Sort my Downloads into folders by type"<br>"Find the invoices I saved in December" |
| **The web and YouTube** | Works in your own browsers, where you are already signed in: opens sites, searches, reads pages, clicks, fills in forms and plays videos. It never types passwords. | "Play relaxing piano music on YouTube"<br>"What is the weather tomorrow in Casablanca?" |
| **Email** | Uses the inboxes you already have open: Gmail, Outlook or Yahoo Mail in your browser, Outlook on Windows, Apple Mail on the Mac. It sums up what is new and writes drafts. Nothing is sent without your yes. | "What came in today?"<br>"Reply to Karim that Thursday works" |
| **Missions** | Whole jobs, step by step: research on the web, an Excel sheet with the results, and emails you check on one card before any is sent. | "Find 20 restaurants in Rabat without a website and put them in a sheet" |
| **Apps and windows** | Opens apps, switches between windows, clicks buttons and types for you, in almost any app. | "Open Notepad and write a shopping list" |
| **Drawing** | Draws with the mouse in Paint and other drawing apps, stroke by stroke. | "Draw a flower in Paint" |
| **Shows you how** | Points at the right place on your screen, so you learn it yourself. | "Where do I change the wallpaper?" |
| **Quick commands** | Timers, reminders, notes, sums, unit conversions, volume and screenshots, with no AI at all, even offline. | "Set a timer for 10 minutes"<br>"10 km in miles" |

It understands English, Arabic, Moroccan Darija and French, mixed if you like, and answers in the language you used:

- "هاي ميرو، حل ليا يوتيوب" (Darija: "Hi Miro, open YouTube for me")
- "Miro, ouvre mes téléchargements" (French: "Miro, open my downloads")

## How it works for you

- **Works in plain sight.** Miro moves to what it works on, so you always see what is happening.
- **No passwords.** Tandim never asks for, sees or keeps a password. It never reads cookies, saved passwords or the Keychain. When a site needs you to sign in, it asks you to do it yourself.
- **Asks first.** Deleting files, sending email or messages, running commands, paying and installing always need your yes. Undo lasts 30 days.
- **"Hi Miro" wake word**, heard on your computer with no internet. Nothing you say is logged.
- **Works offline**: quick commands, speech and the brain on your computer keep working.
- **Three characters**: Miro (the default), Machi the white kitten and Neko the cream kitten.

## Help and contact

Made by **AbodyStudio Limited**, Tangier, Morocco. https://abodystudio.com/

- Email: Support@abodystudio.com (questions and bug reports)
- WhatsApp: +212 663 033 383
- Donate: https://www.paypal.com/paypalme/abodystudio

## License

Tandim is free to use, at home or at work. It is not open source, and its source code is not published. See [LICENSE.txt](LICENSE.txt).

This repository holds only the downloads (in [`downloads/`](downloads/)), the list of the latest version that Tandim checks for updates ([`latest.json`](latest.json)), this README and the license.

Claude and Claude Code are trademarks of Anthropic. ChatGPT and Codex are trademarks of OpenAI. Windows is a trademark of Microsoft; Mac and macOS are trademarks of Apple. Tandim is independent and is not affiliated with or endorsed by them.
