<p align="center">
  <img src="design/app-icon.png" alt="Loops" width="96" height="96"/>
</p>

<h1 align="center">Loops</h1>

<p align="center">
  <strong>在你的 Mac 上跑 Claude Code 任务，每跑一次都更懂你。</strong><br/>
  按定时、事件或手动运行 <code>claude -p</code>，结果推到菜单栏和手机，你对结果的处理让下一次做得更好。
</p>

<p align="center">
  <a href="https://loops-website.xlsama.workers.dev/zh/"><strong>官网</strong></a>
  ·
  <a href="https://github.com/xlsama/loops/releases/latest">下载</a>
  ·
  <a href="https://github.com/xlsama/loops/issues">问题反馈</a>
  ·
  <a href="./README.md">English</a>
</p>

---

## 哲学

### 每次运行之后都在进化

一个任务按触发反复运行、每次运行后都会进化，就是一个 loop。每个任务由 `prompt.md` 和 `loop.json` 组成：触发到点后，launchd 启动 `claude -p`，读取任务和你的本地环境，产出结论、产出文件和等你确认的事，然后推送到 Mac 和手机。

进化的信号来自你对结果的处理：确认、拒绝、回复，或者不理。你在回复框里说一句「以后别写这么长」，Agent 会调用 `loops edit` 改掉任务的 `prompt.md`（复杂做法则改对应的 skill），下一次运行立即生效。即便不改 prompt，每次全新的运行开头也会自动带上最近几次你的回复、同意、拒绝和未回复的记录，Agent 会照着做，不再原样重复你拒绝过或没理会的事。

![循环](docs/loop.png)

### 渐进授权

对外或不可逆的操作（提交、发送、发布、删除）不需要一开始就放权。Agent 先把能准备的都准备好，在回复末尾把每件事单独写成一行 `LOOPS_CONFIRM: <要做什么>`，然后停下来等你。你在菜单栏 App 或 CLI 里逐条确认或拒绝，确认之后 Agent 在同一个 Claude 会话里接着执行。同一类事跑顺了、信任攒够了，再在 `prompt.md` 里放宽边界——连着多次都同意同一类操作时，Agent 也会在确认请求里提议以后不用再问。

### 产出回到环境，模型升级自动变强

每次运行写回的报告、草稿、台账都会留在你的环境里，下一次运行站在这一次的产出上面继续往前走。任务本身只是描述目标和边界的纯文本，底层模型升级后，既有任务不需要重写就会自动变强。

### 两种循环

- **做事的循环**（日报、盯 CI、报销）：越跑越少找你，平常安静地在后台做完，有异常或需要确认时才出现。
- **成长的循环**（复盘、导师）：你的参与本身就是产出，目标不是零打扰，而是每次找你都值得点开。

### Agent 优先

CLI（`loops`）是唯一的入口，所有命令非交互，stdout 输出一行紧凑 JSON，失败时以退出码 1 结束并在 stderr 输出 JSON 错误。菜单栏 App（AppKit）本身不直接改状态文件，每个操作和设置都调用 CLI，Agent 用 CLI 和仓库自带的 skill 就能做到 App 里的一切。人在 App 里看结果、做确认，建任务、改任务交给 Claude Code 说一句话就行。

### 本机运行

任务直接跑在你自己的 Mac 上，能访问你的本地文件、内网、本机所有 CLI 以及已登录的 Claude Code。定时和事件任务由 launchd 经 `Loops.app` 启动，需要读取受保护数据（如浏览器历史、屏幕使用时间）时，在系统设置里给 `Loops.app` 开一次「完全磁盘访问权限」即可。所有任务配置都是普通文件且不含密钥，可以直接放进 dotfiles 仓库管理。

## 概念

![一次运行](docs/run.png)

![一次运行的状态](docs/lifecycle.png)

| 概念 | 是什么 |
|---|---|
| 任务（loop） | `~/.config/loops/<name>/` 下的 `prompt.md` 和 `loop.json`，按触发反复运行 |
| 运行（run） | 一次触发（定时、事件、手动），对应一个 Claude 会话；运行次数、失败和费用都按运行算 |
| 轮（turn） | 运行里的一来一回：一次输入和 Agent 的一次回答。第一轮的输入是触发（`trigger`），之后的确认或回复（`reply`）、重试（`retry`）、在终端继续后用 `loops note` 记回的（`resume`），都在同一个会话里接着做，记在运行的 `turns` 里，不另起一条运行 |
| 产出（output） | Agent 用 `loops attach` 登记到某一轮的文件或链接；运行的产出按路径去重，以最新一轮为准 |

## 功能

### 触发

- **多条命名定时**：使用标准 5 段本地时区 cron，单个任务可配多条命名定时（如每日、每周、每月），prompt 里用 `{{schedule}}` 区分本次触发，也能用 `--as` 按指定定时试跑。
- **中国法定工作日**：内置中国法定节假日日历（含调休），加上 `--workdays` 会跳过放假的周一到周五、包含调休上班的周末，任务内也可运行 `loops workday` 查询某天是否工作日。
- **事件触发**：常驻进程 `loops watch` 接收本地 webhook 或 `loops emit`，支持窗口防抖、每小时限频、按事件 ID 去重和嵌套字段通配过滤，事件内容自动附给 Agent 或注入 `{{event}}`。
- **手动触发与模板变量**：随时在菜单栏点击或通过 CLI 触发，prompt 内置 `{{today}}`、`{{yesterday}}`、`{{weekStart}}`、`{{now}}` 等日期变量。

### 菜单栏 App

- **待处理**：集中列出失败和等你确认的运行，可一键标为已处理；有任务失败时菜单栏图标支持显示红点提醒。
- **按轮展示的运行时间线**：每轮输入和回答依次排列，旧的轮折叠成一行，最新一轮展开；顶部汇总去重后的产出，每轮单列该轮新出现的产出。
- **逐条确认或拒绝**：针对 Agent 提出的每条 `LOOPS_CONFIRM` 事项分别选择同意或拒绝；只拒绝不附言时直接收掉，不唤醒 Agent。
- **回复、重试与在 Claude 中继续**：可直接给任意运行回一句话在原会话后台继续；失败后在原会话接着重试；需要深入交互时在新终端（支持 Terminal.app、Rex 或自定义终端命令）恢复该运行的 Claude 会话，处理完由 Claude 用 `loops note` 记回本次运行。
- **产出文件按扩展名选打开方式**：可按扩展名配置指定 App 或 shell 命令打开产出文件，未配置的沿用系统默认。
- **按天统计热力图**：在面板里按天展示近期运行次数与失败情况，点击任意一天即可筛选当天的运行记录。

### 通知

- **macOS 通知**：菜单栏 App 发送系统通知，点击直接打开对应任务和运行的结论；支持按 `always`、`changes`（有新情况才推）、`failure`、`never` 控制推送时机。
- **Bark 手机推送**：支持推送到手机 [Bark](https://github.com/Finb/Bark)，推荐保存 1Password 引用，也支持本地 Key 或自建 Bark 服务器。
- **上传到 R2 / S3 的结果页**：推送前可将完整结论和登记的产出上传到 S3 兼容存储（Cloudflare R2、S3 等）生成网页（Markdown 产出自动渲染成网页），点手机通知直接查看；默认 7 天有效预签名链接，也可绑定自定义域名，单个任务支持 `--no-upload` 保持本地。

### 可靠性

- **同任务排队**：同一个任务同时只跑一个，新来的定时、手动、回复、重试或事件按到达顺序排队；同一条定时重复到点、排队超时或手动停止时记为已跳过；运行中修改定时会推迟重载 launchd，不打断当前运行。
- **临时错误自动重试**：遇到网络抖动、限流或 5xx 等临时错误时自动重试 2 次（间隔 1 分钟、3 分钟）。
- **撞到用量上限自动重试**：触发 Claude 用量上限时自动解析额度恢复时间，到点后由 launchd 在原会话自动重试。
- **登录失效提示**：检测到 Claude 登录失效时单独标记并推送提醒，提示在终端重新登录。
- **回收站与容错**：删除的任务连同配置和运行数据移入回收站保留 30 天，随时可恢复；单个任务 `loop.json` 损坏时只跳过并提示，不影响其他任务和既有定时；运行记录、日志和事件按保留天数自动清理（默认 180 天，每个任务至少保留 20 条）。

### 给 Claude Code 的 skill

- **对话式建任务与验证**：App 内置 skill，链接到 Claude Code 后直接用自然语言就能新建、修改、排查任务——它会先实际走通取数命令、写出无人值守可读的 `prompt.md`、用与定时一致的 `--launchd-env` 环境试跑并核对产出与日志，再向你汇报。

## 快速开始

### 要求

- macOS 26
- 已登录的 Claude Code CLI（`claude`）

### 下载安装

1. 从 [Releases](https://github.com/xlsama/loops/releases/latest) 下载 `Loops.zip`，解压后把 `Loops.app` 拖进「应用程序」并打开一次。
2. 把内置的 CLI 和 skill 链接出来：

   ```bash
   mkdir -p ~/.local/bin ~/.claude/skills
   ln -sfn /Applications/Loops.app/Contents/Helpers/loops ~/.local/bin/loops
   ln -sfn /Applications/Loops.app/Contents/Resources/skill ~/.claude/skills/loops
   loops sync
   ```

### 在 Claude Code 里建第一个任务

最推荐的方式是直接在 Claude Code 里说一句话：

> 每个工作日 18:00 帮我把今天的提交整理成日报草稿

装好 skill 后，Claude Code 会确认目录、格式和边界，建好任务，按定时环境试跑一次并检查产出和日志，最后把下次运行时间和试跑结论汇报给你。之后你在菜单栏的 Loops 里看结果、做确认或回复即可。

### 常用 CLI 命令

```bash
loops list                                                               # 查看所有任务与下次运行时间
loops add daily-report --title 日报 --schedule "0 18 * * *" --workdays --cwd ~/project --prompt-file prompt.md
loops run daily-report --launchd-env                                     # 按定时环境前台试跑
loops inbox                                                              # 查看失败和等你确认的运行
loops reply daily-report --approve 1 --message "以后精简一点"              # 逐条确认或回复，原会话后台继续
loops retry daily-report                                                 # 在原会话重试失败的运行
loops resume daily-report                                                # 在新终端恢复该运行的 Claude 会话
loops --help                                                             # 查看全部命令
```

完整命令列表见 `loops --help`（单条命令见 `loops <command> --help`）。

## 配置和数据

Loops 将配置和运行数据分开存放，运行 `loops paths` 可查看实际路径：

| 目录 | 内容 | 能否进 git |
|---|---|---|
| `~/.config/loops/` | `config.json`（全局默认、打开方式、Bark 服务器与 1Password 引用、存储地址、watch 端口），各任务的 `<name>/loop.json` 和 `<name>/prompt.md` | 能，不含密钥 |
| `~/.loops/` | 各任务的 `<name>/`（运行记录、日志、附件、事件、运行锁），回收站 `trash/`，节假日缓存 `calendar/`，`runtime.json`，以及密钥 `watch.json`、`bark.json`、`storage.json` | 不能 |

- `~/.config/loops` 整个目录可以是 dotfiles 仓库的软链接，CLI 和菜单栏 App 都写进链接目标，不会替换链接；换机器后建好软链接再跑一次 `loops sync` 即可重建全部 launchd 定时。
- 测试或临时隔离时可通过环境变量 `LOOPS_HOME` 指定运行数据目录、`LOOPS_CONFIG_DIR` 指定配置目录；只设 `LOOPS_HOME` 时，配置目录默认位于 `$LOOPS_HOME/config`。

## 手机推送和结果页

### Bark 手机推送

```bash
loops bark set op://<vault>/Bark/credential
loops bark test
```

推荐使用 1Password 引用，配置里只存引用不落明文。也可以直接传入 Bark Key 或 Bark App 首页链接，明文 Key 会存在 `~/.loops/bark.json`，不进配置目录。

### 结果页（R2 / S3）

```bash
loops storage set https://<account>.r2.cloudflarestorage.com/<bucket> --access-key-id <id> --secret-access-key <key>
loops storage test
```

Access Key 存在 `~/.loops/storage.json`。默认生成 7 天有效的预签名链接（bucket 无需公开），绑定了自定义域名或 `r2.dev` 时可加 `--public-url <url>`；某个任务的结果不想离开本机时运行 `loops edit <name> --no-upload`。

## 定价

**$19 一次买断**，可用于 2 台 Mac，更新永久免费，没有订阅。Loops 用的是你自己的 Claude 订阅，不额外收 AI 费用。

## 问题反馈

这个仓库用来收 [Bug 和问题](https://github.com/xlsama/loops/issues)。报 Bug 时请附上 Loops 版本（`loops --version`）、macOS 版本、你做了什么、预期是什么、实际发生了什么。
