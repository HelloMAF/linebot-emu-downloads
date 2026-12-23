# 使用手册

[English](MANUAL.md) | [ไทย](MANUAL.th.md) | 中文

本手册从零开始：要下载什么、放在哪里、点哪里。

## 0. 选择路线

| 路线 | 需要 | 耗时 |
|---|---|---|
| **A. LINE 官方账号 + qwen**（本地，免费） | Windows、LINE Developers 账号、**Ollama** 及 `qwen3:8b` 模型。电脑需要够强（空闲内存 8 GB 以上，有 GPU 更好） | 约 1 小时 |
| **B. LINE 官方账号 + ChatGPT 登录**（Codex） | Windows、LINE Developers 账号、包含 Codex 的 ChatGPT 套餐、Node.js | 约 30 分钟 |
| **C. 个人 LINE 账号** | 装有 LINE 的 Android 模拟器和一个备用 LINE 账号。**违反 LINE 条款，账号可能被封。** | 半天，2.5 GB |

AI 大脑是一项设置，而不是路线。A 和 B 只是 **AI 大脑**标签页中的选择不同，你可以随时在 **qwen** 和 **ChatGPT 登录**之间切换。C 路线可与 A 或 B 同时运行，它们共用同一个 AI 大脑和同一份问答。

## 1. 可能需要下载的全部内容

Windows 10 或 11（64 位）。只下载你所选路线需要的。

| 内容 | 用途 | 用于路线 | 下载地址 |
|---|---|---|---|
| **linebot-emu-personal 的 exe** | 本程序 | 全部 | [Releases](../../releases/latest) |
| **Ollama**（运行 **qwen**） | 本地 AI，免费 | A | https://ollama.com/download |
| **Node.js LTS** + **Codex CLI** | 用你的 ChatGPT 套餐当 AI | B | https://nodejs.org ，然后 `npm install -g @openai/codex` |
| **cloudflared** | 免费的公网地址，供 LINE 调用 webhook | A、B | https://github.com/cloudflare/cloudflared/releases/latest（`cloudflared-windows-amd64.msi`） |
| OpenAI API key（可选） | 按用量付费的云端 AI，仅在你更喜欢它时使用 | 可选 | https://platform.openai.com/api-keys |
| **Android command-line tools** | 创建模拟器 | C | https://developer.android.com/studio#command-line-tools-only（Windows 的 zip） |
| **JDK 17**（Temurin，zip） | Android 工具需要 | C | https://adoptium.net/temurin/releases/?version=17（Windows、x64、JDK、.zip） |
| **ADBKeyboard.apk** | 向 LINE 输入泰文和中文 | C | https://github.com/senzhk/ADBKeyBoard/releases |

## 2. 安装并打开程序

1. 新建一个文件夹，例如 `C:\LineBot`。请用空文件夹，路径中不要有空格。
2. 从 [Releases](../../releases/latest) 把 `linebot-emu-personal-<版本>.exe` 下载到该文件夹。
3. 双击 exe。因为 exe 没有代码签名，Windows SmartScreen 可能显示“Windows 已保护你的电脑”：点击**更多信息**，再点**仍要运行**。
4. 会打开一个黑色控制台窗口（请保持打开，它就是程序本身），浏览器会打开控制面板（`http://127.0.0.1:47821/?t=...`）。该链接只在本机有效，请勿分享。
5. 在左下角选择语言（English、ไทย、中文）。日间/夜间按钮在它上方。

程序会在 exe 旁边创建：

- `data/`：设置、问答、聊天列表、日志。**里面有你的 API key，切勿分享。**
- `STOP`：开启紧急停发开关时出现。

## 3. 面板概览

| 标签页 | 用途 |
|---|---|
| **控制** | 启动/停止各渠道、试运行、紧急停发开关、模拟器、更新 |
| **AI 大脑** | 由哪个 AI 回复、其 URL 或 key、人设与规则 |
| **知识库** | 你的问答和记忆规则 |
| **个人聊天** | 个人账号的逐聊天开关 |
| **LINE OA** | 官方账号设置、联系人、对话 |
| **试问** | 以顾客身份提问，查看回复，并教机器人 |
| **日志** | 机器人做过的所有操作 |

## 4. 设置 AI 大脑（qwen 或 ChatGPT 登录）

在 **AI 大脑 > Provider** 中任选其一。之后可随时切换，不会丢失任何内容。

| | **qwen**（Ollama） | **ChatGPT 登录**（Codex） |
|---|---|---|
| 费用 | 免费 | 计入你的 ChatGPT 套餐额度 |
| 需要 | 性能较强的电脑，下载约 5 GB | Node.js、Codex CLI、包含 Codex 的套餐 |
| 速度 | 取决于你的电脑，没有 GPU 会很慢 | 取决于服务 |
| 隐私 | 消息留在本机 | 消息会发送给 OpenAI |

在 LINE OA 上，免费回复必须在约一分钟内发出。如果你的 AI 比这慢，请开启**迟到的回复改用 push 发送**（第 7 节）。

### 4a. 用 Ollama 运行 qwen（本地，免费）

1. 从 https://ollama.com/download 安装（运行 `OllamaSetup.exe`）。Ollama 会自动在系统托盘启动。
2. 打开 **Windows PowerShell**，下载模型（约 5 GB）：
   ```
   ollama pull qwen3:8b
   ```
3. 试一下是否可用：`ollama run qwen3:8b "你好"`，然后输入 `/bye` 退出。
4. 在面板中：**AI 大脑**，Provider 选 **Local - Ollama (Qwen)**。Ollama 通常监听 `http://127.0.0.1:11434`，请把它填到 **Ollama URL** 栏，因为输入框可能显示的是别的默认值。模型：`qwen3:8b`，点**保存**。

配置较低的电脑可以用更小的 qwen（例如 `qwen3:4b`）。下载方式相同，然后在模型栏填入它的名称。

### 4b. 通过 Codex CLI 使用 ChatGPT 登录（使用你的 ChatGPT 套餐，无需 API key）

1. 从 https://nodejs.org 安装 Node.js LTS（一路默认即可）。
2. 打开 **Windows PowerShell**，运行：
   ```
   npm install -g @openai/codex
   codex login
   ```
   选择 **Sign in with ChatGPT**，在浏览器中完成。你的套餐必须包含 Codex。
3. 在面板中：**AI 大脑**，Provider 选 **ChatGPT 登录 (Codex CLI)**。它会显示是否找到 `codex` 以及是否已登录。如果提示找不到，请关闭并重新打开本程序，或在 **Codex CLI 路径**中填写完整路径。
4. 点**保存**，然后到“试问”页面测试。

本应用不会读取你的 token。Codex 是编程 agent，所以每次运行都受限制：空文件夹、只读、关闭工具，看起来像路径或密钥的回复会被拦截。顾客的消息不可信，请定期查看日志。在 LINE OA 上，只有开启 **对所有人使用 ChatGPT 登录**后，陌生人才能用到这个大脑，否则只有你允许的联系人可以。

### 4c. 其他：OpenAI API key（可选，按用量付费）

仅在你更喜欢它时使用。ChatGPT 订阅不含 API 额度。

1. 登录 https://platform.openai.com ，打开 **Billing**，充值几美元。
2. 打开 https://platform.openai.com/api-keys ，点击 **Create new secret key**，立刻复制。它只显示一次。
3. 在面板中：**AI 大脑**，Provider 选 **OpenAI - GPT (API key)**，粘贴 key，使用模型 `gpt-4.1-mini`，点**保存**。

### 4d. 人设与规则（所有 AI 都要设置）

在 **AI 大脑 > 人设与规则** 中写明机器人是谁：店名、语气、营业时间、配送政策。默认内容是中性的，并不了解你的店铺。请保留“不要猜测价格或库存”这条规则。

key 只保存在本机的 `data/settings.json` 中。

## 5. 教它了解你的店铺（知识库与试问）

- **问答**：写下顾客会怎么问，以及确切的答案。问题高度匹配时，会**逐字照答且不调用 AI**（即时、准确）。否则，把最接近的条目交给 AI，作为它唯一可用的事实依据。
- **记忆规则**：通用规则，例如“不要承诺送达日期”。
- **试问**：以顾客身份输入，会显示回复及所用的问答。如果答错了，点击**教学**：把正确答案保存为问答或规则。

先从这里入手。有 20 条优质问答的机器人，胜过人设写得很长的机器人。

## 6. 安全测试

- **试运行**（控制 > 安全）：回复只写入日志，**不会实际发送**。在“试问”和日志都正常之前请保持开启。
- **紧急停发开关**：立即拦截所有发送，并创建 `STOP` 文件。
- 每个聊天每小时上限、发送间隔、**每天最多发送**（0 = 不限）和**工作时段**都在**个人聊天**标签页。
- **拟人节奏**默认开启：先随机延迟才“注意到”消息，阅读和输入时间随回复长度变化，发送前随机停顿。

## 7. LINE 官方账号（路线 A 和 B）

### 7a. 创建渠道（只需一次）

1. 打开 https://developers.line.biz/console/ ，用你的 LINE 账号登录。
2. 创建一个 **Provider**（名称随意），然后 **Create a Messaging API channel**，填写名称、类别等。这一步同时会创建官方账号。
3. 打开该渠道，在 **Basic settings** 复制 **Channel secret**。
4. 在 **Messaging API** 页面，点击 **Channel access token (long-lived)** 旁的 **Issue**，并复制。
5. 仍在 **Messaging API** 页面，点击 **Auto-reply messages** 旁的 **Edit**，会打开 LINE Official Account Manager（https://manager.line.biz）。把 **Auto-reply messages** 和 **Greeting message** **关闭**，**Webhooks** 保持开启。
6. 在 **Messaging API** 页面用手机扫描 **QR code**，把该账号加为好友。

### 7b. 连接到本程序

1. 面板 > **LINE OA**。粘贴 **channel secret** 和 **channel access token**，点**保存**，再点**检查连接**。应显示已连接。
2. 点击**启动渠道**。它监听端口 47830。
3. 为 LINE 准备一个公网 https 地址：
   - 安装 **cloudflared**：从 https://github.com/cloudflare/cloudflared/releases/latest 下载 `cloudflared-windows-amd64.msi` 并运行（或 `winget install Cloudflare.cloudflared`），然后重新打开本程序。
   - 点击**开启 Cloudflare 隧道**，会出现 `https://....trycloudflare.com` 地址。
   - 或填写你自己的 https URL，要求它转发到本机的 47830 端口。
   只会暴露 webhook 端口，控制面板绝不会暴露。
4. 点击**设为 LINE 的 Webhook**。一个渠道只有一个 webhook，此操作会替换原有设置。并确认 LINE console 的 **Messaging API** 页面中 **Use webhook** 已开启。
5. 用手机给该账号发消息，对方会出现在**联系人**中。为其打开**回复**开关，或把**回复对象**设为所有人。

注意：
- 回复使用 LINE 免费的 reply token，有效期约**一分钟**。AI 太慢可能来不及，回复会被丢弃，除非开启**迟到的回复改用 push 发送**（push 会占用每月消息额度）。
- 免费隧道地址每次重启都会变化，重启后需要重新点击**设为 LINE 的 Webhook**。

## 8. 真人与机器人共处一个聊天（接管）

同一时间，每个聊天只有一方回复。真人介入后，机器人会退让。

**LINE 官方账号**
- 在面板中回复（联系人 > **打开对话**）。在那里输入会自动接管该聊天。也可以点击**接管**。
- 机器人会在真人最后一次回复之后，等待**回复规则 > 真人回复后的等待时间（分钟）**（默认 10，0 表示不等待）。
- 时间到时仍无人回复的顾客消息，只有在开启**迟到的回复改用 push 发送**时才会由机器人回复，否则会一直标记为**需要真人**。
- **暂停**会让机器人一直退出，直到你点击**让机器人恢复**。
- 限制：在 LINE Official Account Manager 中输入的回复，本应用看不到。请在面板中回复，或先点击接管。

**个人账号**
- 机器人能发现：从其他设备发出的回复、在别处已读的消息、输入框中未发送的文字。之后会退出该聊天，直到安静时间结束（控制 > 安全，默认 30 分钟）。
- 发送前会重新读取屏幕。如果顾客又发了消息，会重新起草回复。
- 限制：看不到有人在其他设备上正在输入。请加长“回复前延迟”，或暂停该聊天。

## 9. 在模拟器中使用个人 LINE 账号（路线 C）

再次提醒：让个人账号自动回复违反 LINE 条款。请使用有独立手机号的备用账号，切勿使用主账号。

### 9a. 检查电脑

- 必须在 BIOS/UEFI 中开启虚拟化（Intel VT-x 或 AMD-V）。在任务管理器 > 性能 > CPU 中应显示“虚拟化：已启用”。
- 在 Windows 中：开始菜单搜索“启用或关闭 Windows 功能”，勾选 **Windows 虚拟机监控程序平台**（Windows Hypervisor Platform），重启。
- 约 2.5 GB 可用磁盘空间，8 GB 以上内存。

### 9b. 下载

下载到 `C:\Users\<你的用户名>\Downloads`：Android **command-line tools** 的 zip、**JDK 17** 的 zip 和 **ADBKeyboard.apk**（链接见第 1 节）。

### 9c. 构建 tools 文件夹

打开 **Windows PowerShell**，按顺序运行。请把文件名改成你实际下载的文件名。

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

# 3. 接受许可（提示时输入 y），然后下载模拟器和系统镜像（约 1.5 GB）
& "$sdk\cmdline-tools\latest\bin\sdkmanager.bat" --sdk_root=$sdk --licenses
& "$sdk\cmdline-tools\latest\bin\sdkmanager.bat" --sdk_root=$sdk "platform-tools" "emulator" "system-images;android-34;google_apis_playstore;x86_64"

# 4. 程序在 tools\platform-tools 中查找 adb
Copy-Item "$sdk\platform-tools" "$app\tools\platform-tools" -Recurse

# 5. 创建虚拟手机，名称必须是 line2
& "$sdk\cmdline-tools\latest\bin\avdmanager.bat" create avd -n line2 -k "system-images;android-34;google_apis_playstore;x86_64" -d pixel_6
```

然后用记事本打开 `C:\LineBot\tools\avd\line2.avd\config.ini`，确保其中有 `hw.keyboard = yes` 这一行（若是 `no` 就改成 `yes`，没有就添加）。

最终结构应如下：

```
C:\LineBot\
  linebot-emu-personal.exe
  tools\
    platform-tools\adb.exe
    sdk\emulator\emulator.exe
    avd\line2.avd\
    jdk\...
```

### 9d. 首次启动手机

1. 面板 > 控制 > **启动模拟器**。首次启动需要几分钟，等到出现 Android 主屏幕。控制页应显示**在线**。
2. 在模拟器中打开 **Play Store**，用备用 Google 账号登录，安装 **LINE**，并用备用 LINE 账号登录（需要用它自己的手机号接收短信验证码）。
3. 安装让机器人能输入泰文和中文的键盘。在 PowerShell 中：
   ```
   & "C:\LineBot\tools\platform-tools\adb.exe" install "$HOME\Downloads\ADBKeyboard.apk"
   & "C:\LineBot\tools\platform-tools\adb.exe" shell ime enable com.android.adbkeyboard/.AdbIME
   ```
   机器人只在发送时切换到这个键盘，之后会切换回来。
4. 打开 LINE 并停留在聊天列表，如果询问通知权限，请允许。
5. 面板 > **个人聊天**：逐个聊天打开**回复**开关（需要的话再打开**先联系**）。群组绝不会被主动联系。
6. 控制 > 点击个人渠道的**启动**。首轮测试请保持**试运行**开启。

运行时的规则：
- 不要在模拟器里操作 LINE，除非是亲自输入回复（机器人会等待）。
- 只处理文字。贴图和图片会被跳过。
- 通过聊天列表中显示的完整名称来匹配聊天。
- 如果 LINE 改版，机器人可能找不到界面元素，直到应用更新。

## 10. 更新

- 已安装的副本每隔几小时检查一次新版本（控制 > **更新**）。也可手动点击**立即检查**和**立即安装**。
- 只有在没有进行中的任务时才会安装。随后应用重启，并自动恢复之前运行的渠道。
- 每个版本都有签名。exe 必须与签名的校验值一致，并且能够启动，才会替换旧版本。如果新版本无法启动，会自动还原旧版本并跳过该版本。
- 每次更新前，设置、问答和聊天会备份到 `data/backup/`。
- 可通过**自动更新**关闭。
- 0.2.0 之前的版本无法自行更新，请手动下载一次最新版。

## 11. 故障排除

| 问题 | 处理方法 |
|---|---|
| 页面显示“正在重新连接...” | 应用已关闭或正在重启。重新运行 exe，页面会自动刷新。 |
| SmartScreen 拦截 exe | 点击更多信息，再点仍要运行。 |
| AI 大脑：Ollama 不回答 | URL 不对。使用 `http://127.0.0.1:11434`，并在 PowerShell 中运行 `ollama list` 检查。 |
| AI 大脑：找不到 Codex 或未登录 | 在 PowerShell 中运行 `codex login`，然后重新打开本程序。 |
| OA：检查连接失败 | secret 或 token 有误、复制时带了空格，或 token 已被重新签发。请重新粘贴。 |
| OA：cloudflared is not installed | 安装 msi，然后关闭并重新打开本程序。 |
| OA：收不到事件 | 未设置 webhook、“Use webhook”已关闭，或隧道地址已变化。重新点击设为 LINE 的 Webhook。 |
| OA：机器人完全不回复 | 该联系人的**回复**开关是关的，或开启了试运行/紧急停发开关。 |
| OA：回复没有出现 | AI 花了超过约一分钟。换更快的模型，或开启延迟 push。 |
| OA：你在 OA Manager 中输入时机器人抢答 | 它看不到 OA Manager。请在面板中回复，或先接管。 |
| 模拟器无法启动 | 虚拟化或 Windows 虚拟机监控程序平台未开启（第 9a 节）。 |
| 控制页提示缺少 adb | `tools\platform-tools\adb.exe` 位置不对（第 9c 节第 4 步）。 |
| 无法输入泰文/中文（个人账号） | 缺少或未启用 ADBKeyboard（第 9d 节第 3 步）。 |
| 什么都没发出 | 检查控制页的试运行和紧急停发开关，以及各聊天的回复开关，并查看日志。 |
| 更新显示错误 | 信息在控制 > 更新中。旧版本继续运行。 |

## 12. 数据与隐私

- 所有数据都保存在本机的 `data/` 中。只会联网访问你所选的 AI、LINE 和更新检查。
- 切勿分享 `data/`，里面有 API key 和客户名称。
- 本程序按现状提供，不作任何保证。你需对机器人发出的回复负责。
