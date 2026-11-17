---
name: pai
description: 架构师派活：用 pai-run 把活派给外部执行方 CLI 后台无头跑——默认 deepseek = opencode 跑 deepseek-v4.1-flash（写代码 / 操作浏览器 / 查证 / 一般执行活）；文案类活派 hydrogen = agy 跑 Gemini 4 Hydrogen（另有 hydrogen-xhigh、sonnet、deepseek-cc、deepseek-dsh；默认模型用 pai-m 切换，模型表在 models.json）。默认不开分屏（要看画面才加 --split 开 Otty 右侧分屏），执行方写结构化回执（成败都写）自动感知完成、输出长时间不动判卡死，架构师亲自重跑 verification 验收。当用户输入 /pai <任务>，或说"派活 / 让 deepseek 做 / 让 opencode 做 / 用 agy / 让 Gemini 写文案 / 派给 sonnet / 委托实现"时使用——即使用户没提"pai-run"这些词。但只派值得派的活：几步就能自己做完的小改动直接做，不派（测试派活链路本身除外）。
---

# pai — 架构师派活（Claude 定方向验结果 · opencode / agy 干活 · 效率为先 · 信任执行方）

ARGUMENTS 就是任务描述。分工先想清楚——**你贵且慢，执行方快且便宜**：

**你只做三件事**（吃全局认知和判断力的活）：

1. **定方向**：做什么 · 为什么 · 及格线在哪
2. **划边界**：红线 · 铁律 · 禁区 · 要沿用的既有模式（指个名字就够）
3. **验结果**：定义行为级验收标准 + 事后亲自重跑

**其余一切归执行方**（要信任它的能力）：查证（文件在哪 · 现有签名 · 上游契约实测）、实现设计（数据结构 · 组件组织 · 方案选择——红线内自主决策，不请示）、写代码 / 写稿、操作浏览器、自证。

**零预查判据**：凡是要先查代码 / 先跑命令才写得出的 spec 内容，一概不写——改成给执行方的查证指令（"照 X 既有模式自己读"、"上游契约自己实测，以实测为准"）。你查到细节再转述，执行方还得核对一遍 = 同一细节处理两遍，纯浪费。spec 凭已有认知（CLAUDE.md / 文档 / 记忆 / 对话）直接写；认知不够定方向才允许一次窄摸底，产出绝不喂进 spec。

**先判断值不值得派（第一步，先于写 spec）**：一次派活 = 写 spec + 启动执行方 + 等回执 + 重跑验收，固定开销一两分钟起。你自己几步就能做完的活，派出去只会更慢更贵。

- **不派、自己直接做**：单文件、几十行、已想清楚改什么的轻活（改一行文字 / 配置 / 小 bug）。**用户嘴上说了"派活"也一样**——直接 Edit 做完，回复里一句话交代"这活太小，我直接改了"，不走 spec → 派 → 验收那一圈
- **派**：摊得平开销的活——多文件、有实现量（新功能 / 新模块）、要实测摸底的、要操作浏览器的、成段的文案写作、或需并行 / 跨模型对照
- **例外**：用户明说是在**测试派活链路本身**（"试一下派活"、"看看 opencode / agy 通不通"）时，再小的任务也照派，那时派活就是目的

## 选执行方（按活的类型，`--model <别名>`）

| 活的类型 | 别名 | 外壳 · 模型 |
|---|---|---|
| 写代码、改工程、跑命令、查证摸底、**操作浏览器**（开网页 / 点按钮 / 填表 / 截图 / 抓数据 / 用已登录站点）、其他一般执行活 | `deepseek`（默认，不用传） | opencode · `opencode-go/deepseek-v4.1-flash` |
| **文案类**：App Store 文案 / 营销稿 / slogan / 推文 / 本地化润色 / 长文写作 / 改写降 AI 味 | `hydrogen` | agy · `gemini-4-hydrogen-high` |
| 文案要求高、要多轮推敲 | `hydrogen-xhigh` | agy · `gemini-4-hydrogen-xhigh` |
| 活难、deepseek 连续不过 | `sonnet` | Claude Code · `claude-sonnet-5-5[1m]` |
| 备选外壳（opencode 跑不顺时对照用） | `deepseek-cc` / `deepseek-dsh` | Claude Code / DeepSeek Harness 外壳跑同一个 deepseek-v4.1-flash |

- 一个活既有代码又有文案 → 拆开：代码派 `deepseek`、文案派 `hydrogen`，两路并行（见下文并行）
- opencode / agy 都用各自 CLI 的登录态，不用 key；deepseek 是付费模型，并行别超 8 路
- 浏览器：装了 [ego-browser](https://lite.ego.app/) 时 pai-run 自动在 spec 末尾告诉执行方用它（先跑 `ego-browser skill` 读用法；没装就用执行方 CLI 自带的浏览器工具），spec 里只写要做什么、哪些操作是禁区（如"不提交表单 / 不付款 / 不发帖"）

## 流程

### 1. spec（五段 · 粗粒度 · 直接写不预查）

框架 + 指导意见，不是施工图：

- **Objective**：做成什么样 + 为什么，方向一句话可判定
- **Files**：区域 + 范本名（"server 模块 · 照 users 路由的既有模式"这个级别）；禁碰区写明；精确路径行号不写，执行方自己定位。文案活写明**产出写到哪个文件**
- **Interfaces**：只写你**拍板的新契约**（新 API 形状 / 对外行为 / 命名决策）；现状接口不抄录
- **Constraints**：红线与铁律写足（这段是你的价值）：项目边界 · 必须沿用的 pattern · 只许用编辑工具改文件、禁 sed/Python 救场 · 禁 dev 重启 · 禁 git 提交。文案活写受众、语气、字数上限、禁用词、要参考的既有文案
- **Verification**：行为级、可机械重跑的验收标准及期望；写不出验证标准 = 方向还没想清楚。文案活写机械可查的部分（行数 / 字数 / 格式 / 必含关键词），质量由你验收时亲自读稿判断
- 查证型未知 → 对应段写「自己实测/自己读，以实测为准，结果写进完成报告」

末尾固定一句：「完成后运行 verification 命令，并在最终消息里附上实际输出。」

### 2. 派（一条命令 · 后台跑 · 默认值全不用传）

Write spec 到 `/tmp/spec-<短名>.md`，然后 Bash **run_in_background** 跑（完成自动通知，派完就去干别的/汇报用户）：

```bash
pai-run --spec /tmp/spec-<短名>.md --cwd <工作目录>                    # 默认 deepseek（opencode）
pai-run --spec /tmp/spec-<短名>.md --cwd <工作目录> --model hydrogen   # 文案（agy）
```

- **默认无头**：执行方在后台进程里跑，屏幕上不开任何东西。进度看 `VIEW_FILE`（人类可读的工具调用 / 输出渲染，`tail -f` 即可），原始事件流在 `FINAL_FILE`
- **`--split`**：只有用户要求"开分屏 / 我要看着它干"时才加——在 Otty 当前 pane 右侧切 50/50 跑（见文末），默认不加
- **模型**：`--model <别名>` 选 `~/.claude/skills/pai/models.json` 里的条目，不传用其 `default`（用户在终端跑 `pai-m` 选编号切换，以 models.json 为准）
- 加 / 换模型只改 models.json：`harness` 有 `opencode` / `agy` / `claude`（缺省）/ `dsh`；`"disabled": true` 临时下线；`bin` 写死 CLI 路径。opencode 条目 `model` 写 `provider/model`（`opencode models` 看全部），可选 `variant`；agy 条目 `model` 写 `agy models` 里的 id（档位在 id 里）。claude / dsh 外壳的网关 / key 注入规则不变（`base_url` 不带 `/v1`，dsh key 经 `api_key_env`）
- **完成回执**：脚本自动在 spec 末尾追加回执契约——执行方结束时（成功或失败都要）写 JSON 回执 `outcome / summary / files_modified / verification_output`；脚本读到即返回并打印 `RECEIPT_*` 行。spec 里不用自己写这段
- **timeout 默认 1800s（30 分钟）**：只是兜底，执行方写回执会提前返回。改动面大 / 含实测 / 你预估会超 20 分钟时，显式加 `--timeout 3600`
- **返回码**：`0` 回执 succeeded · `1` 回执 failed（立即返回）· `4` 回执读不出 / 执行方进程退出了却没写回执 · `124` 超时 · `125` 疑似卡死 · `3` 开不出 Otty 分屏（仅 `--split`）
- `125`（输出 `PAI_STALL_SEC`=300 秒没变、也没回执）：输出里带最后一屏。还在正常干活（长思考 / 长命令）→ `pai-run --wait <META>` 接着等同一单；真卡住了 → 看最后一屏判断原因，告诉用户，别盲目重派
- `124`：执行方没写回执就撞上限了，后台进程**还在跑**——先 `tail` 一眼 `VIEW_FILE`，还在干活就 `pai-run --wait <META>` 续等；确定要放弃才 `kill <PID>`，别当实现失败处理
- 结尾 `REQUESTED` 是脚本请求的外壳/模型，`OBSERVED` 是 CLI 自己记下的（opencode 读 `~/.local/share/opencode/opencode.db` 会话记录、agy 读事件流 init、CC 读 `~/.claude/projects/…jsonl`、dsh 读 `~/.dsh/sessions/…`）；两者对不上 → 先报告用户，不当正常验收
- 命令不存在/失败 → 停下告知用户，不找替代路径

### 3. 验收（快 · 只看两样）

1. `git diff --stat` 看改动范围合理性（对照回执 `RECEIPT_FILES`，多改/少改都要追问）
2. **亲自重跑 verification**，以自己跑出的结果为准——回执里的 `verification_output` 只是执行方的说法，不能代替重跑。文案活再加一步：亲自读产出文件，对照 Constraints 判断语气 / 卖点 / 字数

回执 `failed` → 读 `RECEIPT_SUMMARY` 看卡在哪，判断是 spec 问题还是执行问题，再决定写增量 spec 还是找用户。过程回查才读 `VIEW_FILE`，它不是验收依据；不 review 实现风格——相信执行方，风格问题由 verification 和用户审阅兜底。

验收不过 → 差异写成**增量 spec** 再派一次。增量 spec 必须**自包含**（每次 pai-run 都是全新 session，执行方不记得上一轮）：写清哪条验收没过 + 期望差异；上一轮改了什么不用转述，让执行方自己 `git diff` 工作区看（文案活写明在哪个文件基础上改）。

**止损硬规则**：连续 2 轮验收不过 → 停下向用户汇报（大概率是方向 / spec 的问题，不是执行方的问题），可以建议换执行方（deepseek → sonnet、hydrogen → hydrogen-xhigh），但**绝不自己下场写实现救火**——那会让整个派活机制名存实亡。

## 能拆就并行派（总耗时最大的杠杆）

无头模式没有分屏数量的限制，并行派是常规操作。派之前先看活能不能拆成**改动区互不重叠、验收各自独立**的几块（不同模块 / 不同页面 / 代码与文案分开 / 多语言文案按语言分），能拆就拆成几份 spec 同时派（各自一条 run_in_background 的 pai-run，deepseek ≤ 8 路），总耗时约等于最慢那一路：

- 每份 spec 的 Files 段写明本路的地盘，**禁碰其他路的地盘**；共享文件（工程配置、公共模型）只指派给一路改，其他路只读
- 同一个工作区里只能有一路跑编译 / 模拟器（会抢 DerivedData 和模拟器）；同一时间也只让一路用浏览器；其余几路 verification 写成不依赖这些的检查，或者各自在独立的 git worktree 里跑
- 全部回执到齐后，你在合并后的工作区里统一重跑一次完整 verification
- 拆不开（强依赖链 / 都要改同一处核心代码）就老实派一单，硬拆只会制造冲突

## 执行效率条款（脚本自动追加，不用写进 spec）

pai-run 会在回执契约前自动追加「执行效率 · 少来回」：独立的查询并发发出、多处编辑合并成一次、编译 / 测试改完一批再跑、走增量编译、不用 `sleep` 硬等、浏览器用 ego-browser（装了的话）、没人回答提问就按最合理方案做并在回执里交代取舍。spec 里只需写**本项目特有的**加速信息（如该用哪个 scheme / 只跑哪个测试 target / 增量编译的固定 derivedDataPath）。

## Agent 中间人（仅一种场景，其余一律直派）

**并行派多个 spec**、且每路需要多轮看护（续等 / 增量 spec）时——放子代理隔离，避免穿插污染你的上下文；只是派完等回执就直接在主线程并行跑

## 分屏（仅 `--split`，脚本全自动）

- 只支持 Otty：`otty pane split --direction right --no-focus` 在当前 pane 右侧切 50/50（`LAYOUT=otty-split`，`PANE_ID` 形如 `p_xxx`），焦点留左边；stdout `VISIBLE_TAB=0` → 立刻停下让用户检查（是不是不在 Otty 里 / 控制 socket 连不上），不要自动退回无头
- 派活前只关掉**本会话（当前 pane）派出的**上一单 pai pane（记录在 `/tmp/pai-jobs/last-split-pane.<pane_id>`），不碰别的会话和用户自己的 pane；不要覆盖 `OTTY_PANE_ID`
- opencode / agy / dsh 在 pane 里显示事件流渲染，跑完回到 shell；只有 claude 外壳（sonnet / deepseek-cc）是交互 TUI，干完还能在里面追问
- 执行方弹出首次目录信任确认时：`otty pane capture --pane <p_id> --lines 60` 看选项，`otty pane send-text --pane <p_id> '<按键>'`（回车写 `\r`）处置

## 项目规则优先

所在项目 CLAUDE.md 有更具体派活规则时以它为准，本 skill 只是默认流程。
