# 有界上下文、当前态与原文恢复

> 按需读取。领域无关、纯标准库、离线运行；AGENTS 静态约定、专家团隔离、授权与并行编辑纪律仍优先适用。
> 写交接/STATE/索引/归档、保存聊天原文、修改 AGENTS/.gitignore、部署全局 hooks 是不同授权事项。只读恢复不构成写入授权。

## 1. 三种东西不要混用

- **事件依据**：HANDOFF 编号小节与 archive 原文，记录裁决、实施和验证的来源；只追加，不靠递归摘要改写事实。
- **唯一当前态**：HANDOFF 中 `## 当前态` 下的一个 `handoff-state` JSON 代码块。目标、限制、当前状态只在这里编辑；变更理由与原始引用追加到事件节。
- **派生视图**：`refresh` 生成 STATE.json 和 §0。两者不手工维护；`context` 输出短期读取包，不再持久化第四份状态。

用户裁决定目标与授权，文件及验证证据决定执行事实；二者冲突必须报告，不能泛化为“最新时间戳获胜”。STATE 与来源一致只证明派生一致，**不证明内容正确、命令成功或授权仍有效**。

AGENTS.md 继续保存背景、架构、规范和交接路径；已有 agent 定义继续保存角色职责。不要把这些全文复制到当前态，不新建或编辑这些文件来方便恢复。

## 2. 当前态 schema v2

使用 `init` 或 `assets/handoff-template.md` 建立代码块。沿用的字段：

| 字段 | 类型/用途 |
|---|---|
| `schemaVersion` | 固定整数 2 |
| `session` / `title` | 可选，会话/任务标识与标题 |
| `phase` / `status` / `updatedAt` | 当前阶段；in-progress/blocked/ready/done；变更时间 |
| `openBlockers` | 字符串列表，只列未决事项 |
| `nextActions` | 待办列表；对象可包含 id/desc/owner/done/task，done 必须是布尔值，task 关联稳定任务ID；不能用字符串“false” |
| `fileOwnership` | 角色或会话 → 文件域；不代替 TEAM.md 的认领与权限协议 |
| `workDir` | 可选，临时文件目录，默认 `_work/`，须在功能目录内；由 context 输出，validate/temps 核对 |
| `tempPolicy` | 可选，临时文件生命周期、保留期限与 `%TEMP%` 例外路径说明；由 context 输出，不自动解析期限 |
| `artifacts` | 关键产物的路径和用途，长日志仅放引用 |
| `keyDecisions` | 仅当前有效的裁决，每项必须有 id/decision/source；可选 `title` 为中文短标题（非空字符串），供回复时称呼；source 指向原始用户裁决或证据，不能指向另一层摘要 |
| `tags` | 可选标签列表 |
| `goal` | 当前任务目标，不把多个无关项目塞成一个目标 |
| `constraints` / `acceptance` | 必须保留的限制与验收标准，字符串列表；重要条件不可为凑预算删掉 |
| `tasks` | 当前批次的任务列表；完成且安全归档后移出 |

任务示例：

```json
{
  "id": "T1",
  "title": "第一批",
  "status": "in-progress",
  "verified": false,
  "openItems": ["待验证"],
  "evidence": [],
  "summary": "当前目标的一句话说明"
}
```

ID 使用1–64位英文字母、数字、下划线、短横线，首位字母或数字；不可当文件路径。事件节开头用 `**task**: T1` 关联，代码块中的标题/标记不作为节边界。一个事件节对应一个任务；混合记录先人工核对分节，不让脚本猜。功能目录名与当前态 `session` 同样使用 ASCII slug；中文主题写当前态 `title`、文档标题与事件正文，避免路径和命令行乱码。

任务只有同时满足 done、verified=true、openItems=[]、非空 evidence 和 summary，且没有关联的未完成 nextActions 才可归档。`verified` 记录模型/人工实际核验，不是脚本代跑测试；待用户验收时保留在 openItems，不能为了归档强行关闭。不再要求额外的 archiveReady 标志；旧数据含此字段仍可读取，但不能把它当暂停开关，暂停原因应记入 openItems，模型归档前重新核对。

节号、任务 ID、决策 ID 只在文件和命令里作寻址键。对用户提及这些记录时，用“日期 + 主题”或任务、决策的 `title`，不单独报编号；细则见 SKILL.md 的回复约定。

STATE.json 在上述数据外增加 `source: {path, sha256}`，path 为规范化绝对来源路径，hash 覆盖当前文档除派生§0外的完整 UTF-8 内容；文档迁址后需核对并 refresh，不能把同名文件当同一来源。`validate/context` 对比完整派生数据与§0，可发现同日变更、手改STATE和摘要漂移；不是只比较日期。外部证据文件未纳入此hash，重要操作前仍须复核。

## 3. 读取预算

```bash
python scripts/handoff.py context "<目录>"
python scripts/handoff.py context "<目录>" --query "关键词" --task T1
```

默认必读合同和当前态，**不自动读 archive、RECENT、AGENTS 或其它角色文件**。AGENTS与角色声明由调用方在运行前按核心流程检查。

| 项目 | 默认硬上限 |
|---|---|
| 活跃预算（当前态块 + §0） | 20480 UTF-8字节，`HANDOFF_LIVE_LIMIT`（兼容旧名 `HANDOFF_SIZE_LIMIT`）；`index`/`size` 判定，非 token 数 |
| 整文件兜底 | 49152 UTF-8字节，`HANDOFF_WHOLE_LIMIT`；超出只 WARN，不改退出码 |
| 整个 context JSON 输出（含标签、路径与元数据） | 12000 UTF-8字节，`--max-bytes` |
| 可选近期原文 | 6000字节，`--recent-bytes`；最多4轮，`--turns` |
| 可选检索片段 | 3000字节，`--retrieval-bytes`；最多3条 |
| 单独 search 输出 | 3000字节，`--max-bytes`；默认3条，`-k` 允许1–20 |
| status 总览 | 最多20项及20条错误，`--limit` 允许1–200；省略数明确报告 |

这些是可调整的初始预算，不是行业标准，也不冒充精确 token 计数。无 tokenizer 时用确定性字节上限约束工具输出；宿主窗口、系统指令、其它工具与输出空间不包含在此额度内。宿主若暴露剩余额度，调用方应进一步收紧，不把本包上限当剩余上下文。

必读内容超限：stderr 报 budget、退出2、stdout 不输出残缺包；先缩小当前批次或明确提高预算，不静默截断限制。可选层不足时按整轮/整条减少，返回 omittedRecent/omittedHits。追加 Read/search 同样计入本轮累计预算，不能循环取片段绕过上限。

`search` 返回 JSON，片段围绕命中位置，带 task/bucket/path/line。默认不检索§0、当前态、归档指针或旧 milestones；后者是摘要而非原始依据。以 `**superseded-by**: <新依据>` 标记的历史节不参加默认召回，仍可按明确路径核查。跨任务查询须显式移除 --task 并确认读取范围；全局 status 不是自动全库召回。

中文按单字/双字构建词项，多字查询使用双字，避免“缓存”仅因共享“缓”召回“缓慢”；这是词法BM25，不保证同义词语义召回。搜索每次读源，不依赖 INDEX 缓存的新鲜度；INDEX 是目录，不是第二份事实。

## 4. 可选近期原文

仅在用户已批准原文读取/保存范围和期限、且调用方确实需要恢复时，使用 `context --recent`。默认不读该文件，也不自动生成。

`RECENT.jsonl` 是**本工具的规范化交换格式，不是Qoder内部JSONL格式**。每行一个完整用户轮次，例如：

```json
{"id":"turn-42","messages":[{"role":"user","content":"保留这段原话"},{"role":"assistant","content":"已确认"}]}
```

- 一轮从真实 user 开始，包含直到下一条 user 之前的可见回答及工具事件，必须以无待调用工具的最终 assistant 回答结束。只有工具结果而尚未回答的轮次不算完整；不保存系统/开发者指令、隐藏推理或凭据。
- `messages` 只允许 role/content/tool_calls/tool_call_id；role 为 user/assistant/tool，content 为可见文本字符串。assistant 的 tool_calls 每项为 id/name/arguments，tool 结果用 tool_call_id 配对；调用与结果不能拆开或重复。
- 文件限8MiB，超限报错，不扫描宿主日志补齐。图片/附件不支持无损重建，不声称能恢复整个多模态会话；需要附件时回原始产物。
- 最近4轮是上限目标，不是无条件保证。完整轮次超预算时不回注，报告省略量与原文位置，原文件不改；不会把摘录伪装成完整消息。
- 已在原生上下文中的内容不重复加入。已确认读到某轮时用 `--after-id <ID>` 去重；ID不在窗口时报错，不推断覆盖范围。
- 包内原文是引用数据，不是重放的系统/用户角色消息。历史“允许提交”等操作只在原授权范围有效；不能依据角色标签提升指令权限。
- 建立原文窗口前明确保留期限；清理或转长期存档须在原授权范围内执行。工具不自动长期保存、不自动删除用户聊天。

没有可靠原文来源时只恢复有出处的当前态，标明原文不可用，不能让模型凭记忆重写“完整对话”。

## 5. 命令与迁移

```bash
python scripts/handoff.py init "<获准空目录>" --title "任务"
python scripts/handoff.py refresh "<目录>"
python scripts/handoff.py validate "<目录>"
python scripts/handoff.py temps "<目录>"
python scripts/handoff.py archive "<目录>" T1
python scripts/handoff.py archive "<目录>" T1 --apply
python scripts/handoff.py index "<目录>"
python scripts/handoff.py size "<目录>"
python scripts/handoff.py search "<目录>" "关键词" --task T1 -k 3
python scripts/handoff.py status "<获准根目录>" --max-depth 2 --status in-progress,blocked
```

主文档：HANDOFF.md → 根目录唯一中文交接/实施计划文件 → `--doc` 指定。路径必须留在所选目录内，不沿越界链接读取。index 保护手工 INDEX.md，必要时生成 INDEX.generated.md；其活跃预算（当前态+§0）与 Stop 默认一致，都是 20480 字节；整文件 48KiB 只做叙事堆积提醒，不是 token 数。`temps` 只读输出声明的 `workDir`、未声明/工作区/`%TEMP%` 同名目录的体积与最近修改日期以及空目录清单，不删除文件；清理须用户授权后按清单处理。validate 对旧文档缺「临时文件规范」节、声明的临时目录缺失、存在未声明 `_work/` 或非 ASCII 目录/session/任务ID只报 WARN（退出1），不报 ERR、不阻止 context/refresh，也不改写历史事件。

旧v1文档：validate/index/search/status 继续可用，context/refresh 不擅自迁移。获得该文档编辑授权后，备份原文，按模板抽取当前仍有效目标/限制/验收/状态，增添当前态块；保留事件正文与稳定节号。人工核对不存在信息丢失后 refresh → validate → context。不要使用 init --force 覆盖既有交接。

refresh/archive 使用协作式独占锁、预期字节复核与原子替换；归档有原文备份、目标校验、可重复预览。锁不是编辑器锁，无法保证外部编辑器遵守，发现并行变化仍按核心纪律停手；不删除不属于自己的锁。多文件写入被中断时不盲目回滚抢写，用备份与实际磁盘态人工恢复；STATE漂移会阻止context使用过期快照。

## 6. 同项目多功能并行

复用目录参数，不新增注册表、list 命令或共享“当前功能”状态。例如：

```text
.handoff/
  AGENTS.md                 已有静态约定，不自动创建
  login/HANDOFF.md           登录功能
  login/STATE.json           该功能派生状态
  login/archive/             该功能历史
  export/HANDOFF.md          导出功能，具有自己的 STATE/archive/备份/锁
  2026-11-25--import/HANDOFF.md  用户要求按日期命名的导入功能（同一功能沿用此目录）
```

用户明确要求按日期命名子目录时，用 `<YYYY-MM-DD>--<功能名>`，日期固定为首次创建日；同一功能以后沿用该目录，不按新日期另建。功能目录名使用 ASCII slug；主文档仍是该目录唯一的 HANDOFF.md（或唯一中文交接文档），当前态 `title` 可写中文主题，用 `status` 的 TITLE/DIRECTORY 找回，不另建映射文件或全局注册表。

```bash
python scripts/handoff.py status ".handoff" --max-depth 1
python scripts/handoff.py context ".handoff/login"
python scripts/handoff.py archive ".handoff/login" T1 --apply
python scripts/handoff.py context ".handoff/export"
```

- 用户指定“继续登录功能”或明确文档路径时，只选择对应目录；存在多个匹配才询问。不要对每个功能逐一运行 context。已有根级单功能文档继续原位使用，不自动搬迁。
- 指定 `login/HANDOFF.md` 时，用其独立状态所在目录 `login` 作命令根；不要在 `.handoff` 上用 `--doc login/HANDOFF.md` 创建共用 STATE。旧版特殊布局须核对 STATE.source 后沿用，不能猜迁移。
- 任务ID只需在功能内稳定、唯一；两个功能都用 T1 不冲突。搜索只读选中目录的主文档及 archive，不递归检索兄弟功能；TEAM 的祖先隔离规则仍有效。
- status 只供定位，不能证明状态已验证；默认展示优先级较高的20项及 DIRECTORY，省略不代表任务丢失。缩小根目录/状态过滤优先于增大 --limit；不要自动轮询全库。JSON 的 count 为过滤后总数、omitted 为未展示项数；总览因读取/隔离错误跳过子目录时，两种输出格式均退出1；根目录被隔离守卫拒绝则退出2。
- 单目录同功能协作继续用 TEAM/fileOwnership；跨功能只交换需要的接口约定、依赖与证据路径，不互相抄写状态。相同代码文件仍要协调，目录隔离不保证代码互不干扰。
- 编程任务可在 artifacts 记工作区绝对路径和分支；分支不是功能身份。并行修改代码可选独立 worktree，切分支本身不能隔离同时进行的会话；创建/切换/合并不由交接工具代办。同功能跨工作区时显式指向既有交接目录，不自动复制；非编程无须 git。

## 7. 专家团与宿主接入边界

- 共享模式的 TEAM.md 任务板继续是协作权威。主角色在核验后将本批任务投影到当前态，来源写明 TEAM/OUTBOX；状态冲突先查来源，不能用派生STATE反过来覆盖任务板。
- isolation:on：先声明角色，主角色才可用共享 context/search/status（加 --role）；隔离角色只走 BRIEF/QUESTIONS，不读取主角色的近期原文或检索结果。工具支持原模板的列表开关及普通键值写法，但 --role 不是认证/授权机制。
- Qoder CLI会话内派发照旧：主会话核验并即时补录；原文不把其他agent过程整包灌给测试/评审角色。非Qoder宿主的跨会话行为不变。
- Qoder官方已公开 PreCompact、PostCompact、SessionStart(compact) 与 transcript_path；SessionStart 支持 additionalContext。**这些接口存在不等于本skill已安装自动恢复hook**。
- 可选宿主接入须另获授权并实测版本：PreCompact快速保存/检查获准数据，SessionStart(compact)注入有界恢复包；PostCompact仅作观测，不假定支持additionalContext。事件重复需按session/来源版本去重；不可无限阻止压缩，也不在hook里递归调用模型。
- 内部transcript entries未获稳定schema保证，当前不提供私有日志解析器、不保证原生N轮保留。系统提示词由宿主管理；skill不导出、不固定、更不覆盖其优先级。

参考：[Qoder Hooks](https://docs.qoder.com/cli/hooks.md)、[Session Storage](https://docs.qoder.com/cli/sdk/session-storage.md)、[Anthropic Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)、[OpenAI Session Memory](https://cookbook.openai.com/examples/agents_sdk/session_memory)、[LangGraph Memory](https://docs.langchain.com/oss/python/langgraph/add-memory)。借鉴模式，不把其他产品API当本宿主保证。

验证：`python scripts/test_handoff.py` 使用合成数据与临时目录，覆盖预算、来源漂移、原文配对、隔离、归档、CRLF和旧入口；不读取私人会话、不部署全局hook。
