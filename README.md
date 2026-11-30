# Easier Said (beta)

Hold a key, talk, let go. Your words appear wherever your cursor is.
Speech is turned into text on your Mac. Nothing you say is sent anywhere.

This repo holds the beta downloads and the bug tracker. Thanks for testing.

## What you need

- A Mac with Apple silicon (M1 or newer)
- macOS 26 or later (Apple menu > About This Mac)
- About 2 GB free if you choose the Whisper engine (nothing extra for Apple's engine), plus about 2.5 GB for the optional smarter cleanup

## Install

1. Download the newest `EasierSaid-x.y.z.dmg` from [Releases](../../releases/latest).
2. Open it and drag **Easier Said** onto **Applications**.
3. Eject the disk image, then open Easier Said from your Applications folder.
   Run it from Applications, not from Downloads or the disk image: macOS
   forgets its permissions every time otherwise.
4. The first time, macOS says it can't verify the app. Click **Done** (not
   Move to Trash). Open System Settings > Privacy & Security, scroll down to
   Security, click **Open Anyway** next to Easier Said, and confirm with your
   password. You only do this once. (Coming soon: a notarized build that skips
   this step.)
5. A setup window walks you through four screens: your name, two
   permissions, the speech engine, and your talk key, with a box to try it out.

Easier Said lives in the menu bar, up by the clock. Click the bracket icon for
recent dictations and Settings.

## Using it

| Do this | To |
|---|---|
| Hold **Fn**, talk, let go | Type what you said at the cursor |
| Double-tap **Fn** | Talk hands-free. Tap again to stop |
| **Esc** | Cancel |
| Control + Option + Space | Start or stop without holding a key |
| **Control + Option + V** | Pick from the last 10 things you copied or dictated, and paste it |
| Say "Brain dump" | Record a long ramble and get it organized (needs the local model below) |

Every dictation also lands on your clipboard. If it went into the wrong
window, click where it belongs and press Command + V.

You can change the talk key to Right Option or Right Command in Settings > Dictation.

## Speech engines

| Engine | Good for | Download |
|---|---|---|
| Whisper turbo (recommended) | The most accurate, especially names and jargon | 1.6 GB once (632 MB on Macs under 16 GB), then a few minutes of tuning. Apple's engine fills in meanwhile |
| Apple on-device | Starting right away | None. macOS fetches small language files |

Both run on your Mac. Switch any time in Settings > Dictation.

**Optional:** with [Ollama](https://ollama.com/download) installed and
`qwen3:4b-instruct` pulled, Easier Said also removes ums, applies
self-corrections ("Tuesday, no, Wednesday"), and organizes Brain Dumps.
Everything else works without it.

## Updating

Easier Said checks once a day and shows an **Update** key in its menu when a
new version is out. To update: quit Easier Said (menu > Quit), download the new
disk image, drag the app onto Applications and choose Replace, then open it.
Your settings and words carry over, and so do permissions while the app's
signature stays the same. If a release notes a new signature, switch
Accessibility off and on again once.

## Something wrong?

| Problem | Fix |
|---|---|
| Nothing gets typed | System Settings > Privacy & Security > Accessibility: switch Easier Said off and on again. If it is not listed, add it with + from Applications |
| Fn opens the emoji picker | System Settings > Keyboard > "Press 🌐 key to" > Do Nothing |
| Whisper never finishes downloading | Some work networks block the download (from huggingface.co). Choose Apple on-device in Settings > Dictation |
| "I couldn't make out any words" | Check the microphone in System Settings > Sound > Input, and that Easier Said is allowed in Privacy & Security > Microphone |

To report a bug: Settings > About > **Copy details**, then **Report…** and
paste the details in. They hold versions and settings only, never your words.

## Free, with a coffee jar

Easier Said is free: no ads, no account, no trial. If it gives you time
back and you'd like to chip in, there's a **Buy me a coffee** key in
Settings > About (and the Sponsor button on this page). It opens the page in
your browser; the app sends nothing about you.

## Privacy, for you and your IT team

| Question | Answer |
|---|---|
| Does audio or text leave the Mac? | No. Speech is turned into text on the Mac, by Whisper (WhisperKit) or Apple's on-device recognizer. Cleanup, if used, runs in Ollama on the same Mac |
| What does it connect to? | huggingface.co, to download the Whisper model if you choose it (once; later launches load it from disk). Apple, through macOS, for the on-device language files. api.github.com, once a day, to check for a new version (a plain request with nothing about you). Ollama at 127.0.0.1, if installed. Nothing else, and no analytics |
| Why Microphone? | To hear you, only while the talk key is held or hands-free is on |
| Why Accessibility? | To paste your words into the app you are using, and to read that app's name, window title and selected text so cleanup can spell names right and match the style. It refuses password fields. Switch off "Use what's on screen" in Settings > Home |
| What is stored? | In `~/Library/Application Support/EasierSaid/` on your Mac: recent dictations (text, app name, window title), your word list, stats, recordings (deleted after 3 days by default), and the last 10 clipboard items |
| Does the clipboard history keep passwords? | No. It skips anything password managers mark as concealed, anything copied while a password field is active, and apps on its never-read list. Switch it off, which also deletes it, in Settings > Privacy and storage > Clipboard |
| How do I remove it? | Quit it, delete it from Applications, delete `~/Library/Application Support/EasierSaid`, and remove it from the Microphone and Accessibility lists in Privacy & Security |
