# 菠萝粤语精听

粤语播客精听台。为粤语学习者做的 Obsidian 插件：**每句自动标粤拼**、逐句字幕跟随、点字查义、跟读录音、生词本、错题本、打卡统计与笔记沉淀。

## English summary

Pineapple Cantonese Listening is an Obsidian plugin for learning Cantonese from podcasts, with automatic Jyutping for every sentence.

- **Install**: Settings → Community plugins → Browse → search `Pineapple Cantonese Listening` → Install → Enable, then click the ribbon icon.
- **Jyutping**: every sentence is annotated automatically; click a word for Jyutping, pinyin and an English gloss. The 31k-entry dictionary is embedded in `main.js`, so lookup works right after a marketplace install.
- **Listen**: click any sentence to play from there; single-sentence loop, speed control, auto-advance, and transcript search.
- **Study**: spaced-repetition vocabulary, mistake notebook, shadowing with a coverage score, and a listening clock with blind-listening comprehension checks.
- **Transcripts**: if a feed has no transcript, paste SRT/VTT or set up optional local ASR (sherpa-onnx SenseVoice) — Settings → Optional add-ons → three steps with copy/download buttons.
- **Privacy**: feeds, transcripts, stats, recordings and notes stay in your vault. No telemetry, no account. Network access is only used to fetch feeds, audio and transcripts.

Desktop only (local Python is used for ASR and TTS).

## 和英文版的区别

| | 菠萝英语精读 | 菠萝粤语精听 |
|---|---|---|
| 字幕 | 逐句英文 | 逐句粤语 + **自动粤拼（Jyutping）** |
| 查词 | 点单词 → 音标/英释 | 中文无空格，用词典最长匹配切词 → 粤拼 + 普拼 + 英释 |
| 发音 | 系统 TTS | 没有粤语 TTS，靠粤拼 + 原声跟读 |
| 转写 | Whisper（12 倍速） | SenseVoice（支持粤语 yue，约 10 倍速） |
| 图标 | 🎧 headphones | 🌐 languages |

## 装法

**推荐：社区插件市场** —— Obsidian → 设置 → 第三方插件 → 浏览 → 搜 `Pineapple Cantonese Listening` → 安装并启用。首次审核通过、目录同步后即可搜到；在此之前可用下面的手动安装，或用 BRAT 填仓库地址公测。

**手动安装**

1. 从 Release 下载 `main.js`、`manifest.json`、`styles.css` 三件，放进 `你的库/.obsidian/plugins/pineapple-cantonese/`（或解压整个 zip 包）
2. Obsidian → 设置 → 第三方插件 → 关闭「限制模式」→ 刷新 → 打开「菠萝粤语精听」
3. 左侧栏出现语言图标，点开即用

> 市场安装只下载上述三件套，**粤语词典已内联在 `main.js` 里，点字查义开箱即用**；本地转写 / 发音等可选增强见「网络、权限与可选增强」章节。

目录结构必须是 `.obsidian/plugins/pineapple-cantonese/main.js`，多套一层文件夹会认不到。

## 内容源

首次打开会自动订阅 3 个核心源（速度快、大陆可直连）。点左栏「＋」打开「发现订阅」：顶部两个按钮是「一键订阅核心 3 个」和「订阅全部 7 个粤语学习源」，下面按分组列出全部预置源。

> **首次打开会弹一页「欢迎使用」**：说明核心功能开箱即用、逐句文本从哪来，并有一个「一键安装本地转写（可选）」按钮可直接打开安装向导。不想配点「开始使用」关掉即可；以后不再弹，需要时从命令面板搜「一键安装本地转写」也能打开。自动订阅时若某个源暂时连不上（大陆网络常见），不会报错打断你——欢迎页会如实告诉你成功几个、失败几个，去「发现订阅」挑标注「大陆可直连」的源即可。

**粤语学习 · 真粤语发音（实测：识别模型判定为 `yue`，音频直连可播）**

- **Boba Break Cantonese** — 真实粤语日常对话，语速偏慢、句子短，最适合起步（15 集）
- **今日一齊講廣東話啦** — 全粤语闲聊，122 集，自然语速；firstory.me 偶发超时，连不上时换其它源
- **Learn Cantonese Daily** — 每天 3–4 分钟：英文讲解 + 真粤语示范，248 集
- **「尴卵尬」粤语播客** — 荔枝 FM 上的粤语闲聊，120 集，口语密集；音频在 cdn.lizhi.fm 国内直连

**粤语学习 · 课程式**

- **CantoneseClass101** — 62 集分级课程，每集结构固定（对话 → 讲解 → 复习），适合从零跟
- **粤语学习 · 港你知（喜马拉雅）** — 喜马拉雅上的粤语教学节目，m4a 音频在国内 CDN；个别单集可能需要重试

**粤语学习 · 中文为普通话朗读**

- **Learn Cantonese with Fexingo** — 284 集全部自带逐字稿，中英对照讲词汇。
  ⚠️ **但播客里的中文是普通话 TTS 朗读的，不是粤语。** 拿它练阅读和词汇可以，听发音请点句子右侧 🔊。

**粤语节目 · 大陆可直连**：廣東話聖經故事（84 集叙述型粤语）

**视网络而定**：RTHK Naked Cantonese、BBC 时事一周（粤语）、Chatty Cantonese —— 这三个域名在大陆多数网络超时，有代理再用。

## 怎么用

1. 打开一集 → 自动找现成逐字稿 → 每句下面标粤拼
2. **单击句子**＝从这句播放；**双击字词**＝查粤拼、普拼、释义 → 一键进生词本
3. **听发音**：双击字词听单个词的粤语发音，或点句子右侧 🔊 听整句——走 edge-tts 的港式粤语音色（`zh-HK-HiuGaai` / `WanLung`），和粤拼一致
4. **播放进度条**：播放器里可直接拖动跳转到任意位置，拖动不会误计学习时长；**当前句聚焦**会在播放时突出当前句、淡化其余句子，高亮色可在设置里换成蓝/绿/紫/粉/灰或自定义色号（默认琥珀），也可关掉聚焦
4. 听不清就开「**单句循环**」，反复磨一句；想连续听就开「**自动连播**」，句尾自动进下一句（两者互斥）
4. 跟读：点句子右侧 🎙 直接录音（不播原句，避免把原声录进去）→「↺ 听我的」对比；设置里开「跟读达标才进下一句」后，低于 70 分停在这句重练，达标自动进下一句
5. **字幕搜索**：字幕区顶部搜索框，输入即过滤、回车跳到下一处命中
6. **引用即笔记**：句子右侧「引」按钮 → 把这句和**可点击的时间戳**写进 `{笔记目录}/粤语精听引用.md`，点时间戳跳回原句
5. 「**只看粤语**」隐藏英文讲解句，只留粤语句子（Fexingo 这种中英混排节目很有用）
7. 「存为精读笔记」生成带原文链接、粤拼生词表、笔记待填区的 Markdown

## 逐字稿从哪来

三层，逐级降级：

1. RSS 里的 `podcast:transcript`（Fexingo 全部 284 集都有）
2. 单集网页里指向 transcript 的链接（限同域名）
3. 都没有 → **本地转写**（SenseVoice，支持粤语，免费离线，20 分钟音频约 2 分钟）

Fexingo 的字幕是纯文本、没有时间轴。这种会在顶部提示「没有时间轴，点句不会跳转」，并给一个「**本地转写对齐时间**」按钮，跑一遍识别就能拿到真实时间。

## 本地转写（可选）

不配也能正常用——听、读、查词、跟读、笔记都跑得动，只是没字幕的节目不会有逐句文本。

**最简单：一键安装。** 首次打开的欢迎页有「**一键安装本地转写（可选）**」按钮，直接点它即可；也可以到 `设置 → 第三方插件 → 菠萝粤语精听`，在设置页下方「不想折腾？用一键安装」处点「**一键安装本地转写**」，或按 `Ctrl/Cmd+P` 搜「一键安装本地转写」。**电脑上没装 Python 也能用**：Windows 上插件会自动下载一份官方便携版 Python（约 11MB，绿色解压、无需管理员权限、不写注册表），已装 Python 但没加进 PATH 也会自动扫描到。之后依次完成：准备独立环境 → 用清华源装 `sherpa-onnx` 与 `av` → 写入转写脚本 → 下载 SenseVoice 模型（约 240MB，走 hf-mirror）→ 自动填好路径并检测。全程有进度条，不上传任何音频或笔记。依赖锁了版本（`sherpa-onnx==2.0.1`、`av==14.2.0`），Python 包和模型都会校验 SHA256，损坏自动重下。macOS / Linux 暂不支持自动装 Python，向导会打开 python.org 引导你手动安装。

装好后，打开一集没有字幕的节目，会看到「一键安装本地转写并转写这一集」按钮：已配置时按钮显示为「本地转写这一集（约 N 分钟）」，直接点即可生成逐句字幕。若音频因为**地区限制 / 网络问题**下载失败，会给出中文提示，可换源、手动粘贴字幕或检查代理后重试。

Windows 上无需预先安装 Python——向导会自动装好便携版（macOS / Linux 需先到 [python.org](https://www.python.org/downloads/) 装 Python 3 并勾选 Add Python to PATH）。所有安装文件放在系统应用数据目录 `pineapple-asr/pineapple-cantonese/`（Windows 在 `%LOCALAPPDATA%`，macOS 在 `~/Library/Application Support`，Linux 在 `~/.local/share`），含 `python/`（自动装的便携版）或 `.venv/`（用系统 Python 时）+ `model/`，不在插件目录里——Obsidian 更新插件时不会冲掉环境，也不会进笔记。

手动配置也可以（适合已有 Python 环境的用户）：

1. `pip install sherpa-onnx av`（Python 3.10+，建议独立虚拟环境）
2. 下载 [extras/transcribe_yue.py](https://raw.githubusercontent.com/louiseleeAI/pineapple-cantonese/main/extras/transcribe_yue.py)
3. 下载 SenseVoice small int8（`model.int8.onnx` + `tokens.txt`）

配置在 `设置 → 本地转写`，三个文件放在同一个目录：

```
<识别目录>/
├── model.int8.onnx      SenseVoiceSmall int8，约 228 MB
├── tokens.txt           约 0.3 MB
├── silero_vad.onnx      约 0.6 MB
└── transcribe_yue.py    转写脚本（本仓库 extras/ 里）
```

模型可从 `hf-mirror.com/csukuangfj/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17` 取。

## 跟读录音与质量检查

录音会**自动裁掉首尾静音**（约 0.12 秒余量），转成 WAV 存到 `Cantonese/录音/`，
文件名是 `<节目id>-<年月日>-<时分秒>.wav`，
同目录下维护一份 `索引.md`（时间 / 节目 / 句子 / 时长 / 文件链接）。目录可在设置里改。

录音结束时会把麦克风参数写进 `cache/diag.log`：

```
录音结束 mime=audio/webm bytes=48211 时长=3.2s 采样率=48000 声道=1
         回声消除=true 降噪=true 自动增益=true
```

这几个参数本身就是音质问题的常见来源——例如回声消除会把弱读音吞掉，
自动增益会让音量忽大忽小。

所以录音默认走**原声采集**：`echoCancellation / noiseSuppression / autoGainControl` 全部关掉。
粤语的入声尾音（-t/-p/-k）最容易被回声消除吃掉，关掉后尾音才留得住。
如果录出来太轻，再去设置里关掉这个开关。

检查一条录音的质量：

```
python extras/check_rec.py 录音.wav --expect 1.4 --text "去边度食啊" \
    --jyutping "heoi3 bin1 dou6 sik6 aa3"
```

加上 `--jyutping` 会额外做**声调检查**：逐音节测基频，看**同一个声调的字音高是否一致**。
它不需要标准音的绝对音高，所以男女声、音量大小都不影响判断：

```
声调：
      音节      声调  音高      相对整句
      heoi3     3     206.5 Hz   -0.6 半音
      haa6      6     213.3 Hz   +0.0 半音
      sing4     4     207.8 Hz   -0.5 半音
      jat1      1     198.0 Hz   -1.3 半音     ← 第1声却读成了低平
      gaan1     1     250.0 Hz   +2.7 半音
      caan1     1     254.0 Hz   +3.0 半音
      teng1     1     242.4 Hz   +2.2 半音
声调提示（只作定位，不作评分）：
  ~ 「jat1」（第1声）比同声调的其它字低 3.8 个半音
```

**只给定位，不给分数。** 一个「78 分」无法指导行动，「这个字低了 3.8 个半音」可以直接改。
声调检查要求音节能切分出来（你念的时候字间有停顿）；切不开时会退化成「每段音高」，
不声称对应哪个字。

会输出格式、电平、信噪比、语音占比，并在给 `--text` 时做识别比对：

| 指标 | 健康范围 |
| --- | --- |
| 采样率 | ≥ 16000 Hz（建议 44100/48000） |
| 峰值 | −12 ~ −3 dBFS（高于 −1 就有削波风险） |
| RMS | −30 ~ −18 dBFS |
| 信噪比 | > 20 dB |
| 语音占比 | 40% ~ 90% |

偏离会直接列成「发现 N 个问题」，比如「音量太小：峰值仅 −39.0 dBFS」
或「削波：21.36% 的采样贴顶」。

## 错题本 / 易错词 / 打卡统计

### 错题本（句子级）

听不清、读不顺的句子，点句子右侧的 **⚑** 就进错题本；再点一次取消。

- 侧栏底部 **错题本 N** 打开清单，按时间倒序
- 每行三个动作：**▶ 原句**（跳回那一集并定位、高亮这句）、**✓ 过关**（归档）、**✕** 删除
- 「过关」的行会打上删除线，切到「全部」还能撤回
- 同一句反复标记只累加「标记 N 次」，不会产生重复条目
- 自动同步到 `{笔记目录}/错题本.md`（表格：句子 / 来自 / 标记次数 / 最近标记 / 状态）

### 易错词

生词本顶部有三个筛选：**全部 / 待复习 / 易错**。

- 复习时点「忘了」→ 记一次 lapse，词自动进「易错」
- 判定规则：答错 ≥2 次，或刚答错还没想起来（熟度 0）
- 易错列表按答错次数排序，行内显示「答错 N 次」
- 答对一次会暂时移出，但答错历史保留；再错就永久留在清单里

### 打卡统计

侧栏底部「连续 N 天 · 今日 X 分钟」点开，或点 **打卡**：

- 连续天数、今日时长
- 本月时长 / 本月篇数 / 累计时长 / 学习天数
- 最近 30 天柱状图（拖动进度条的时间不计入，只算真正播放的音频）
- 最近 12 周热力图（5 档深浅，每格一天）
- 本月时长自动换算成「几集节目 / 几趟京沪高铁」
- 常听节目排行（花时间最多的源）
- 24 小时收听生物钟环形图（晨读者 / 夜航者）
- 小发现：听得最久的一天、凌晨还在听哪一集、哪集听了不止一遍
- 盲听自测：点「测一次」，随机抽 3 句隐藏字幕播放，自评听懂 / 半懂 / 没懂，按周看「不开字幕听懂多少」
- 底部汇总生词、易错词、错题数量

数据存在插件 `data.json`，同时每月写一份 `{统计目录}/YYYY-MM.md` 表格，方便在库里回看。

### 跟读打分

配好本地转写（SenseVoice）后，录完这句会自动识别，跟原句做**字级对齐**：

- 显示分数、对上几个字、「漏了哪些字」「多念了什么」
- 简繁差异、同音异体字（邊/边、嚟/来）按粤拼判定，不会因为写错字冤枉你
- 首句 3–6 秒（要加载模型），之后每句 1 秒左右；分数会记在「练 N」徽章旁
- 没配本地转写时这块不显示，其余功能照常用

### 错题连播

错题本里点「▶ 连播待过关」，只放这几句，一句接一句，不用回原集；点单行只放那一句。
每条错题都存了音频地址和起止秒数，即使那集被刷新挤出去了也能重听。

## 粤语发音（edge-tts）

点 🔊 时用微软的港式粤语音色合成，需要「本地转写」那一套 Python 环境，外加一个包：

```
pip install edge-tts
```

目录里要有 `tts_yue.py`（本仓库 `extras/` 里有），插件会以
`python tts_yue.py <输出> <音色>` 调用，正文从 stdin 传入。

三种音色，在设置里切换：

| 音色 | 声音 |
|---|---|
| `zh-HK-HiuGaaiNeural` | 女声，默认，最清晰 |
| `zh-HK-HiuMaanNeural` | 女声，略低沉 |
| `zh-HK-WanLungNeural` | 男声，接近播客男主播 |

**没配 Python 也能用**：会自动回落 Google TTS 的 `yue` 声道。但 Google 在境内经常超时，
建议配好 edge-tts。

合成一次约 1–3 秒，同词会缓存；双击字词时插件已在后台预取，点 🔊 通常立刻出声。

## 数据与致谢

- **粤拼标注**：[ToJyutping](https://github.com/CanCLID/ToJyutping) v3.1.1（MIT），数据来自 [rime-cantonese](https://github.com/rime/rime-cantonese)（CC BY 4.0）
- **粤语词典**：[CC-Canto](https://cantonese.org)（Pleco Inc.，CC BY-SA 3.0），31,764 条，含粤拼、普通话拼音、英文释义
- **语音识别**：[SenseVoice](https://github.com/FunAudioLLM/SenseVoice)（阿里 FunAudioLLM），经 sherpa-onnx 运行

## 生词标注与复习

选常用字 / 次常用字，字幕里较少见的字会带下划线标出；点词看粤拼释义、听原句原声、加入生词本，点「认识」的字以后不再标。

生词会连同**原句与原声片段**一起存下：本地转写时缓存的整集音频按字幕时间点截取，断网也能点开听。

复习有两种方式：

- **回想**：看词想意思，再点「记得 / 忘了」，按 1 / 2 / 4 / 7 / 15 / 30 天的间隔重复安排下次复习；
- **拼写**：听原声把单词拼出来，逐字母标出拼错的位置，回车提交。

统计弹窗里另有「生词复习」热力图，点某一天能看到当天复习过哪些词。所有数据只存本机，不上传。

## 离线使用

本地转写完成后，插件会把音频**留一份在本机应用数据目录**（不进笔记库、不上传），所以断网后打开同一集仍能用播放器听原音频、看逐句字幕、逐句跳转、单句循环、跟读打分、查词与记笔记。缓存**最多保留最近 30 集或 1GB**，超出自动删最旧的；设置页「离线精听」区块可查看占用、刷新和一键清空。

- 字幕缓存、生词本、错题本、打卡统计始终写在本机，断网照常记录。
- 粤语版查词不依赖网络（英语版网络查词失败时自动回退内置高频英汉词典）。
- 首次转写仍需联网下载音频；转写完成后的重听、学习记录、英语内置查词均可离线。
- 多设备之间**不会自动同步**离线数据；跨设备请用手写的 JSON 导出/导入。

## 网络、权限与可选增强（社区目录披露）

### 网络请求：全部由你的操作触发，没有后台轮询

| 用途 | 目标 | 触发时机 | 是否送出文本内容 |
|---|---|---|---|
| 订阅刷新、单集正文抓取 | **仅你手动添加的** RSS / 网页地址 | 点刷新、打开文章 | 否 |
| 音频流 | 订阅源 `enclosure` 里的音频 CDN | 点播放 | 否 |
| 粤语发音（主用） | 本机 Python 调 `edge-tts`，文本发往微软语音服务 | 点 🔊 / 双击字词预取 | **是：选中的中文词句** |
| 粤语发音（兜底） | `translate.google.com/translate_tts` | edge-tts 不可用时 | **是：选中的中文词句** |
| 查粵典 | `words.hk`（用系统浏览器打开**外部链接**，插件本身不发请求） | 点「查粵典」 | 浏览器行为 |

- **点字查义完全离线**：粤语词典随 `main.js` 内置（见下），不联网。
- **本地转写完全离线**：SenseVoice 在你本机跑，音频不出本机。
- **没有**账号体系、付费功能、遥测、崩溃上报，也不做自动更新或自行安装依赖。
- 抓取到的网页正文会先经 `sanitizeHtml` 移除 `script/style/iframe/object/embed/form` 与所有 `on*` 属性、拦截 `javascript:` 链接，再写入阅读区。

### 关于「发音」的隐私提示

点 🔊 听粤语发音时，那一句中文会被送到**微软（edge-tts）**，失败时再送到 **Google**。如果你不希望任何文本离开本机，就不要点 🔊，直接听播客原声——粤拼、逐句字幕、查词、生词、错题、统计、录音全部不依赖这两个服务。

### 访问库（vault）之外的文件

启用本地转写 / edge-tts 后，插件（**仅桌面端**，`isDesktopOnly: true`）会通过 Node 的 `fs` / `child_process` 读取你在设置里填写的目录，并启动本地 Python 进程。这些路径**完全由你手动填写、默认留空**，插件不会自行创建、下载或扫描它们。除此之外，插件只读写 vault 内的笔记和 `.obsidian/plugins/pineapple-cantonese/` 下的缓存与可选数据文件。

### 市场安装只含三件套 —— 词典为什么照样能用

Obsidian 社区插件市场只会下载 `main.js`、`manifest.json`、`styles.css`。为了让「点字查义」开箱即用，**完整的 CC-Canto 词典（31,764 条）以 gzip 压缩后内置在 `main.js` 里**，运行时解压到内存，不产生任何网络请求、不写临时文件、不需要手动放置。

加载顺序：优先读插件目录下的 `dict-yue.json`（老用户手动放的完整词典，行为与以前完全一致）→ 读不到或文件损坏时用内置副本。设置页「可选增强状态」会显示当前用的是哪一份、多少词条。

社区政策禁止插件自动下载或安装依赖，所以内置是唯一既能保留功能又合规的做法：数据是随 release 分发的静态内容，不是运行时下载。

以下为**其余可选增强**，市场安装不含对应脚本，缺失时自动降级：

| 增强 | 需要的额外文件 | 缺了会怎样 | 如何启用 |
|---|---|---|---|
| 本地 SenseVoice 转写 | `extras/transcribe_yue.py` + 自备 Python / 模型 | 没有现成逐字稿的节目不会有逐句文本，其余功能照常 | 手工放置 |
| 常驻识别（跟读打分加速） | `shadow_server_yue.py` | 退回逐句单次转写，首句慢几秒；**打分功能不失效** | 手工放置 |
| edge-tts 粤语发音 | `extras/tts_yue.py` + 本机 `edge-tts` | 自动回落 Google TTS 的 `yue` 声道 | 手工放置 |

启用方式：从本仓库源码或 Release 附件取得对应 `.py`，**手动**放进 `.obsidian/plugins/pineapple-cantonese/`（脚本）或 `<识别目录>/`（模型），再到「设置 → 本地转写」填目录与 Python 解释器。插件不会自动下载或安装这些文件，也不会自动下载或安装任何依赖（含词典、模型与 Python 脚本）。

### 第三方与许可

- 插件本体代码：MIT（见 `LICENSE`）。
- **CC-Canto 粤语词典**（Pleco Inc.，[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)）：31,764 条，含粤拼、普通话拼音与英文释义。仓库里的 `dict-yue.json` 是原始数据，`main.js` 里的压缩副本是同一份数据的重新序列化，**数据部分仍按 CC BY-SA 3.0 授权**，署名与出处见「数据与致谢」。
- [ToJyutping](https://github.com/CanCLID/ToJyutping) v3.1.1（MIT），数据来自 [rime-cantonese](https://github.com/rime/rime-cantonese)（CC BY 4.0）——用于自动标粤拼。
- [SenseVoice](https://github.com/FunAudioLLM/SenseVoice)（阿里 FunAudioLLM，经 sherpa-onnx 运行）、[edge-tts](https://github.com/rany2/edge-tts)：由用户自行安装，不在插件内分发。
- 预置订阅源里的播客版权归各自作者；插件只读取公开 RSS，不托管、不转载其内容。

## 反馈与支持

遇到报错、功能异常，或想提建议，可以直接提交 GitHub Issue：

- [报告问题 / 提建议](https://github.com/louiseleeAI/pineapple-cantonese/issues/new?template=bug_report.md) —— 从插件里的「反馈」按钮进入时，会自动带上插件版本、Obsidian 版本和系统信息，省去手写。
- [讨论区](https://github.com/louiseleeAI/pineapple-cantonese/discussions) —— 配置请教、使用心得、一般性问题。

插件设置页顶部和精听视图工具栏的右侧都有「反馈」入口（气泡图标），点一下就能打开，不需要记仓库地址。

## 已知限制

- **粤语发音主用 edge-tts**（需要 Python 环境，见下节），失败时回落 Google `tl=yue`；两者都不通才会报错，原声与粤拼不受影响
- 部分「粤语教学」播客其实是 AI 生成的，中文用普通话 TTS 朗读。插件会在订阅分组里标出来，并在打开这类节目时显示提示条
- RTHK / BBC 粤语 / buzzsprout 在大陆多数网络连不上
- 粤语没有官方书面正字规范，同音异写很常见（例：呢/哩），词典按常用写法收录
- Fexingo 那档节目的中文原声是普通话，插件无法改变源音频，只能另给粤语 TTS

---

## 上架与发布规范（维护者笔记）

本插件在 Obsidian 社区目录登记为 **Pineapple Cantonese Listening**；界面内的中文名「菠萝粤语精听」保持不变。

与同作者的 `pineapple-english` **不是同一插件的重复提交**：两者共享界面骨架，但语言管线完全不同（粤拼自动标注 / 中文最长匹配切词 / CC-Canto 词典 / SenseVoice 识别 / 港式粤语 TTS / 粤语播客源），目标用户与内容源不重叠，差异见开头「和英文版的区别」。

- **版本事实来源**：默认分支 HEAD 的 `manifest.json`；`versions.json` 记录每个历史版本对应的最低 Obsidian 版本；`package.json` 的 `version` 必须与 manifest 一致。
- **打 tag**：严格 `x.y.z`，**不带 `v`**。用 `node version-bump.mjs 1.2.1` 一次同步三处版本文件，提交后再 `git tag 1.2.1 && git push origin 1.2.1`。
- **Release 附件**：只放 `main.js`、`manifest.json`、`styles.css` 三件；`.github/workflows/release.yml` 会校验 tag 与 manifest 版本一致并自动生成 Release。`dict-yue.json` 与 `extras/*.py` **留在仓库源码里**供用户手动获取，但不作为市场安装附件。
- **无构建步骤**：`main.js` 既是源码也是产物（词典以静态压缩数据内联，见上文），仓库文件与 Release 附件逐字节一致。
- **仓库卫生**：`.gitignore` 已排除 `data.json`（私人学习数据）、`data.json.bak`、`cache/`、`backups/`、录音、`*.onnx` 模型与本地打包产物。提交前请确认这些文件没有进入公开仓库。
- **首次提交流程**：注册并登录 `community.obsidian.md` → Profile 连接 GitHub（只读授权）→ Plugins → New plugin 填仓库地址 → 自动审核 Scorecard 的 error 清零 → Publish。之后每次更新只需发新 Release，目录会自动同步到客户端的社区插件列表。
