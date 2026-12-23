# User manual

English | [ไทย](MANUAL.th.md) | [中文](MANUAL.zh.md)

This manual starts from zero: what to download, where to put it, and what to click.

## 0. Pick your route

| Route | You need | Effort |
|---|---|---|
| **A. LINE Official Account + qwen** (local, free) | Windows, a LINE Developers account, **Ollama** with the `qwen3:8b` model. Needs a decent PC (8 GB+ free RAM, a GPU helps) | About 1 hour |
| **B. LINE Official Account + ChatGPT login** (Codex) | Windows, a LINE Developers account, a ChatGPT plan that includes Codex, Node.js | About 30 minutes |
| **C. Personal LINE account** | An Android emulator with LINE and a spare LINE account. **Against LINE's terms, your account can be banned.** | Half a day, 2.5 GB |

The brain is a setting, not a route. A and B differ only in the **Brain** tab, and you can switch between **qwen** and **ChatGPT login** at any time. Route C can run at the same time as A or B. They share one brain and one Q&A.

## 1. Everything you may need to download

Windows 10 or 11, 64-bit. Download only what your route needs.

| What | Why | Needed for | Where |
|---|---|---|---|
| **linebot-emu-personal exe** | The app | All | [Releases](../../releases/latest) |
| **Ollama** (runs **qwen**) | Local AI, free | A | https://ollama.com/download |
| **Node.js LTS** + **Codex CLI** | Use your ChatGPT plan as the AI | B | https://nodejs.org , then `npm install -g @openai/codex` |
| **cloudflared** | Free public address for the LINE webhook | A, B | https://github.com/cloudflare/cloudflared/releases/latest (`cloudflared-windows-amd64.msi`) |
| OpenAI API key (optional) | Pay-per-use cloud AI, only if you prefer it to A and B | optional | https://platform.openai.com/api-keys |
| **Android command-line tools** | Build the emulator | C | https://developer.android.com/studio#command-line-tools-only (Windows zip) |
| **JDK 17** (Temurin, zip) | Needed by the Android tools | C | https://adoptium.net/temurin/releases/?version=17 (Windows, x64, JDK, .zip) |
| **ADBKeyboard.apk** | Types Thai and Chinese into LINE | C | https://github.com/senzhk/ADBKeyBoard/releases |

## 2. Install the app and open it

1. Make a folder, for example `C:\LineBot`. Use an empty folder with no spaces in the path.
2. Download `linebot-emu-personal-<version>.exe` from [Releases](../../releases/latest) into it.
3. Double-click the exe. Windows SmartScreen may say "Windows protected your PC" because the exe is not code-signed: click **More info**, then **Run anyway**.
4. A black console window opens (keep it open: it is the app) and your browser opens the control panel (`http://127.0.0.1:47821/?t=...`). The link works only on this PC. Do not share it.
5. Pick the language at the bottom left (English, ไทย, 中文). The Day/Night button is above it.

The app creates, next to the exe:

- `data/` settings, Q&A, chat list, logs. **It holds your API keys. Never share it.**
- `STOP` appears when the Kill switch is on.

## 3. The panel at a glance

| Tab | What it is for |
|---|---|
| **Control** | Start/stop each channel, Dry run, Kill switch, emulator, Updates |
| **Brain** | Which AI answers, its URL or key, and Persona and rules |
| **Knowledge** | Your Q&A and memory rules |
| **Personal chats** | Per-chat switches for the personal account |
| **LINE OA** | Official Account setup, contacts, conversations |
| **Playground** | Ask as a customer, see the answer, teach the bot |
| **Logs** | Everything the bot did |

## 4. Set up the brain (qwen or ChatGPT login)

Pick one in **Brain > Provider**. You can switch later without losing anything.

| | **qwen** (Ollama) | **ChatGPT login** (Codex) |
|---|---|---|
| Cost | Free | Counts against your ChatGPT plan limits |
| Needs | A strong PC, about 5 GB download | Node.js, Codex CLI, a plan that includes Codex |
| Speed | Depends on your PC, slow without a GPU | Depends on the service |
| Privacy | Messages stay on this PC | Messages go to OpenAI |

On LINE OA the free reply must go out within about one minute. If your brain is slower than that, turn on **Send late replies as push** (section 7).

### 4a. qwen with Ollama (local, free)

1. Install from https://ollama.com/download (run `OllamaSetup.exe`). Ollama starts by itself in the tray.
2. Open **Windows PowerShell** and download the model (about 5 GB):
   ```
   ollama pull qwen3:8b
   ```
3. Check it works: `ollama run qwen3:8b "hello"`, then type `/bye` to leave.
4. In the panel: **Brain**, Provider **Local - Ollama (Qwen)**. Ollama normally listens on `http://127.0.0.1:11434`. Put that in the **Ollama URL** field, because the field may show a different default. Model: `qwen3:8b`. **Save**.

A smaller PC can use a smaller qwen (for example `qwen3:4b`). Pull it the same way and type its name in the Model field.

### 4b. ChatGPT login through Codex CLI (uses your ChatGPT plan, no API key)

1. Install Node.js LTS from https://nodejs.org (accept the defaults).
2. Open **Windows PowerShell** and run:
   ```
   npm install -g @openai/codex
   codex login
   ```
   Choose **Sign in with ChatGPT** and finish in the browser. Your plan must include Codex.
3. In the panel: **Brain**, Provider **ChatGPT login (Codex CLI)**. It shows whether `codex` was found and whether you are logged in. If it says not found, close and reopen the app, or type the full path in **Codex CLI path**.
4. **Save**, then test in Playground.

The app never reads your token. Codex is a coding agent, so every run is locked down: empty folder, read-only, tools off, and replies that look like paths or secrets are blocked. Customer messages are untrusted, so keep an eye on Logs. On LINE OA, unknown people reach this brain only if you switch on **ChatGPT login for everyone**; otherwise only contacts you allow do.

### 4c. Other: OpenAI API key (optional, pay per use)

Only if you prefer it to the two above. A ChatGPT subscription does not include API credit.

1. Sign in at https://platform.openai.com , open **Billing** and add a few dollars of credit.
2. Open https://platform.openai.com/api-keys , **Create new secret key**, copy it now. It is shown only once.
3. In the panel: **Brain**, Provider **OpenAI - GPT (API key)**, paste the key, keep the model `gpt-4.1-mini`, **Save**.

### 4d. Persona and rules (do this for every brain)

In **Brain > Persona and rules**, write who the bot is: shop name, tone, opening hours, delivery policy. The default is neutral and does not know your shop. Keep the rule "do not guess price or stock".

Keys are stored only on this PC, in `data/settings.json`.

## 5. Teach it your shop (Knowledge and Playground)

- **Q&A**: a question as a customer would ask it, and the exact answer. A close match is sent **word for word with no AI call** (instant, exact). Otherwise the closest entries go to the AI as the only facts it may use.
- **Memory rules**: general rules, for example "never promise delivery dates".
- **Playground**: type as a customer. It shows the answer and which Q&A it used. If it is wrong, press **Teach**: save the right answer as a Q&A or a rule.

Start here. A bot with 20 good Q&A beats a bot with a long persona.

## 6. Test safely

- **Dry run** (Control > Safety): replies go to Logs and **nothing is sent**. Keep it on until Playground and Logs look right.
- **Kill switch**: blocks every send at once and creates a `STOP` file.
- Per-chat hourly cap, a cooldown between sends, **Max sends per day** (0 = no cap) and **Active hours** are in **Personal chats**.
- **Human-like timing** is on by default: a random delay before a message is noticed, reading and typing time based on reply length, and a random pause before sending.

## 7. LINE Official Account (routes A and B)

### 7a. Create the channel (once)

1. Go to https://developers.line.biz/console/ and log in with your LINE account.
2. Create a **Provider** (any name), then **Create a Messaging API channel**. Fill in the name, category and so on. This also creates the Official Account.
3. Open the channel. On **Basic settings** copy the **Channel secret**.
4. On **Messaging API** press **Issue** under **Channel access token (long-lived)** and copy it.
5. Still on **Messaging API**, next to **Auto-reply messages** press **Edit**. It opens LINE Official Account Manager (https://manager.line.biz). Turn **Auto-reply messages** and **Greeting message** **off**, and keep **Webhooks** on.
6. On **Messaging API** scan the **QR code** with your phone to add the account as a friend.

### 7b. Connect it to the app

1. Panel > **LINE OA**. Paste the **channel secret** and **channel access token**, **Save**, then **Check connection**. It should say Connected.
2. Press **Start channel**. It listens on port 47830.
3. Get a public https address for LINE to call:
   - Install **cloudflared**: download `cloudflared-windows-amd64.msi` from https://github.com/cloudflare/cloudflared/releases/latest and run it (or `winget install Cloudflare.cloudflared`). Reopen the app afterwards.
   - Press **Open Cloudflare tunnel**. A `https://....trycloudflare.com` address appears.
   - Or type your own https URL that forwards to port 47830 on this PC.
   Only the webhook port is exposed. The control panel never is.
4. Press **Set as webhook on LINE**. A channel has only one webhook, so this replaces any existing one. In the LINE console, **Messaging API**, make sure **Use webhook** is on.
5. Send a message to the account from your phone. The person appears in **Contacts**. Switch **Answer** on for them, or set **Who gets answers** to everyone.

Good to know:
- Replies use LINE's free reply token, which lasts about **one minute**. A slow AI can miss it. The reply is then dropped unless **Send late replies as push** is on. Push counts against your monthly message quota.
- The free tunnel address changes every restart, so press **Set as webhook on LINE** again after a restart.

## 8. Person and bot in the same chat (handoff)

Only one side answers a chat at a time. When a person steps in, the bot backs off.

**LINE Official Account**
- Answer from the panel (Contacts > **Open conversation**). Typing there takes the chat over. Or press **Take over**.
- The bot waits **Reply rules > Wait after a person replies (minutes)** after the person's last reply (default 10, 0 means no wait).
- A customer message still unanswered when the time is up is answered by the bot only if **Send late replies as push** is on. Otherwise it stays marked **Needs a human**.
- **Pause** keeps the bot out until you press **Resume bot**.
- Limit: replies typed in LINE Official Account Manager are invisible to this app. Use the panel, or press Take over first.

**Personal account**
- The bot sees a reply sent from another device, a message read elsewhere, or unsent text in the input box, and stays out until the chat has been quiet for the quiet time (Control > Safety, default 30 minutes).
- Before sending it re-reads the screen. If the customer wrote more, it redrafts.
- Limit: it cannot see someone typing on another device. Use a longer notice delay or Pause the chat.

## 9. Personal LINE account in an emulator (route C)

Warning again: automating a personal account is against LINE's terms. Use a spare account with its own phone number, never your main one.

### 9a. Check your PC

- Virtualization must be on in the BIOS/UEFI (Intel VT-x or AMD-V). Task Manager > Performance > CPU shows "Virtualization: Enabled".
- In Windows: Start > "Turn Windows features on or off" > tick **Windows Hypervisor Platform**, restart.
- About 2.5 GB free disk and 8 GB RAM or more.

### 9b. Download

Into `C:\Users\<you>\Downloads` download: the Android **command-line tools** zip, the **JDK 17** zip and **ADBKeyboard.apk** (links in section 1).

### 9c. Build the tools folder

Open **Windows PowerShell** and run these in order. Change the file names to match what you downloaded.

```
$app = "C:\LineBot"
$sdk = "$app\tools\sdk"
New-Item -ItemType Directory -Force "$sdk\cmdline-tools", "$app\tools\jdk", "$app\tools\avd" | Out-Null

# 1. Android command-line tools -> tools\sdk\cmdline-tools\latest
Expand-Archive "$HOME\Downloads\commandlinetools-win-*_latest.zip" -DestinationPath "$sdk\cmdline-tools"
Rename-Item "$sdk\cmdline-tools\cmdline-tools" latest

# 2. JDK 17 -> tools\jdk
Expand-Archive "$HOME\Downloads\OpenJDK17*.zip" -DestinationPath "$app\tools\jdk"
$env:JAVA_HOME = (Get-ChildItem "$app\tools\jdk" -Directory | Select-Object -First 1).FullName
$env:ANDROID_SDK_ROOT = $sdk
$env:ANDROID_AVD_HOME = "$app\tools\avd"

# 3. Accept licences (type y when asked), then download the emulator and system image (~1.5 GB)
& "$sdk\cmdline-tools\latest\bin\sdkmanager.bat" --sdk_root=$sdk --licenses
& "$sdk\cmdline-tools\latest\bin\sdkmanager.bat" --sdk_root=$sdk "platform-tools" "emulator" "system-images;android-34;google_apis_playstore;x86_64"

# 4. The app looks for adb in tools\platform-tools
Copy-Item "$sdk\platform-tools" "$app\tools\platform-tools" -Recurse

# 5. Create the virtual phone. The name must be line2
& "$sdk\cmdline-tools\latest\bin\avdmanager.bat" create avd -n line2 -k "system-images;android-34;google_apis_playstore;x86_64" -d pixel_6
```

Then open `C:\LineBot\tools\avd\line2.avd\config.ini` in Notepad. Make sure it contains the line `hw.keyboard = yes` (change `no` to `yes`, or add the line).

The result must look like this:

```
C:\LineBot\
  linebot-emu-personal.exe
  tools\
    platform-tools\adb.exe
    sdk\emulator\emulator.exe
    avd\line2.avd\
    jdk\...
```

### 9d. First start of the phone

1. Panel > Control > **Start emulator**. The first boot takes a few minutes. Wait for the Android home screen. Control should show **Online**.
2. In the emulator open **Play Store**, sign in with a spare Google account, install **LINE**, and log in with the spare LINE account (it needs its own phone number for the SMS code).
3. Install the keyboard that lets the bot type Thai and Chinese. In PowerShell:
   ```
   & "C:\LineBot\tools\platform-tools\adb.exe" install "$HOME\Downloads\ADBKeyboard.apk"
   & "C:\LineBot\tools\platform-tools\adb.exe" shell ime enable com.android.adbkeyboard/.AdbIME
   ```
   The bot switches to this keyboard only while sending, then back.
4. Open LINE once, so it sits on the chat list, and allow its notifications if asked.
5. Panel > **Personal chats**: switch **Answers** on (and **Messages first** if you want it) per chat. Groups are never messaged first.
6. Control > press **Start** on the personal channel. Keep **Dry run** on for the first tests.

Rules while it runs:
- Do not use LINE inside the emulator, except to type a reply (the bot waits).
- Only text is handled. Stickers and images are skipped.
- Chats are matched by the exact display name in the chat list.
- If LINE changes its layout, the bot may stop finding things until the app is updated.

## 10. Updates

- Installed copies check for a newer version every few hours (Control > **Updates**). **Check now** and **Install now** work manually.
- A new version is installed only when nothing is in progress. The app then restarts and starts the channels that were running.
- Every release is signed. The exe must match the signed checksum and must start before it replaces anything. If the new version does not start, the old one is put back automatically and that version is skipped.
- Your settings, Q&A and chats are copied to `data/backup/` before each update.
- Switch it off with **Update automatically**.
- Copies older than 0.2.0 cannot update themselves. Download the latest once.

## 11. Troubleshooting

| Problem | What to do |
|---|---|
| The page says "Reconnecting..." | The app was closed or is restarting. Start the exe again. It reloads by itself. |
| SmartScreen blocks the exe | More info, then Run anyway. |
| Brain: Ollama does not answer | Wrong URL. Use `http://127.0.0.1:11434`. Check `ollama list` in PowerShell. |
| Brain: Codex not found or not logged in | Run `codex login` in PowerShell, then reopen the app. |
| OA: Check connection fails | Wrong secret or token, copied with a space, or the token was reissued. Paste again. |
| OA: cloudflared is not installed | Install the msi, close and reopen the app. |
| OA: no events arrive | Webhook not set, "Use webhook" off, or the tunnel address changed. Press Set as webhook on LINE again. |
| OA: the bot never answers | The contact's **Answer** switch is off, or Dry run or the Kill switch is on. |
| OA: reply never appears | The AI took more than about one minute. Use a faster model, or turn on late push. |
| OA: bot answers while you type in OA Manager | It cannot see OA Manager. Answer from the panel, or Take over first. |
| Emulator will not start | Virtualization or Windows Hypervisor Platform is off (section 9a). |
| Control says "adb" missing | `tools\platform-tools\adb.exe` is not in the right place (section 9c, step 4). |
| Thai or Chinese does not type (personal) | ADBKeyboard missing or not enabled (section 9d, step 3). |
| Nothing is sent | Check Dry run and the Kill switch in Control, the per-chat Answers switch, and read Logs. |
| Updates show an error | The message is in Control > Updates. The old version keeps running. |

## 12. Data and privacy

- Everything stays on this PC in `data/`. The only network use is your chosen AI, LINE, and the update check.
- Never share `data/`. It holds API keys and customer names.
- The app is provided as is, without warranty. You are responsible for the replies it sends.
