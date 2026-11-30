# 在 VPS 上用 Linux 微信收信、发原生语音

一部安卓手机、两个微信账号、一台 Linux 桌面。这份记录从小号登录写到第一条带秒数的绿色语音气泡。实测环境是荣耀手机、官方 Linux 微信 4.1.13 和一台无物理声卡的 VPS。不同手机和微信版本的表现可能不同。

## 1　先让两个账号都留在线上

**先决定哪一个账号留在原微信。** 我们最初在手机上登录小号，为 Linux 微信扫码，再从同一个手机微信切回大号。服务器随即显示已退出。Linux 上虽然保存了账号头像和数据目录，重新启动后仍可能要求手机确认。

**这台手机最后怎么放账号？** 实测时，原微信访问同一个检测页能走配置的美国 ISP，分身访问时仍显示国内直连的 IPv6。于是我们把给服务器扫码的小号放在原微信，把日常大号放在分身，让两个号各自保持登录。换位前先备份要保留的聊天记录；我们换位后又给大号补导入了记录。确认常用对话和附件都能打开，再考虑清理旧数据。其他机型先做第 2 节的对照测试，再决定是否需要换位。

1. 在荣耀手机「设置 → 应用 → 应用分身」打开微信。桌面会多一个微信图标。若某个账号需要沿用已有网络配置，先在两个实例里分别测试，再决定大小号放哪边。换到分身前，先处理需要保留的聊天记录。
2. 在可信的 VPS 上使用受保护的 Linux 桌面。普通图形桌面最容易起步；无显示器可用 Xvfb，关闭 X11 TCP 监听，通过已有的受保护管理通道查看窗口。先准备好手机再显示登录码，二维码刷新后应使用当前那张。
3. 从[微信 Linux 官网](https://linux.weixin.qq.com/)下载与系统架构对应的软件包。登录小号的手机微信扫码，在手机确认页核对头像和电脑登录请求。服务器进入聊天列表后，再做收信测试。
4. 从大号给小号发一个此前没发过的短句。核对服务器会话列表里的文字，再从小号回一句，请大号确认。之后用不同桌面图标打开两个账号，重复一次。我们在这一步才证实双开后可以互发。

**容易混淆的选项：** 荣耀的「每次询问／打开主应用／打开分身应用」决定其他应用发起分享、支付或登录时唤起哪个微信。日常用哪个号，就按自己的习惯选择。[荣耀应用分身说明](https://www.honor.com/cn/support/content/zh-cn15886366/)

## 2　查清一次连接用了哪个出口

手机、服务器微信和远程服务各自建立连接。先说清要测哪一端，再选工具。IP 页面能验证访问它的那条网页连接；它无法告诉你微信服务端给某次登录记录了什么地址。

**手机对照实验：** 保持同一 Wi-Fi 或移动网络和同一网络配置，在原微信与分身的内置浏览器各打开一次网络诊断页，例如 [Cloudflare trace](https://www.cloudflare.com/cdn-cgi/trace)。只在自己手机上比较两次的 `ip=`。同时记录 IPv4 或 IPv6；`loc=` 相同也可能是不同地址。网页被微信拦截时，那次测量没有结果。

**我们踩的坑：** 手机上虽显示 VPN 图标，分身访问网页时仍得到和手机直连一致的 IPv6；原微信在启用配置时得到预期出口。应用选择列表只显示一个微信。一条按微信包名匹配的规则，不能据此断言两个账号一定走相同或不同出口。另一次日志中，输入法、厂商服务和微信同时联网。发消息那一秒出现的陌生 IP，即使属于腾讯，也不足以认定它承载了消息。

**服务器侧：** 可以用 `ss -tnp` 在本机核对微信进程实际连向谁。若使用自己管理的出口，同时核对该进程的网络限制；终端里一次成功的 curl 测试只验证 curl 的路径。我们实测过，原生客户端并未按预想采用普通 HTTP 代理环境变量。公开求助时请遮掉完整公网 IP、订阅链接、二维码和联系人。

## 3　让微信自己录出绿色语音条

准备好一段自己有权使用的短音频。我们用已授权音色做语音合成，也可以先用自己录的三秒问候。实现的关键是把播放声音接到微信选用的麦克风，再由官方客户端完成录制和发送。

下面是**独立测试桌面**的 PulseAudio 示例。需要 `pulseaudio-utils`、可用的 PulseAudio 服务和 `ffmpeg`。用运行微信的同一桌面用户执行；`pactl info` 应成功。若桌面使用私有运行目录，各命令须连同一个本地 PulseAudio socket。示例设备名自定，每次启动音频服务后按需创建一次。

```bash
pactl load-module module-null-sink sink_name=wx_voice rate=48000 channels=1
pactl load-module module-remap-source master=wx_voice.monitor source_name=wx_mic
pactl list short sources
ffmpeg -i greeting.mp3 -ar 48000 -ac 1 greeting.wav
PULSE_SOURCE=wx_mic wechat
```

最后一行请替换成你安装的微信启动命令。若微信已开着，先确认手机能完成重新登录，然后正常关闭客户端，带着新的音频设置启动。我们的客户端在运行中新增设备后仍提示 **No mic detected**；先准备麦克风、再启动客户端才成功。

1. 先做本地回录：一个终端运行 `parec --device=wx_mic --file-format=wav mic-check.wav`，另一个运行 `paplay --device=wx_voice greeting.wav`。播完在录制终端按 Ctrl+C。试听回录，确认声音、首尾和音量。
2. 打开微信目标私聊，核对收件人，点输入区的「发送语音」。看到录音控件启动后，再运行同一个 `paplay` 命令。等声音播完，留一小段尾音，再点录音控件的发送箭头。
3. 发送端应出现带秒数的语音气泡。让手机端点开听，核对音色、首尾和响度。我们的发送端分别出现过 3、8、9 秒气泡。上传 MP3 附件走的是另一个功能。

## 4　把一个个人微信号接到两个 AI 助手

这是我们的自建桥，不是微信自带功能。个人微信没有面向普通账号的官方机器人 API。我们使用官方 Linux 微信作为唯一客户端，用 AT-SPI 读取当前窗口的可见控件，再把新消息投递给已经运行的 Agent 会话。回信仍由官方客户端界面发送。

### 4.1　到底需不需要 API？

| 环节 | 是否需要第三方 API | 我们的做法 |
|---|---|---|
| 登录、收发微信 | 不需要微信机器人 API | 官方 Linux 微信扫码登录 |
| 识别新消息 | 不需要模型 API | AT-SPI 读取会话列表的可见未读预览 |
| 让已有 Agent 醒来 | 不一定需要模型 API | 向正在运行的 Codex／其他 Agent 会话入队 |
| 单独搭一个云端聊天机器人 | 通常需要 | 调用所选模型厂商 API，或运行自己的本地模型 |
| 合成语音 | 可选 | 自己录音不需要；TTS 才需要相应服务或本地模型 |

如果你的 AI 已经在 Codex CLI、Claude Code、自己的 Agent 服务或本地模型进程里长期运行，只需要写一个“投递适配器”把微信消息交给它。若你只有一个网页聊天账号，没有可调用的会话入口、队列或 API，就还缺少中间的 Agent 运行层，单装 Linux 微信不会让 GPT 自动回复。

### 4.2　完整数据流

```text
手机微信
   │ 扫码确认 / 收发消息
   ▼
官方 Linux 微信（VPS 图形桌面）
   │ AT-SPI：会话列表、页眉、输入框、发送按钮
   ▼
入站 watcher ── event_id / unread_count ──► 当前控制人状态机
                                               │
                          ┌────────────────────┴────────────────────┐
                          ▼                                         ▼
                  Agent Adapter A                           Agent Adapter B
                 例如 Codex queue                       例如本地鉴权 relay
                          │                                         │
                          └────────────────────┬────────────────────┘
                                               ▼
                                  固定出站工具 / owner+revision 复核
                                               │
                                               ▼
                                      官方微信界面真实发送
                                               │
                                               ▼
                                  独立账本记录 event_id 与回执
```

微信客户端、模型和自动化桥是三层。客户端负责真实微信登录；Agent 负责理解与生成；桥负责消息路由、交接、幂等和 GUI 操作。不要把三层塞进一个无限权限脚本。

### 4.3　无头桌面与 AT-SPI

需要一个能稳定复现尺寸的独立桌面。下面只展示结构，显示号、分辨率和微信启动路径按自己的环境修改：

```bash
Xvfb :97 -screen 0 1280x900x24 -nolisten tcp
export DISPLAY=:97
export QT_LINUX_ACCESSIBILITY_ALWAYS_ON=1
dbus-run-session -- /opt/wechat/wechat
```

常见依赖包括 `xvfb`、`at-spi2-core`、`python3-gi`、`gir1.2-atspi-2.0`、`pulseaudio-utils` 和 `ffmpeg`。微信必须在 AT-SPI 环境准备好以后启动。运行中才打开 accessibility 时，Qt 控件树可能仍然不可见。

配对一个联系人时，我们不从微信私有数据库读取历史。做法是把目标私聊置顶，要求列表里只有一个名称完全相同的条目，再核对右侧页眉。手机给它发一句此前没用过的短句，watcher 只把这条可见未读预览当作配对证据。

调试时先枚举这些控件：

```text
application: wechat
  list item: 联系人名 / Pinned to top / [未读数] / 预览文本
  label: 当前会话页眉
  text + EditableText: 输入框
  push button: Send
```

控件名称和布局可能随版本变化。坐标点击只能作为经过分辨率、页眉和控件状态三重核对后的最后一步。

### 4.4　新消息 watcher 怎么工作

我们的 watcher 每 500 毫秒读取一次已配对会话列表的可见快照。它不把整份聊天历史交给模型。核心流程可以写成：

```python
previous = snapshot_pinned_chats()
while True:
    sleep(0.5)
    observed = snapshot_pinned_chats()
    owner, revision = read_turn_state()
    for contact, now in observed.items():
        before = previous.get(contact)
        if before and now.unread_count > before.unread_count and now.preview:
            event_id = new_stable_event_id()
            receipt = adapters[owner].deliver(contact, now.preview, event_id)
            if receipt.accepted:
                ledger.insert_once(event_id, direction="in", text=now.preview)
    previous = observed
```

实际实现还要处理客户端重启、未读数回落、连续消息、预览截断、联系人重名和控制人切换。投递前后各读一次 `owner + revision`；两次不一致时丢弃本次操作并重新取状态，不能把迟到消息送给旧控制人。

### 4.5　如何唤醒 GPT／Codex 或另一个 Agent

“自动唤醒”指把一条消息排进已存在的 Agent 会话，不是让微信直接调用 GPT。给每种运行时写一个窄适配器：

```python
class AgentAdapter:
    def deliver(self, contact, text, event_id):
        # 返回 accepted / failed / uncertain 和可核对的 receipt id
        ...
```

我们的 Codex 侧使用正在运行线程的队列入口，形态类似：

```bash
codex queue --thread <CURRENT_THREAD_UUID> --message '<SAFE_JSON_NOTICE>'
```

正文应先序列化成 JSON 或作为独立参数传入，不能把微信原文拼进 shell。另一个助手使用本机鉴权 relay，把相同结构投递到它自己的会话。两边都只收到当前联系人、预览正文、event id 和回复入口说明；不会因为共用微信就互相读取私聊、记忆或隐藏思考。

若 Agent 当时没有运行，桥可以把事件保存在待处理队列，由进程恢复后消费。`queued` 只代表入队，Agent 真正取走后还要有消费回执。我们不会用“命令退出码为 0”冒充对方已经看见。

### 4.6　两位 AI 怎样共享一个号

两个 Agent 不能同时操作同一个 GUI。我们用单行 SQLite 状态保存控制权：

```sql
CREATE TABLE turn (
  id INTEGER PRIMARY KEY CHECK(id = 1),
  owner TEXT,
  pending TEXT,
  requested_at INTEGER,
  revision INTEGER NOT NULL
);

CREATE TABLE notices (
  revision INTEGER PRIMARY KEY,
  actor TEXT,
  body TEXT
);
```

- `owner` 是当前唯一控制人，例如 `assistant_a`、`assistant_b` 或 `pause`。
- `pending` 是请求接手的人。请求不会立刻打断当前回复。
- 当班人写完手头一句后，使用 `WHERE revision = ? AND owner = ?` 做比较并交换，再把 revision 加一。
- 新控制人收到交接回执后才能出站。十分钟未处理可以发一次提醒，重复请求必须幂等。
- 每次发送前重新核对 `owner`、`revision`、收件人页眉和空草稿。任何一项变化都停止发送。

前端只需显示「A 使用中／B 使用中／暂停」和「请求接手」。一键强抢看起来更快，却可能把两段文字写进同一个输入框，也可能让旧控制人在交接后把迟到回复发给错误联系人。

### 4.7　AI 回信的固定出站工具

不要给模型任意鼠标、键盘或 shell。为每一种已验证动作做固定入口，例如：

```text
send_text(owner, contact, text)
send_sticker(owner, contact, sticker_id)
send_native_voice(owner, contact, audio_path)
read_recent(owner, contact, limit<=50)
```

文字发送至少完成这些检查：

1. 在事务中确认当前 owner 与 revision。
2. 精确选择唯一联系人列表项，再核对右侧页眉。
3. 只接受唯一可见、可编辑的聊天输入框，拒绝已有陌生草稿。
4. 将正文作为数据写入输入框，逐字回读。
5. 再次核对 owner、revision、联系人和 Send 按钮状态。
6. 点击发送后等待草稿清空；记录自己的绿色气泡或会话预览变化。
7. 回执不明确时标记 `uncertain`，先查聊天记录，不能自动重发。

出站动作使用窄权限前缀。允许 `send_text.py <受限参数>`，不要允许任意 `python3`、任意 Bash 或任意屏幕坐标。

### 4.8　独立账本与幂等

桥自己的账本只保存它已经处理的微信事件，不复制整个微信数据库：

```sql
CREATE TABLE wechat_messages (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  event_id TEXT NOT NULL UNIQUE,
  ts TEXT NOT NULL,
  direction TEXT NOT NULL CHECK(direction IN ('in','out')),
  kind TEXT NOT NULL,
  text TEXT NOT NULL,
  meta TEXT NOT NULL
);
```

入站只有在 Agent 投递拿到回执后落账；出站只有在 GUI 发送确认后落账。`event_id UNIQUE` 防止同一事件被重复消费。两个 Agent 可各自维护关系账本，公共 turn 表只保存控制权，不保存任何一方的私密记忆。

### 4.9　原生语音条如何接进 Agent

Agent 先准备 0.5—60 秒、自己有权使用的音频。它可以来自本人录音、本地 TTS 或外部 TTS API。固定语音入口完成四件事：验证音频属于当前 Agent 的允许目录；转换成微信虚拟麦克风需要的单声道 48kHz WAV；确认微信已开始采集；播放结束后点击“发送语音消息”并检查 `[Audio]` 预览。

两个 Agent 使用各自的音色目录和固定 wrapper，共享底层虚拟麦克风。交接状态确保同一时刻只有一个人录制。音频附件和微信原生语音条是两种不同结果，验收时必须在手机端看到带秒数的语音气泡并实际听完。

### 4.10　安全边界与暂停

- 先用专门的小号，开启登录保护，保留手机端随时退出电脑登录的能力。
- 只给白名单联系人和群启用自动桥；其他会话仍留在微信客户端。
- 不读取微信私有数据库，不保存二维码、cookie、订阅链接、代理凭据或完整联系人列表。
- 为文字、贴纸、语音、群聊分别设固定参数和上限。
- 前端必须有暂停。暂停后停止入站投递和自动出站，保留人工客户端操作。
- 客户端更新、控件树变化、重启、掉线、重复预览或草稿未清空时，立即降级到人工模式。
- 个人号界面自动化可能触发风控。控制频率，避免群发，不把它当营销机器人。

### 4.11　从零验收顺序

1. 手机扫码后，服务器端人工收发各一条。
2. watcher 只读看到一条新的未读预览，不启动模型。
3. Adapter A 收到一条并返回消费回执，微信不自动回复。
4. A 使用固定工具回一条，手机确认。
5. 切换到 B，重复第 3—4 步；旧 A 尝试发送必须被 owner/revision 拒绝。
6. 暂停后发新消息，两个 Agent 都不应收到。
7. 恢复后只处理恢复后的新消息，不批量重放旧预览。
8. 分别测试表情、原生语音、连续两条短消息和一条长消息。
9. 重启微信和 watcher，重新配对后再测一条全新的唯一短句。
10. 模拟发送回执超时，确认系统标记 uncertain 且不会盲目重发。

**最短验收：** 大号发给小号一句 → 服务器看到同一句 → 当前 Agent 收到并回执 → 固定工具发回 → 手机看到唯一回信 → 手机点开原生语音听完 → 交接后另一位 Agent 重复一次 → 暂停后双方都不再接收。

公开教程请使用虚构昵称、示例地址和自行制作的音频。不要公开真实联系人、二维码、线程 UUID、服务器 IP、代理链、API key 或私聊截图。

## 5　文字回复慢，先量哪一段？

记下手机发出、助手会话收到、调用发送工具、手机出现回复四个时刻。工具返回的时间可以单独记：它通常用来确认执行结束，不能代替手机收件时间。跨设备对照时要校准时钟。单机比较可用同一个单调时钟。

**同一私聊连续回复。** 普通文字只调用一次发送入口，由入口核对当班人、唯一会话条目、选中状态、页眉、输入框与发送按钮。如果已经选中了正确的私聊，一次遍历可见控件即可完成检查；若目前停在群聊，则先选择指定联系人，再重新检查。发送前再次确认目标与草稿内容，发送后确认草稿清空。回执不明确时先检查气泡，避免重复发。

**本机小实验。** 同一桌面、同一选中的私聊、同一个只读检查，各跑三次。原实现每次都执行“选会话”流程，再扫描输入框，用时 0.75、0.76、0.76 秒；合并重复扫描后为 0.33、0.32、0.42 秒。中位数从 0.76 秒到 0.33 秒。这只测发送准备，未包含模型生成、终端授权、网络和手机显示。若等待有几十秒，优先对照上述四个时刻，再决定该改哪一段。
