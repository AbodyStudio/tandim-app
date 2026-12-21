<p align="center">
  <img src="images/tandim.png" width="760" alt="Tandim: Miro, a purple fur ball, waves hello. The free desktop agent that works in plain sight.">
</p>

<h1 align="center">Tandim</h1>

<p align="center"><b>The free desktop agent that works in plain sight.</b><br>For Windows, Mac and Linux. Arabic and Moroccan Darija supported.</p>

<p align="center">
  <a href="downloads/v1.5.14"><img alt="Version 1.5.14" src="https://img.shields.io/badge/version-1.5.14-2F5BEA"></a>
  <img alt="Windows, Mac and Linux" src="https://img.shields.io/badge/Windows%20%7C%20Mac%20%7C%20Linux-free-2F5BEA">
  <a href="https://www.paypal.com/paypalme/abodystudio"><img alt="Donate with PayPal" src="https://img.shields.io/badge/Donate-PayPal-0070E0?logo=paypal&logoColor=white"></a>
</p>

Tandim puts a small animated character on your screen instead of a chat window. Miro, a purple fur ball, flies to each button, field and file it works on, shows each click, says what it is doing, and asks before anything risky. It opens apps, tidies folders, fills in web pages and drafts emails on Windows, Mac and Linux. Bigger jobs, like a sheet of prospects and an email to each, run as **missions**: a plan you approve first, then step by step.

Tandim uses what is already on your computer: your own browsers, the inboxes you are already signed in to, your apps and folders. It has no browser of its own and **never asks for a password**.

Tandim thinks with your own **Claude** plan (through Claude Code) or **ChatGPT** plan (through Codex CLI), signed in with your own account: no API key. With no internet it still works, using quick commands, speech on the computer and an optional free model on the computer (Ollama).

Website: https://tandim.app/

## Download

Version 1.5.14, released 20 December 2026. Free, with no account and no ads.

| System | File | Size |
|---|---|---|
| Windows 10 (2004 or later) and 11, 64-bit: installer (recommended) | [Tandim-v1.5.14-win-x64-setup.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.14/Tandim-v1.5.14-win-x64-setup.zip) | 166 MB |
| Windows, no install (portable) | [Tandim-v1.5.14-win-x64-portable.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.14/Tandim-v1.5.14-win-x64-portable.zip) | 211 MB |
| macOS 13 or later, Apple silicon (M1 and newer) | [Tandim-v1.5.14-mac-arm64.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.14/Tandim-v1.5.14-mac-arm64.zip) | 174 MB |
| macOS 13 or later, Intel | [Tandim-v1.5.14-mac-x64.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.14/Tandim-v1.5.14-mac-x64.zip) | 181 MB |
| Linux: Ubuntu 22.04 or later, Intel and AMD (also an Intel Mac running Ubuntu) | [Tandim-v1.5.14-linux-x64.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.14/Tandim-v1.5.14-linux-x64.zip) | 177 MB |
| Linux: Ubuntu 22.04 or later, ARM (also an Apple silicon Mac running Ubuntu) | [Tandim-v1.5.14-linux-arm64.zip](https://github.com/AbodyStudio/tandim-app/raw/main/downloads/v1.5.14/Tandim-v1.5.14-linux-arm64.zip) | 176 MB |

The files are in the [`downloads/v1.5.14`](downloads/v1.5.14) folder. SHA-256 of each file:

```
a0f97dc4f81e3a9c65a2b9f57172668596df412c5724a1f141c4ff6cc78fb4b3  Tandim-v1.5.14-win-x64-setup.zip
0ca3e7f9eb7e2361ad1803a43f2a40d9acae69e8febe4a8d664d0df8d695a025  Tandim-v1.5.14-win-x64-portable.zip
13ac4732f0c39c71425f81f24ed8925ca39cb16c78ca5461cec6bbdbfeb6beae  Tandim-v1.5.14-mac-arm64.zip
3660243524aa52475372380c4e21db58b6d37f97fbce19190ed543a346bbe0e6  Tandim-v1.5.14-mac-x64.zip
d08be99ac1eb5f21c220ef5baaf53b01742ea40692dbffb5ef4f580b839632ba  Tandim-v1.5.14-linux-x64.zip
a84c762a5f5ee9fb7f4e9b3327ae08a588c220717c5a8272d1a64078b0690a26  Tandim-v1.5.14-linux-arm64.zip
```

New in 1.5.14: **Tandim for Linux.** The first version for Ubuntu 22.04 or later, for Intel and AMD or ARM computers, including a Mac that runs Ubuntu. Not sure which zip? In a terminal, `uname -m` says x86_64 (take linux-x64) or aarch64 (take linux-arm64).

Also new in 1.5.14: **Miro hears you much sooner.** On short talk Whisper looked at too little sound, repeated itself and started over, so "Hi Miro" could take several seconds and what you asked could come out garbled. A name check now takes under a second. Web addresses and searches are typed right the first time (no more "lyoutube.com"): shortcut keys are pressed one at a time, and Miro checks the address bar before pressing Enter. And on Windows no PowerShell opens your microphone any more, not even Windows' own speech recognition, so Windows (Settings > Privacy and security > Microphone) lists only Tandim. Tandim for Mac and for Linux is 1.5.14 too, with the same quicker hearing.

From 1.5.13 and 1.5.12: Tandim records the microphone itself on Windows; switch between English, Arabic, French and Darija whenever you like, no more requests nobody made, answer Miro's questions out loud, "Miro, go to sleep", a calmer face, scrolling allowed by default, and Keep this PC (or Mac) awake.

From 1.5.9 and 1.5.10: the jumping cheer is only for a finished mission or a long job; after something small Miro just nods and waits for you. New resting hands, low and out to the sides.

Also since 1.5.8: Miro opens apps from the taskbar or Dock and types web searches in your browser where you can see it; after "Hi Miro" it keeps listening for your next request; you can answer its questions out loud ("yes, always allow Spotify"); and its question cards no longer freeze.

Tandim updates itself: on 1.5.6 or newer, Miro offers 1.5.14 by itself. Coming from 1.5.5 or older? Download 1.5.14 once: on Windows run the new Setup (it installs over the old one and keeps your settings); on a Mac replace Tandim in Applications. Older versions (Windows and Mac only) stay in [`downloads/v1.5.13`](downloads/v1.5.13), [`downloads/v1.5.12`](downloads/v1.5.12), [`downloads/v1.5.11`](downloads/v1.5.11), [`downloads/v1.5.10`](downloads/v1.5.10), [`downloads/v1.5.9`](downloads/v1.5.9), [`downloads/v1.5.8`](downloads/v1.5.8), [`downloads/v1.5.7`](downloads/v1.5.7) and [`downloads/v1.5.6`](downloads/v1.5.6).

### The first time you open it

Tandim is not code-signed yet, so your computer warns you once.

- **Windows:** unzip the file and run Tandim Setup. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**.
- **Mac:** double-click the zip and drag Tandim into Applications, then open it. When macOS says it cannot check Tandim, click Done. Open **System Settings > Privacy & Security**, scroll down, and next to "Tandim was blocked" click **Open Anyway**.
- **Linux:** extract the zip, open a terminal in the folder it made (right-click inside it, **Open in Terminal**) and type `bash install.sh`. Tandim installs for your account only, with no sudo, and asks before adding anything Ubuntu lacks. For Miro to work every app, sign in with **Ubuntu on Xorg** (sign out, click your name, then the gear at the bottom right): Ubuntu's default Wayland session does not let any app reach other apps' windows, so there Tandim can only talk, answer and handle files.

Then Get started opens and sets up Claude Code or Codex with you, one click each.

### What you need

- Windows 10 (version 2004 or later) or Windows 11, 64-bit, or macOS 13 Ventura or later, or Ubuntu 22.04 or later (64-bit, best on the Ubuntu on Xorg session).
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
- **No passwords.** Tandim never asks for, sees or keeps a password. It never reads cookies, saved passwords, the Keychain or the keyring. When a site needs you to sign in, it asks you to do it yourself.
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

Claude and Claude Code are trademarks of Anthropic. ChatGPT and Codex are trademarks of OpenAI. Windows is a trademark of Microsoft; Mac and macOS are trademarks of Apple; Linux is a trademark of Linus Torvalds; Ubuntu is a trademark of Canonical. Tandim is independent and is not affiliated with or endorsed by them.
