<p align="center">
  <img src="images/tandim.png" width="760" alt="Tandim: Miro, a purple fur ball, waves hello. The free desktop agent that works in plain sight.">
</p>

<h1 align="center">Tandim</h1>

<p align="center"><b>The free desktop agent that works in plain sight.</b><br>For Windows, Mac and Linux. Arabic and Moroccan Darija supported.</p>

<p align="center">
  <a href="https://github.com/AbodyStudio/tandim-app/releases/tag/v1.5.23"><img alt="Version 1.5.23" src="https://img.shields.io/badge/version-1.5.23-2F5BEA"></a>
  <img alt="Windows, Mac and Linux" src="https://img.shields.io/badge/Windows%20%7C%20Mac%20%7C%20Linux-free-2F5BEA">
  <a href="https://www.paypal.com/paypalme/abodystudio"><img alt="Donate with PayPal" src="https://img.shields.io/badge/Donate-PayPal-0070E0?logo=paypal&logoColor=white"></a>
</p>

Tandim puts a small animated character on your screen instead of a chat window. Miro, a purple fur ball, flies to each button, field and file it works on, shows each click, says what it is doing, and asks before anything risky. It opens apps, tidies folders, fills in web pages and drafts emails on Windows, Mac and Linux. Bigger jobs, like a sheet of prospects and an email to each, run as **missions**: a plan you approve first, then step by step.

Tandim uses what is already on your computer: your own browsers, the inboxes you are already signed in to, your apps and folders. It has no browser of its own and **never asks for a password**.

Tandim thinks with your own **Claude** plan (through Claude Code) or **ChatGPT** plan (through Codex CLI), signed in with your own account: no API key. With no internet it still works, using quick commands, speech on the computer and an optional free model on the computer (Ollama).

Website: https://tandim.app/

## Download

Version 1.5.23, released 28 December 2026. Free, with no account and no ads.

| System | File | Size |
|---|---|---|
| Windows 10 (2004 or later) and 11, 64-bit: installer (recommended) | [Tandim-v1.5.23-win-x64-setup.zip](https://github.com/AbodyStudio/tandim-app/releases/download/v1.5.23/Tandim-v1.5.23-win-x64-setup.zip) | 167 MB |
| Windows, no install (portable) | [Tandim-v1.5.23-win-x64-portable.zip](https://github.com/AbodyStudio/tandim-app/releases/download/v1.5.23/Tandim-v1.5.23-win-x64-portable.zip) | 211 MB |
| macOS 13 or later, Apple silicon (M1 and newer) | [Tandim-v1.5.23-mac-arm64.zip](https://github.com/AbodyStudio/tandim-app/releases/download/v1.5.23/Tandim-v1.5.23-mac-arm64.zip) | 174 MB |
| macOS 13 or later, Intel | [Tandim-v1.5.23-mac-x64.zip](https://github.com/AbodyStudio/tandim-app/releases/download/v1.5.23/Tandim-v1.5.23-mac-x64.zip) | 181 MB |
| Linux: Ubuntu 22.04 or later, Intel and AMD (also an Intel Mac running Ubuntu) | [Tandim-v1.5.23-linux-x64.zip](https://github.com/AbodyStudio/tandim-app/releases/download/v1.5.23/Tandim-v1.5.23-linux-x64.zip) | 177 MB |
| Linux: Ubuntu 22.04 or later, ARM (also an Apple silicon Mac running Ubuntu) | [Tandim-v1.5.23-linux-arm64.zip](https://github.com/AbodyStudio/tandim-app/releases/download/v1.5.23/Tandim-v1.5.23-linux-arm64.zip) | 177 MB |

The files are those of the [v1.5.23 Release](https://github.com/AbodyStudio/tandim-app/releases/tag/v1.5.23); the same zips are in the [`downloads/v1.5.23`](downloads/v1.5.23) folder. SHA-256 of each file:

```
891099389a19689501e2eb97bb46ae63c1545953921e0fafa26ae27718d988cd  Tandim-v1.5.23-win-x64-setup.zip
4125274198ca9e2e760931d14e13ce53d0ace81a80a18bf2aefc0c13cb03ae04  Tandim-v1.5.23-win-x64-portable.zip
6bffbf449d87e77a414dfc1d47fc7dfa00399e43833b3665092d4db4beb46b33  Tandim-v1.5.23-mac-arm64.zip
25412a5f817bdadedf851c1800444e8b0df96904a84f33a060649bc035b0472c  Tandim-v1.5.23-mac-x64.zip
c5379d0c024a043508855a5e4909ec5e89873bf2e03a3676b0372ff55b7433f8  Tandim-v1.5.23-linux-x64.zip
54cf07d74381ad04de87028e093e4034778d02920864c27d6721cf0b63513519  Tandim-v1.5.23-linux-arm64.zip
```

New in 1.5.23: **Miro clicks only what it saw, and checks its work.** Before a click, Miro checks that the spot still looks the way it did in the screenshot: if something moved, scrolled or opened there, it looks again instead of clicking. After a click, a drag or a scroll it sees the screen again at once. It says a job is done only after checking it (the email in Sent, the file in the folder), each mission step says how it was checked, and a mission that stopped half way checks what was already done, so nothing is sent or posted twice.

From 1.5.22: **A natural voice for Miro, if you want it.** In Settings > Shortcuts and voice, turn on Natural voice for a clearer, more human voice, made on your computer with no internet, in English, French or Arabic. It is off at first and none of it is inside Tandim, so Tandim stays light: turning it on downloads the voice engine (45 MB) and the voice for your language (63 MB) once. **Close Tandim by voice:** "Miro, shut down" or "close Tandim" closes it, and "hang up" or "turn off your microphone" turns Miro's ears off.

From 1.5.18: **Answer Miro out loud.** When Miro asks you something with choices ("What should I do with the email?"), just say one: "send it", "keep it as a draft", "the second one", in English, French or Arabic. No click and no "Hi Miro" needed.

From 1.5.17: **Right-click Miro for the menu.** Right-click Miro on the screen (Control+click on a Mac) and the menu of the Tandim icon opens right next to it, with every Settings page and the new **Check for updates**.

From 1.5.16: **A dictation key.** Hold Ctrl+Alt+Space (Command+Shift+Space on a Mac) and talk, or tap it, talk and tap again: what you say is typed where your text cursor is, in any app, piece by piece as you pause. No "type", no "Hi Miro" and no AI: Whisper writes it down on your computer, offline, and nothing you dictate is kept. It needs nothing but Tandim: no internet, no Ollama, no Claude Code or Codex. Say "scratch that" ("efface ça" in French, "امسح هذا" in Arabic) to take back what was just typed. It never types in a password box or in an app you blocked.

From 1.5.15: **Miro types what you say, your way.** Say "type" and what to write: um and uh are left out, and "comma", "new line" or "full stop" become the real thing. Your own words (names, brands, places) are spelled your way, and **snippets**, like your signature or address, are typed by name. New lines go in as Shift+Enter, so a chat does not send half a message.

From 1.5.14: **Tandim for Linux**, for Ubuntu 22.04 or later on Intel and AMD or ARM computers, including a Mac that runs Ubuntu (in a terminal, `uname -m` says x86_64: take linux-x64, or aarch64: take linux-arm64). Miro also hears you much sooner, types web addresses right the first time, and on Windows no PowerShell opens your microphone any more.

From 1.5.13 and 1.5.12: Tandim records the microphone itself on Windows; switch between English, Arabic, French and Darija whenever you like, no more requests nobody made, answer Miro's questions out loud, "Miro, go to sleep", a calmer face, scrolling allowed by default, and Keep this PC (or Mac) awake.

From 1.5.9 and 1.5.10: the jumping cheer is only for a finished mission or a long job; after something small Miro just nods and waits for you. New resting hands, low and out to the sides.

Also since 1.5.8: Miro opens apps from the taskbar or Dock and types web searches in your browser where you can see it; after "Hi Miro" it keeps listening for your next request; you can answer its questions out loud ("yes, always allow Spotify"); and its question cards no longer freeze.

Tandim updates itself: on 1.5.6 or newer, Miro offers 1.5.23 by itself. Coming from 1.5.5 or older? Download 1.5.23 once: on Windows run the new Setup (it installs over the old one and keeps your settings); on a Mac replace Tandim in Applications. Older versions stay in [`downloads/v1.5.22`](downloads/v1.5.22), [`downloads/v1.5.21`](downloads/v1.5.21), [`downloads/v1.5.20`](downloads/v1.5.20), [`downloads/v1.5.19`](downloads/v1.5.19), [`downloads/v1.5.18`](downloads/v1.5.18), [`downloads/v1.5.17`](downloads/v1.5.17), [`downloads/v1.5.16`](downloads/v1.5.16), [`downloads/v1.5.15`](downloads/v1.5.15) and [`downloads/v1.5.14`](downloads/v1.5.14) (Windows, Mac and Linux), and for Windows and Mac only [`downloads/v1.5.13`](downloads/v1.5.13), [`downloads/v1.5.12`](downloads/v1.5.12), [`downloads/v1.5.11`](downloads/v1.5.11), [`downloads/v1.5.10`](downloads/v1.5.10), [`downloads/v1.5.9`](downloads/v1.5.9), [`downloads/v1.5.8`](downloads/v1.5.8), [`downloads/v1.5.7`](downloads/v1.5.7) and [`downloads/v1.5.6`](downloads/v1.5.6).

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
| **Typing what you say** | Hold the dictation key (Ctrl+Alt+Space, or Command+Shift+Space on a Mac) and talk: what you say is typed where your cursor is, in any app. Or say "type" and the words. Leaves out the ums, turns "comma" or "new line" into the real thing, and "scratch that" takes back what was just typed. Your names are spelled your way, and snippets, like your signature, are typed by name. Never in a password box. | "Type see you at ten, full stop"<br>"Type my signature"<br>"Scratch that" |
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
