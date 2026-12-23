# linebot-emu-personal downloads

Windows app that answers chats for you. It runs as a single `.exe` with a control panel in your browser (English / ไทย / 中文) and has two channels that share one AI brain and one Q&A knowledge base:

- **LINE Official Account** through the official Messaging API.
- **A personal LINE account** running in an Android emulator.

The brain is a local **qwen** model (Ollama) or your **ChatGPT login** through the Codex CLI. An OpenAI API key also works.

## Manual

Step by step, from what to download to every setting: [English](MANUAL.md) | [ไทย](MANUAL.th.md) | [中文](MANUAL.zh.md)

## Download

Get the latest `linebot-emu-personal-<version>.exe` from [Releases](../../releases/latest). Only the newest version is listed. Installed copies update themselves: every update is signed, checked, and rolled back automatically if it does not start.

1. Put the exe in its own folder (it keeps `data/` next to itself) and run it. Windows SmartScreen may warn because the exe is not code-signed: choose "More info", then "Run anyway".
2. A control panel opens in your browser. Pick the language at the bottom left.
3. Set up the brain (Brain tab), add your Q&A (Knowledge tab), then Start a channel.

## Read this first

- **Automating a personal LINE account is against LINE's terms of service** and can get the account restricted or banned. Use a throwaway account. The LINE Official Account channel uses the official API and does not have this problem.
- Replies are written by an AI. Keep Dry run on while testing, keep an eye on the Logs, and use the Kill switch if something looks wrong.
- Provided as is, without warranty.
