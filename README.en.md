<p align="center">
  <img src="assets/runplume.png" width="92" height="92" alt="Runplume">
</p>

<h1 align="center">Runplume</h1>
<p align="center"><strong>Continue your Codex and Antigravity sessions from your iPhone.</strong></p>
<p align="center">
  English · <a href="README.zh-CN.md">简体中文</a> · <a href="https://hhhzt.github.io/runplume-releases/index.en.html">Help &amp; support</a>
</p>

Runplume connects your iPhone to your own Windows PC. Start a task before you leave, check progress on the go, answer a question, or review a diff line by line. When you return, pick up the same session on your computer.

![Runplume app preview showing Codex and Antigravity sessions across two PCs, a conversation on iPhone, and a line-by-line code review.](assets/preview-en.png)

## Get the desktop app

**[Get the latest Windows x64 release](https://github.com/hhhzt/runplume-releases/releases/latest)** · Select **Download for Windows x64** at the top of the release page.

Pairing requires Runplume on your iPhone. The iPhone app is not yet available for public download.

The first release has no Windows publisher signature. You may see an “Unknown publisher” or SmartScreen warning. Follow the release notes to check the installer’s SHA-256. Do not run it if the values differ or you’re unsure of the source.

| Device | What you need |
| --- | --- |
| Windows x64 PC | Runplume Desktop and a signed-in installation of Codex CLI or Antigravity CLI |
| iPhone | The Runplume app. Allow camera and local network access when pairing. |

## From your iPhone

- **Continue a conversation.** Open an existing session, add instructions, answer questions, and review approval requests.
- **Review changes.** Inspect changed files and line-by-line diffs before deciding what to do next.
- **Get notified.** Return to the right session from a notification when a task finishes or needs your attention.

## Planned for the next release

We plan to add **Claude Code** support and **Runplume for Mac** in the first update after launch. You'll be able to view sessions from Windows PCs and Macs side by side on your iPhone.

<details>
<summary>View the concept preview (features not yet available)</summary>

![Concept preview showing Mac and Windows sessions in one list and a Claude Code conversation from a Mac on iPhone.](assets/concept-en.png)

</details>

## Security and privacy

- **You approve access.** Each new phone needs your approval on the PC. If you lose or replace a phone, revoke its access on your computer.
- **End-to-end encryption.** Your phone and PC encrypt messages, commands and files end to end. Runplume servers cannot decrypt your session content and do not store chat history, commands or copies of your files.
- **Control lock screen details.** Offline push notifications omit chat text. Hide computer and session names in notification settings to show only task status.

Runplume processes network addresses, device identifiers, time used and data usage to connect devices and track usage. AI tools on your PC may send content to their providers according to your settings.

## Pair for the first time

1. **On your PC**, open Runplume Desktop and check that it detects your CLI. Enable remote access and display the pairing QR code.
2. **On your iPhone**, open Runplume and scan the QR code over Wi-Fi. If your PC also shows a remote pairing code, you can use cellular data to scan the QR code or enter the pairing code manually.
3. **Check the phone name and all six digits.** Approve access on your PC only if you recognize the phone and the numbers match. Select your PC on your iPhone and open a session.

Keep your PC awake and online. Runplume Desktop can run in the system tray. An authorized phone can view sessions and issue instructions that may change files. Keep pairing codes and QR codes private.

## Updates and feedback

- Choose an empty folder for a new installation. For updates, open the desktop settings. The built-in updater verifies the update signature and file integrity before installing.
- Sign in to Runplume on iPhone and open feedback in Settings to send a question or read a reply. Leave out passwords, pairing codes, and private project details.
