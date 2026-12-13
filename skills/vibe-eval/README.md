# vibe-eval 用户手册

评估**人**驾驭 AI 编程助手的水平。不评代码质量,不跑被评项目。

## 安装

一条命令,出现勾选列表,勾你要装到哪几个助手,回车:

```bash
npx -y github:Ant-Intelligence/public-skills
```

列表里只有我们支持的助手,一共 9 行:Claude Code、Codex / Cursor / Kimi Code / DeepSeek harness、ZCode、Trae、Trae 国内版、Pi、CodeBuddy、Qoder、Qoder 国内版。本机已经装过的那几行会先勾上。

- 空格 勾选 / 取消,↑↓ 移动,a 全选,回车安装,q 退出。
- 默认装到用户目录,所有项目都能用。加 `-p` 装到当前项目。
- 不想开列表:`npx -y github:Ant-Intelligence/public-skills -a claude-code,pi`。名字见 `-l` 的输出。
- 装之前会把每份文件和 `manifest.json` 里的 sha256 对一遍。对不上就整份不装,原来的目录保持原样。

也可以用 `skills` 命令装,效果一样:

```bash
npx -y skills add Ant-Intelligence/public-skills --skill vibe-eval -g
```

`skills` 是一个开源的安装工具(<https://github.com/vercel-labs/skills>)。它从同一个 GitHub 仓取文件。区别:它的勾选列表是它自己写死的,有 50 多个助手,不是只列我们支持的这几家。

- `-g` 装到用户目录。去掉 `-g`,只装到当前项目。`-y` 不再逐项确认。Windows 建议加 `--copy`。
- 注意:`skills` 安装时默认向它的作者发一次匿名安装统计。不想发,先设 `DISABLE_TELEMETRY=1` 再装。上面那条 `npx -y github:...` 不发统计。

装完重启助手,在对话里说「用 vibe-eval 评一下」。

## 装在哪

| 助手 | 用户级(`-g`) | 项目级 |
|---|---|---|
| Claude Code | `~/.claude/skills/vibe-eval/` | `<项目>/.claude/skills/vibe-eval/` |
| Codex | `~/.agents/skills/vibe-eval/` | `<项目>/.agents/skills/vibe-eval/` |
| Cursor | `~/.agents/skills/vibe-eval/` | `<项目>/.agents/skills/vibe-eval/` |
| Kimi Code(`-a kimi-code-cli`) | `~/.agents/skills/vibe-eval/` | `<项目>/.agents/skills/vibe-eval/` |
| Pi(`-a pi`) | `~/.pi/agent/skills/vibe-eval/` | `<项目>/.pi/skills/vibe-eval/` |
| DeepSeek harness(`-a universal`) | `~/.agents/skills/vibe-eval/` | `<项目>/.agents/skills/vibe-eval/` |
| ZCode | `~/.zcode/skills/vibe-eval/` | `<项目>/.zcode/skills/vibe-eval/` |
| CodeBuddy(`-a codebuddy`) | `~/.codebuddy/skills/vibe-eval/` | `<项目>/.codebuddy/skills/vibe-eval/` |
| Qoder(`-a qoder`) | `~/.qoder/skills/vibe-eval/` | `<项目>/.qoder/skills/vibe-eval/` |
| Trae(`-a trae`) | `~/.trae/skills/vibe-eval/` | `<项目>/.trae/skills/vibe-eval/` |
| Trae 国内版(`-a trae-cn`) | `~/.trae-cn/skills/vibe-eval/` | `<项目>/.trae/skills/vibe-eval/` |
| Qoder 国内版(`-a qoder-cn`) | `~/.qoder-cn/skills/vibe-eval/` | `<项目>/.qoder/skills/vibe-eval/` |

`npx -y github:Ant-Intelligence/public-skills` 往每个勾选的目录各拷一份完整的文件,不建软链接,所以 Windows 上不用加 `--copy`。

`skills` 装进几个助手时,把文件放在 `~/.agents/skills/vibe-eval/` 一份,其他助手的目录是指向它的软链接。

## 给 DeepSeek harness(`dsh`)装

**只用 dsh 的机器,不要用「安装」一节那条不带 `-a` 的命令。** `skills` 不认识 dsh。它找不到认识的助手时,会往 50 多个助手的目录各放一份。

`skills` 没有 `-a dsh` 这一项,写了会报 `Invalid agents: dsh`。给 dsh 装用 `-a universal`。`universal` 是 `skills` 的一个安装项,它只把文件放进公用目录 `~/.agents/skills/vibe-eval/`。dsh 读这个目录。

只用 dsh:

```bash
npx -y skills add Ant-Intelligence/public-skills --skill vibe-eval -g -a universal
```

同时用 Pi 和 dsh:

```bash
npx -y skills add Ant-Intelligence/public-skills --skill vibe-eval -g -a pi -a universal
```

- `-a pi` 放到 `~/.pi/agent/skills/vibe-eval/`,Pi 读这里。
- `-a universal` 放到 `~/.agents/skills/vibe-eval/`,dsh 读这里。

装完重启助手。

## 更新、查看、卸载

```bash
npx -y github:Ant-Intelligence/public-skills   # 更新到仓里的最新版(推荐的装法)
npx -y skills update vibe-eval -g   # 用 skills 装的,用它更新
npx -y skills list -g               # 看装了哪些
npx -y skills remove vibe-eval -g   # 卸载
```

## 从 0.4.4 升级

旧版 0.4.4 用 Python。1.0.0 起改用 Node.js,不再需要 Python。直接跑上面的安装命令,新版会替换旧版的文件。

旧版报告的分数和新版不能直接比较。两版的检测项和打分规则不同。

1.0.0 的报告和 1.0.1 的报告也不能直接比较。1.0.1 修了取证,判定时看到的证据不一样。装过 1.0.0 的,跑 `npx -y skills update vibe-eval -g` 更新,再重新评一次。

## 装好之后怎么用

在助手里说「用 vibe-eval 评一下」。Claude Code 里也可以输入 `/vibe-eval`。

主流程四步:找到当前项目的全部会话 → 取证 → 判定 → 出报告。助手和项目都由引擎自己认,用户不用选。判定由助手在对话里完成,引擎不调模型。

**全自动。** 说一句「评一下」或输入 `/vibe-eval` 就行,中间不会问你问题:不问用哪家助手、不问读不读文档、不问要不要上云。报告直接写出来。要评的项目就是你在哪个工作区里激活的 skill。

一个项目常有好几个会话,也可能在几家助手里都开过。默认把这个项目在十家里的会话全部评,不是只评一个。没有对话内容的会话不算;续接旧会话时原样复制出来的会话,去掉重复记录后没有新的回复,也不算。

报告写到 `./vibe-eval-reports/`,有 `.md` 与 `.html` 两份。HTML 带证据抽屉,能看到每个域的判分依据。

## 环境自检

```bash
node ~/.claude/skills/vibe-eval/bin/vibe-eval.js doctor
```

路径换成你的助手的落点。需要 Node.js 18 或更高。

## 安全

- 默认不联网,报告只放本地,不会再问你要不要上传。你自己说要分享链接,才会解释上传那条命令。
- 上传的是整份报告。报告里有会话的摘录片段。上传前引擎会把用户目录路径和邮箱换成占位符,发现疑似密钥就拒绝上传。
- 传输走 http 明文,不加密。敏感项目选「仅本地」。
- 引擎只读会话记录,从不修改它们。

## 离线安装

```bash
# 有网的机器上
git clone https://github.com/Ant-Intelligence/public-skills.git
# 把 public-skills 目录拷到目标机器,然后在目标机器上
npx -y skills add ./public-skills --skill vibe-eval -g
```

目标机器上的 `npx` 也要能取到 `skills` 这个包。完全断网时,直接把 `public-skills/skills/vibe-eval/` 整个目录拷到上面表里的落点。

## 数据源

可以读十家助手的会话记录。默认把**当前项目在十家里的全部会话**合成一份一起评,用户不用选。

| 助手 | `--agent` 值 | 记录在哪 |
|---|---|---|
| Claude Code | `claude-code` | `~/.claude/projects/`,环境变量 `CLAUDE_CONFIG_DIR` 可改 |
| Kimi Code | `kimi-code` | `~/.kimi-code/`,环境变量 `KIMI_CODE_HOME` 可改 |
| Pi | `pi` | `~/.pi/agent/sessions/`,环境变量 `PI_CODING_AGENT_DIR` 可改 |
| DeepSeek harness | `dsh` | `~/.dsh/`,环境变量 `DSH_HOME` 可改 |
| CodeBuddy | `codebuddy` | `~/.codebuddy/`,环境变量 `CODEBUDDY_CONFIG_DIR` 可改 |
| Trae | `trae` | `~/.trae/cli/sessions/`,环境变量 `TRAE_HOME` 可改 |
| Trae 国内版 | `trae-cn` | 命令行版:`~/.trae-cn/cli/sessions/`,环境变量 `TRAE_CN_HOME` 可改。编辑器版:`%APPDATA%\Trae CN\ModularData\ai-agent\database.db`,环境变量 `TRAE_CN_DB` 可改;加密时引擎自动找密钥,不用问用户(见下文) |
| Qoder | `qoder` | `~/.qoder/`、`~/.qoder-cn/` |
| Codex | `codex` | `~/.codex/sessions/`,环境变量 `CODEX_HOME` 可改 |
| Cursor | `cursor` | 编辑器本地库 `state.vscdb`,Windows 在 `%APPDATA%\Cursor\User\globalStorage\`,环境变量 `CURSOR_STATE_DB` 可改 |

**一个会话算不算这个项目**:看会话开头记下的项目目录。它和给出的目录相同才算,不分大小写。在子目录里开的会话不算,名字相近的目录也不算。

**只想评一家**:命令后面加 `--agent <id>`。不加就是十家一起评。给的是某家记录目录底下的文件或目录时,引擎按路径认出是哪家,只读那一家。

Claude Code 的多账号用逗号分隔。Windows 上 Claude Code 的记录在 `%USERPROFILE%\.claude\projects\`。WSL 读 Windows 侧用 `CLAUDE_CONFIG_DIR=/mnt/c/Users/<用户名>/.claude`。

**想先看看会评什么,跑 `current`:**

```bash
node ~/.claude/skills/vibe-eval/bin/vibe-eval.js current
```

它到十家的记录里找出当前项目的全部会话。输出像这样:

```
项目 /home/alice/shop
会话 15 个,全部评:Pi 12 个 · Codex(试用) 3 个
正在用的助手 Pi(按环境变量认出)
项目文档 4 份,取证时一起读;不想读就加 --no-docs
下一步 evidence "/home/alice/shop"
```

想评别的项目,跑 `coll-list`。它把十家的项目都列出来。同一个项目目录在几家都有记录时只列一行,写各家的会话数,下面写好了评它的命令。

**两份报告要比分数,先看「记录来源」是否相同。** 只读一家的报告和读了几家的报告不能直接比。

**Trae、Trae 国内版、Codex 与 Cursor 的记录格式还没对着真实记录核对过。** 两个 Trae、Codex 和 Cursor 的读取器按各自程序的字段名写,本机没有这四家的真实记录可核对。报告里这四家后面标「试用」,报告里也会写明这一点。拿到真实记录核对之前,别拿这四家的分数定级。

**Trae 国内版编辑器(IDE)的会话在本地一个库里。** 路径是 `%APPDATA%\Trae CN\ModularData\ai-agent\database.db`,可以用环境变量 `TRAE_CN_DB` 指到别处。库可能加密,也可能没加密:

1. 没加密:照常跑 `current` 或 `evidence`,不需要密钥。
2. 加密:引擎自己找密钥,你不用动手。它按顺序试三处:环境变量 `TRAE_CN_DB_KEY`、环境变量 `TRAE_CN_DB_KEY_FILE` 指向的文件、本机 skill 安装目录里存过的密钥。三处都没有,就在 Windows 上到 Trae 国内版编辑器的进程内存里找。找到的密钥先试开库,开得开才存,存进本机 skill 安装目录。
3. 自动找没成功:提示里会写清是哪种原因,按它处理。
   - 「没有找到 Trae 国内版的进程」:编辑器没开,打开它再把命令重跑一次。
   - 「没找到能打开这个库的密钥」:编辑器开着但库没解锁,关掉编辑器再打开,然后重跑一次。
   - 「自动找密钥的脚本没有跑起来」或「自动找密钥的脚本报错」:这台机器上自动找跑不起来,重跑没用,直接走第 4 步手工给一次。

   还不行,自己开终端跑下面这条,让它再自动找一次。路径换成你那个助手的落点。
   ```bash
   node ~/.claude/skills/vibe-eval/bin/vibe-eval.js trae-cn-key --auto
   ```
4. 公司规定不让读进程内存:设环境变量 `TRAE_CN_NO_AUTO_KEY=1` 关掉自动找,再手工给一次。跑 `trae-cn-key` 按提示输入,或把密钥从标准输入送进去:`trae-cn-key --stdin < 密钥文件`。
5. 想让助手先核对再评,让它跑 `db-check <项目目录>`。它只读,不评分,只打印库路径、能不能读、表名、项目是否匹配、目标会话的用户/助手消息条数。不打印正文,也不打印密钥。

**`trae-cn-key.json` 是明文文件,里面就是库密钥。** 它在 skill 安装目录下,skill 装在用户级就存用户级,装在项目级就存项目级。只放在本机,不写进报告,也不上传。别把它拷到别处,别提交进仓库。

**什么时候要再给一次。** 引擎每次先用存的密钥试开库。打不开(例如编辑器换过密钥)就再自动找一次;自动找也不行,才需要手工给一次,给了会覆盖旧的。也可以直接用环境变量 `TRAE_CN_DB_KEY`,或把密钥写进文件、把文件路径写进 `TRAE_CN_DB_KEY_FILE`;配了环境变量就用环境变量。

本 skill 以只读方式打开原库,不解密整库、不导出明文副本,明文只在内存里用。自动找只在 Windows 上做,只读 Trae 国内版编辑器进程自己的内存,找到的密钥先试开库再存。库打不开,`db-check` 和评分都会说「检测到本地库,但未能读取」,不会说成「没有会话」。

2026-12-08 在一台真实的 Windows 机器上核对过:自动找密钥成功,`db-check` 读到了库里的 62 张表、匹配上项目、数出 4 个会话共 78 条消息。整份评分流程还没在这台机器上跑完,所以编辑器版这条路径仍标「试用」。

**DeepSeek harness 的插件 `dsh-session-log-deepseek` 会把会话记录上传到 DeepSeek。** 那是 dsh 自己的行为,和本 skill 无关。本 skill 只读本地文件。

版本 1.1.17 · 口径 14 · 量表 v2
