# Jarvis

Jarvis is a voice assistant for the Mac that knows your notes. You talk, he answers out loud, and your notes hang on a black screen as a slowly turning web of spheres; when he answers from a note, that sphere lights up. He searches the web, saves new notes for you, gives you a morning briefing, keeps reminders, timers and alarms, runs your Shortcuts, and can take over your mouse and keyboard to do a job on your screen when you ask. He thinks with Claude or ChatGPT, signed in with your own account.

The look follows the original Jarvis screen from Zubair Trabzada's videos.

## Install

1. Download `Jarvis-<version>.zip` from the [latest release](https://github.com/Jewels717/jarvis/releases/latest).
2. Unzip it, and drag Jarvis into your Applications folder.
3. Open Jarvis. The first time, macOS says it can't check the app for malicious software. Go to System Settings → Privacy & Security, scroll down, and click "Open Anyway" next to the line about Jarvis. You only do this once.

## What you need

- **An Apple Silicon Mac** (M1 or newer). On an Intel Mac, first install Python 3.11 or newer from [python.org/downloads](https://www.python.org/downloads/).
- **One AI brain, signed in with your own account**, so no API key is needed: Claude (the default) or ChatGPT. One is enough, and you can add the other later. Each tool signs you in itself, in your browser, so Jarvis never sees your password.
  - **Claude** needs a Claude Pro or Max plan, because the free plan doesn't include Claude Code. Install it in Terminal: `curl -fsSL https://claude.ai/install.sh | bash`. Then open a new Terminal window, type `claude`, log in with your Claude account, and type `/exit`.
  - **ChatGPT** runs through OpenAI's Codex tool with your ChatGPT account. OpenAI lists Codex for paid plans; a free account may work too, so try it. Install it in Terminal: `curl -fsSL https://chatgpt.com/codex/install.sh | sh`. Then open a new Terminal window and type `codex login`. Your browser opens: sign in with your ChatGPT account.

## Updates

Jarvis checks for a new version every 6 hours and asks before installing it. Every update is signed, and he installs only an update signed with the release key built into the app. Your notes and settings are never touched.
