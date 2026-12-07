# 发布计划：war story（中文 + 英文两份正文）

> 正文只有两份：`docs/war-story.md`（中文）、`docs/war-story.en.md`（英文）。这里只放**每个平台的元数据与状态**，不复制正文。
> 最后更新：2026-11-26

## 语言策略

| 平台 | 受众 | 语言 |
|---|---|---|
| GitHub | 国际 | **英文优先**（`README.md` 英文，`README.zh-CN.md` 中文） |
| dev.to | 国际 | 英文 |
| 掘金 / 知乎 / V2EX / SegmentFault / 博客园 / 即刻 | 中文 | 中文 |

## 已发布清单（全部链接）

| # | 渠道 | 语言 | 内容 | 链接 | 日期 |
|---|---|---|---|---|---|
| 1 | 掘金 | 中文 | war story | https://juejin.cn/post/7711934164547141659 | 2026-11-25 |
| 2 | CSDN | 中文 | war story | https://blog.csdn.net/WillCheah/article/details/171375930 | 2026-11-25 |
| 3 | dev.to | 英文 | war story | https://dev.to/willcheah/0-fail-12-contradictions-how-my-agent-memory-system-lied-to-me-on0 | 2026-11-25 |
| 4 | dev.to | 英文 | 安全文章 | https://dev.to/willcheah/your-agents-memory-is-an-attack-surface-1fi7 | 2026-11-26 |
| 5 | LinkedIn | 英文 | 安全文章（动态） | 个人动态页可见，平台不暴露稳定 post URL | 2026-11-26 |
| 6 | r/LLMDevs | 英文 | 安全文章（Link post, flair Resource） | https://old.reddit.com/r/LLMDevs/comments/1y5ncu9/agent_memory_as_an_attack_surface_poisoned_facts/ | 2026-11-26 |
| 7 | dev.to | 英文 | 10 分钟演示 | https://dev.to/willcheah/a-10-minute-demo-break-an-ai-agents-handoff-on-purpose-33i3 | 2026-11-26 |
| 8 | CSDN | 中文 | 安全文章 | https://blog.csdn.net/WillCheah/article/details/171523055 | 2026-11-28 |
| 9 | 掘金 | 中文 | 10 分钟演示 | https://juejin.cn/post/7712966444408995874 | 2026-11-28 |
| 10 | CSDN | 中文 | 10 分钟演示 | https://blog.csdn.net/WillCheah/article/details/171526305 | 2026-11-28 |

**待审**：先知（安全文章，`待审核`）· 安全客（安全文章，`待审核`）。
**已备好未发**：CSDN 安全文章（等上面任一过审，按转载 + 首发声明，见 §7.4）。
**放弃**：V2EX（邀请码）· SegmentFault（无发帖权限）· 博客园（需审核）· FreeBuf（405）· r/netsec（规则 9 禁 AI 生成内容）· Hacker News（注册关闭）。

## 留言维护

**每天开工先跑一遍（全手动，不设自动任务）：**

0b. **CSDN 安全文章** — https://blog.csdn.net/WillCheah/article/details/171523055 底部评论区；掘金版已过审（`7712783067996291112`），评论区一并看。
0c. **中文演示** — 掘金 https://juejin.cn/post/7712966444408995874 、CSDN https://blog.csdn.net/WillCheah/article/details/171526305 的评论区。
1. **dev.to × 3** — 数字涨了再去看内容，只回没回过的：

```bash
curl -s "https://dev.to/api/comments?a_id=5114702" | jq length   # war story
curl -s "https://dev.to/api/comments?a_id=5119922" | jq length   # 安全文章
curl -s "https://dev.to/api/comments?a_id=5124228" | jq length   # 10 分钟演示
```
> `jq length` 只数**根评论**，嵌套回复会漏。要数全部节点：
> `curl -s "https://dev.to/api/comments?a_id=<id>" | jq '[.. | .id_code? // empty] | length'`
> 2026-11-26 就是这样漏掉了 salparvez 的一条二级回复（`3mh7k`）。
> **回帖**：公开 API 的 `/api/comments` 是 404，站点用的是 `POST /comments`（表单，`authenticity_token` 取自回复表单）；`comment[parent_id]` 要页面 DOM 里的数字 `data-comment-id`（`3no63` → `1791559`），不是 `id_code`。
> 同账号还有第 4 篇 dev.to（`5172883`，shiftgate 主题），其评论记在 shiftgate 仓库，不在本项目的维护范围。

2. **Reddit** — `old.reddit.com/r/LLMDevs/comments/1y5ncu9/`（JSON 接口对本环境 403，只能开页面）。
3. **掘金** — `juejin.cn/post/7711934164547141659` 底部评论区（当前 0）。
4. **CSDN** — `blog.csdn.net/WillCheah/article/details/171375930` 底部（当前 0 评论 / 289 阅读），顺带看阅读增长。
5. **LinkedIn** — 通知角标，有评论会进通知。
6. **待审渠道** — 只剩安全客 `anquanke.com/contribute/manager`（先知已由用户撤稿，条目移除）。若过审：文章已在 CSDN/掘金，只能按转载处理或撤稿（HANDOFF §4 第 1 条）。
7. **GitHub** — Discussion #1（免费评估申请）、PR `#36`、PR `#151`；有申请就排进 `publish/assessment-offer.md` 的前三个名额。
7. **收尾** — 回复后把回复 id 与要点记进 `PROJECT.md` 的 `#result-external-signal`，再提交。

**回复纪律**：只回技术问题；承认错误要具体；不得使用已被复审推翻的说法（门禁那次是"诊断 + 提交后检查再推送"，不是"新增 FAIL 门禁"）；不接单、不报价。

## 状态总表

| 平台 | 状态 | 语言 | 链接 / 阻塞原因 |
|---|---|---|---|
| 掘金 | ✅ 已发布 | 中文 | https://juejin.cn/post/7711934164547141659 |
| dev.to | ✅ 已发布 | 英文 | https://dev.to/willcheah/0-fail-12-contradictions-how-my-agent-memory-system-lied-to-me-on0 |
| 知乎 | ⛔ 交给用户 | 中文 | 草稿与登录态均已丢失；内容随时可从 `publish/war-story.zhihu.md` 重建。用户自行处理 |
| V2EX | ⛔ 不可发 | 中文 | 注册需邀请码；无码 |
| SegmentFault | ⛔ 放弃 | 中文 | 新号（声望 0）无发文章权限；已换 CSDN |
| CSDN | ✅ 已发布 | 中文 | https://blog.csdn.net/WillCheah/article/details/171375930 |
| 博客园 | ⛔ 放弃 | 中文 | 未开通博客，开通需个人信息 + 审核；已换 CSDN |
| 即刻 | ⛔ 未登录 | 中文 | 需 App 扫码 |
| 安全客（安全文章） | 🟡 待审核 | 中文 | 已提交 2026-11-26 08:12:48；CSDN/掘金均已先发，若过审只能按转载处理或撤稿 |
| CSDN（安全文章） | ✅ 已发布 | 中文 | https://blog.csdn.net/WillCheah/article/details/171523055 （2026-11-28，标签 `网络安全`，2 篇总数、无重复） |
| 掘金（安全文章） | ✅ 已发布 | 中文 | https://juejin.cn/post/7712783067996291112 （2026-11-28 过审上线，0 评论，CTA 渲染） |
| 掘金（演示） | ✅ 已发布 | 中文 | https://juejin.cn/post/7712966444408995874 （`status 1`，0 阅读） |
| CSDN（演示） | ✅ 已发布 | 中文 | https://blog.csdn.net/WillCheah/article/details/171526305 ；`全部(3) / 已发布(3) / 草稿箱(0)`（旧导入草稿已于 2026-11-28 删除） |
| LinkedIn（英文） | ✅ 已发布 | 英文 | 个人动态页可见（LinkedIn 不暴露稳定 post URL）；文案见 §7.3 |
| r/LLMDevs（英文） | ✅ 已发布 | 英文 | https://old.reddit.com/r/LLMDevs/comments/1y5ncu9/agent_memory_as_an_attack_surface_poisoned_facts/ （flair `Resource`，附作者披露评论） |
| FreeBuf | ⛔ 放弃 | 中文 | 用户自己的浏览器也返回 405，WAF 拦截；不去绕 |

## 素材（全部已公开）

| 用途 | 链接 |
|---|---|
| 仓库（主 CTA） | https://github.com/cheah505-cyber/agent-handoff-protocol |
| 文章中文版 | https://github.com/cheah505-cyber/agent-handoff-protocol/blob/master/docs/war-story.md |
| 文章英文版 | https://github.com/cheah505-cyber/agent-handoff-protocol/blob/master/docs/war-story.en.md |
| 清单中文版 | https://github.com/cheah505-cyber/agent-handoff-protocol/blob/master/docs/memory-security-checklist.md |
| 清单英文版 | https://github.com/cheah505-cyber/agent-handoff-protocol/blob/master/docs/memory-security-checklist.en.md |

## 可直接粘贴/导入的文件（派生自 `docs/war-story.md`）

| 文件 | 用途 |
|---|---|
| [`publish/war-story.zhihu.md`](../publish/war-story.zhihu.md) | 知乎「导入文档 MD/Doc」用；已去掉开头 H1（标题单独填）、链接改绝对地址、补 CTA |
| [`publish/war-story.zhihu.html`](../publish/war-story.zhihu.html) | 备用：浏览器打开 → Ctrl+A → Ctrl+C → 粘进富文本编辑器 |
| [`publish/war-story.zhihu.flat.md`](../publish/war-story.zhihu.flat.md) | **表格拍平成列表**的版本（4 张表 → 列表），给"预览里表格没了"的情况用 |
| [`publish/war-story.zhihu.flat.html`](../publish/war-story.zhihu.flat.html) | 同上的 HTML 版 |

这两个文件是**派生快照**，唯一来源仍是 `docs/war-story.md`。生成规则（改正文后要重新做一遍）：

1. 去掉开头的 `# 标题` 行（知乎标题是独立字段）；
2. `(memory-security-checklist.md)` → 清单的 GitHub 绝对地址；
3. 在 `**清单免费**` 前插入「仓库 / 清单」两行 CTA；
4. 再用一个 markdown→HTML 转换器生成 `.html`（转换器是发布时的临时工具，不在本仓库内）。

---

## 1. 掘金 ✅

https://juejin.cn/post/7711934164547141659

- 分类：人工智能；标签：`AI编程`。**掘金一篇文章最多一个标签**，所以 `Agent`、`GitHub` 补不上——这是平台上限，不是没做完。
- 摘要、原创、所有人可见、审核正常

## 2. dev.to ✅

https://dev.to/willcheah/0-fail-12-contradictions-how-my-agent-memory-system-lied-to-me-on0

- 标签 `devtools` `ai` `llm` `agents`；description 98 字符；canonical 指向仓库
- 账号用户名已设为 `willcheah`（原为空，dev.to 会用账号 id 当 URL 前缀）

## 3. 知乎 ⛔（交给用户）

**草稿已丢、登录态已失效。** 内容随时可重建，步骤如下（用户自行执行）：

> **关键前提**：知乎编辑器是 Draft.js，**表格可能渲染不出来**（粘贴或导入都可能把表格拍平成文字）。所以给了两个版本：先用**带表格**的 `publish/war-story.zhihu.md`，发布前点「预览」确认表格还在；**如果表格没了，改用** `publish/war-story.zhihu.flat.md`（表格已改写成列表）。

- 编辑地址：`https://zhuanlan.zhihu.com/write?edit=2108971189200855862`
- 标题、正文（7853 字，13 个小标题、4 张表、4 段代码）已就位
- **创作声明：包含 AI 辅助创作 作者对内容负责**（AI 内容必须标注，别去掉）
- **文章话题：人工智能 / AI / 程序员**（知乎上限 3 个，已满）
- 语言字段留"未选择"（选填，知乎按内容推断）
- 点"发布"后如果弹出安全验证，手动过一下即可
- **另需删除一篇坏稿**：`https://zhuanlan.zhihu.com/p/2108969541657163196`（第一次发布时正文只存下最后一段，删掉）
- **发布后核对两件事**：正文里能搜到「19 个负向夹具」，并且旧稿 2108969541657163196 已删（知乎一个账号可以有多篇，删错了看不出来）

## 4. V2EX ⛔

- 注册现在只走 OAuth（Google/GitHub/Twitter/Solana），2024-06 之后的新号**必须邀请码激活**
- 合法获取途径：老用户邀请码（免费，每人每年 2–3 个）/ 持有 10,000 V2EX Coin（≈$50，Solana 代币）/ 第三方倒卖（¥80+，社区抵制）
- 没有邀请码就不发；不绕过

## 5. CSDN（替换博客园 / SegmentFault）

**为什么换**：博客园要填个人信息并等审核才能开通博客；SegmentFault 新号声望 0 没有发文章权限。两者都不是技术问题，也不该绕。

| 字段 | 值 |
|---|---|
| 登录 | `https://passport.csdn.net/login`（微信扫码 / 手机号验证码） |
| Markdown 编辑器 | `https://editor.csdn.net/md/` |
| 文章 | https://blog.csdn.net/WillCheah/article/details/171375930 （`171375400` 是导入时被新建的旧稿，已删） |
| 标题 | `0 FAIL，12 处矛盾：我的 Agent 记忆系统是如何骗了我的` |
| 正文 | 导入 `publish/war-story.zhihu.md`（编辑器有 `#import-markdown-file-input`；导入会用文件名覆盖标题，**导入后要重填标题**） |
| 文章类型 | 原创 |
| 分类专栏 | 新号没有专栏，发布时若要求填写，先建一个（如「AI 工程 / Agent 治理」） |
| 文章标签 | 实际发的是 `开源`、`人工智能`、`软件工程`。自定义标签要博客等级 ≥3，只能从 autocomplete 里选已有标签；`fill` + 点建议项才生效，直接按 Enter 会报「博客等级不满足三级」 |
| 摘要 | `门禁 12 条全绿、0 FAIL，零上下文冷读仍找出 12 处矛盾——骗我的不是模型，是验证层。附 13 项 Agent 记忆安全评估清单。` |

**踩坑：`saveArticle` 返回 `code 400 博主不存在`** —— 新号必须先访问一次自己的博客页（`https://blog.csdn.net/<UserName>`）把博主档案建出来，否则保存/发布都会被拒。用户名从 cookie `UserName` 读。

`文章备份到 GitCode` 那个勾选默认是关的，发布前确认别打开（会自动建 GitCode 账号）。

**即刻**：本轮不做。

---

## 6. 平台机制备忘（踩过的坑）

- **掘金**：编辑器真实路由是 `/editor/drafts/new?v=2`，`/creator/post` 会弹回首页。
- **掘金**：改**已发布**文章要打开它的**关联草稿** id（`article_info.draft_id`），不是文章 id；用文章 id 打开 `/editor/drafts/<article_id>` 会新建一个空草稿。
- **CSDN**：改已发布文章走「导入 Markdown」会**新建一篇**（文章 id 变了），旧稿必须删；发布后一定要核对 id，否则留下两篇同文。
- **CSDN**：标签靠下拉建议项，点推荐列表里的 `<li>` 不会进状态（和 dev.to 一样）；没进状态就会触发 CSDN 自动打标签（本次自动打成了 `arcgis`）。
- **知乎**：编辑器是 Draft.js。`execCommand("insertHTML")` 会让 DOM 与 Draft 内部状态脱节，**发布后正文只留下最后一段**；必须用 `paste` 事件带 `clipboardData`（`text/html`）才能正确写入块结构。
- **知乎**：发布接口会对自动化环境返回 `code 2015`，这一步只能人工完成。
- **dev.to**：标签是 autocomplete，必须点下拉建议项；改 description 用 `PUT /api/articles/:id`，body 包成 `{article:{...}}` 并带 `x-csrf-token`。
- **Cloudflare + Electron**：V2EX 全站对 OpenCode 内置浏览器（Electron）下发无限循环验证，同一 IP 用 `curl` 正常 200。反自动化验证不绕。

## 7. 发完之后

1. 把实际文章 URL 写回 `HANDOFF.md` §6。
2. 第一条外部信号（star / issue / 评论 / 问清单）记进 `PROJECT.md`。
3. 全部发完后开 `AHP-CONTENT-002`：安全圈文章《Agent 的记忆是攻击面》，审查者 `deepseek/deepseek-flash`。

## 9. 勘误：已发布版本里的过期数字

war story 发布时（v0.1.0）是 22 个测试 / 15 个负向夹具，**当时准确**。之后 `SECRETS` 增加 `docs/` 扫描，现在是 27 / 19。文章自称"每个数字都能在仓库里找到出处"，附录又写「`22 个测试` → `npm test`」，读者今天跑 `npm test` 得到 27，引用就复现不了。

| 平台 | 状态 |
|---|---|
| dev.to | ✅ 已改（2026-11-25，`edited_at` 10:56:52Z）——加了 v0.1.0 快照限定 + 现为 27/19 |
| 掘金 | ✅ 已改（2026-11-25）——仍是同一篇 `7711934164547141659`，5 处全中，标签仍只有 `AI编程` |
| CSDN | ✅ 已改（2026-11-25）——**注意**：走"导入 Markdown"改已发布文章会**新建一篇**（旧 `171375400` → 新 `171375930`），旧稿必须删掉；而且当时点的标签没生效，CSDN 自动打了个 `arcgis`，这次改成 `开源/人工智能/软件工程` |

**改法（三处，只加限定词，不重写）**：

1. `整套东西 22 个测试：…` → `整套东西发布时（v0.1.0）是 22 个测试：…。现在是 27 个测试、19 个负向夹具——数字变了，方法没变。`
2. `这条规矩的代价是我要多写 22 个测试；` → `这条规矩的代价是我要多写负向测试（v0.1.0 时 15 个，现在 19 个）；`
3. 代码块注释 `# 22 个测试，其中一半是负向夹具` → `# v0.1.0 时 22 个测试；现在 27 个`
4. 附录 `| 22 个测试 | npm test |` → `| 22 个测试（v0.1.0 快照；现为 27，其中 19 个负向夹具） | npm test |`

除测试数外，文章其余数字（12 条门禁、21 天阈值、20 天夹具、10 个改动、13 项清单）均未变，不需要改。

## 7.1 安全文章（Agent 的记忆是攻击面）

正文源：`docs/agent-memory-attack-surface.md`（未发布，可继续改）。发布包：

| 文件 | 用途 |
|---|---|
| `publish/agent-memory-attack-surface.md` | 首选正文（Markdown 编辑器导入/粘贴），相对链接已改 GitHub 绝对地址 |
| `publish/agent-memory-attack-surface.html` | 备用（富文本粘贴），裸 URL 已转成可点链接 |
| `publish/agent-memory-attack-surface.meta.md` | 标题/摘要/分类/标签 + 逐站步骤 + 发布顺序 |

**渠道现状（2026-11-28）：** 先知**未过审**，用户已删除投稿；安全客仍 `待审核`；CSDN **已发布**（https://blog.csdn.net/WillCheah/article/details/171523055），没有写首发行；掘金已提交但 `status 0`（审核中，id `7712783067996291112`）。CSDN 先发是用户 2026-11-28 的决定：不再等首发。

各站实测（2026-11-26）：

- 先知：已提交，**待审核**（`xz.aliyun.com/account/articles`）。过审前它不算"已发布"。
- FreeBuf：本环境与**用户自己的浏览器**都返回 405（WAF），放弃，不绕。
- 安全客：已登录；在线投稿 `https://www.anquanke.com/contribute/new`。字段实测：标题 / 文章分类（`knowledge` 安全知识）/ 标签（英文逗号分隔）/ 手机号（**required**，稿费发放）/ 联系方式（QQ/微信/邮箱）/ 封面（layui 上传，落到 `api.anquanke.com/data/v1/file/pic_blob`）/ 编辑器（`0` = Markdown，Editor.md + CodeMirror；`1` = 普通文本）。正文可用 `.CodeMirror` 实例的 `setValue()` 直接写入，比粘贴稳；预览里 3 张表与 8 个二级标题都正常。草稿保存接口 `/data/v1/draft/save`，返回「保存成功」，但草稿箱计数不刷新，别以计数判断是否存住。

## 7.2 英语渠道（FreeBuf 的替代）

前提：**正文要英文版** `docs/agent-memory-attack-surface.en.md`（尚未写）。中文正文投英文社区不成立，别机翻直贴。

| 渠道 | 门槛 | 受众匹配 | 成本 | 备注 |
|---|---|---|---|---|
| dev.to | 无审核，已有账号 `willcheah` | 开发者 / AI 工具 | 低 | **首选**，当天可发；标签 `security` `ai` `agents` |
| LinkedIn | 无审核，走你自己的网络 | 企业安全 / 决策者 | 低 | 同日发；可精简到 800 词 + 仓库链接 |
| Hacker News | 无审核，靠投票，方差极大 | 全球技术社区 | 中 | 陈述式标题，**不写 Show HN**；只发一次。2026-11-26：**注册关闭**（`Sorry, account creation disabled`），无老账号则不可用 |
| r/netsec | ⛔ **规则 9：No AI-generated posts** | 安全从业者，最对口 | — | 本篇由 AI 起草、人工审阅，按字面不合规；**不投**。另见 `§7.2.2` |
| Medium / Hashnode / Substack | 无审核，无自然流量 | 你的订阅者 | 低 | 只做镜像，canonical 指回 dev.to |
| Help Net Security / Dark Reading / CSO / InfoQ | 需 pitch，编辑决定 | 行业信誉 | 高 | 只挑一家 pitch；被接受才写定制版 |
| arXiv (cs.CR) | 需 endorsement + 学术格式 | 研究 / 引用 | 高 | 不建议：这是工程复盘，不是论文 |

**顺序**：dev.to（当天）→ LinkedIn（当天）→ 隔 2–3 天发**一个**社区（HN 或 r/netsec 二选一）→ 只对 Help Net Security 做一次 pitch。第一波反馈决定要不要加投，别同时铺开。

### 7.2.1 r/netsec：不投（2026-11-26）

规则原文（`reddit.com/r/netsec` sidebar）：

1. Always link to the original source.
2. Titles should provide context.
3. Check the new queue for duplicates.
4. Commercial advertisement is discouraged.
5. Don't create unnecessary conflict.
6. No prohibited content or sources.
7. No low-quality or political posts.
8. No tool posts.
9. **No AI-generated posts.**

第 9 条直接排除这篇：正文由 AI 起草、人工审阅与修订。投递即违规，且与项目「每条声明可追溯」的原则冲突——藏起来发比不发更糟。提交包已作废（标题、链接、flair 曾备好，不再使用）。

### 7.2.4 Help Net Security（已发 2026-11-26，等回复；草稿 `publish/hns-pitch.md`，提纲 `publish/hns-outline.md`）

编辑部渠道里只挑这一家。草稿约 190 词，含：一句话定位、为什么现在、四个攻击类 + 三种验证层失效 + 一条无法建夹具的边界、独占承诺、篇幅与时程、**AI 辅助起草的披露**。需要填三项：姓名、身份/公司、邮箱（邮箱不要提交进本仓库）。地址已核对：`press@helpnetsecurity.com`。**2026-11-26 已发出**（主题 "Pitch: agent memory is an attack surface — a defensive write-up"）。

**2026-11-26 结果：未审即拒。** 回信原文：`Because this email was flagged as AI-generated, it won't be reviewed by an editor.` 这不是选题被否决，而是编辑部对 AI 生成稿件的政策——同一份稿改投 Dark Reading 会撞同一条规则。**不再投这份 pitch，也不在 2026-12-10 催问；`publish/hns-outline.md` 留作以后自己写稿的提纲。** 如仍要走编辑渠道，只能由用户本人用自己的话另写一封，并如实说明 AI 参与程度：不隐藏、不为绕过检测改词。

### 7.2.3 r/LLMDevs（规则已核，提交待验证码）

规则（`reddit.com/r/LLMDevs` sidebar，2026-11-26）：1 尊重、2 披露提问/调研目的、3 准确、4 与 LLM/NLP 相关、5 **非商业性自我推广**（分享而非营利）、6 禁低质/spam、7 **必须给来源**、8 无 NSFW、9 守 Reddit 规则、10 禁伪装广告。**没有 AI 内容禁令**，且这篇有仓库出处、MIT、免费清单，符合 5 与 7。

| 项 | 值 |
|---|---|
| 版块 | `r/LLMDevs`（Link post） |
| 标题 | `Agent memory as an attack surface: poisoned facts, stale decisions, and checks that fail open` |
| 链接 | https://dev.to/willcheah/your-agents-memory-is-an-attack-surface-1fi7 |

状态：✅ **已发布** https://old.reddit.com/r/LLMDevs/comments/1y5ncu9/agent_memory_as_an_attack_surface_poisoned_facts/ （2026-11-26；flair `Resource`；未被移除；作者披露评论已挂）。

### 7.2.2 替代：Hacker News

HN 没有 AI 内容禁令，技术受众与这篇的口味一致。提交要求：

- 账号：`news.ycombinator.com`（未登录则无法代发）。
- 标题：`Agent memory as an attack surface`（HN 偏好朴素标题，不堆冒号；不加 "my/how I"）。
- URL：https://dev.to/willcheah/your-agents-memory-is-an-attack-surface-1fi7
- 只发一次；发完不刷票、不请人 upvote（会被 shadowban）。
- 自我推广比例：HN 容忍少量，前提是账号平时有真实参与。

若还想投 Reddit，先逐条读完目标 sub 的规则（r/cybersecurity、r/LLMDevs 各自不同），**尤其查有没有同类 AI 条款**。

**风险**：HN 与 r/netsec 对自我推广敏感。文章已具备给足细节的条件（四类失败形态、可查出处、13 项清单），标题里不要出现产品名，正文不要以 CTA 开头。

### 7.3 英语版状态（2026-11-26）

| 项 | 值 |
|---|---|
| 正文 | `docs/agent-memory-attack-surface.en.md` → dev.to 用 `publish/agent-memory-attack-surface.en.md`（链接绝对化 + CTA） |
| 标题 | `Your agent's memory is an attack surface` |
| 摘要 | `A poisoned memory line breaks no type system and trips no lint; it just makes the next agent do the wrong thing. Four memory attacks, three ways the verifier fails open, and the boundary where no fixture can exist.` |
| 标签 | `security` `ai` `agents` `devtools` |
| canonical | `https://github.com/cheah505-cyber/agent-handoff-protocol/blob/master/docs/agent-memory-attack-surface.en.md` |
| dev.to | ✅ 已发布并按复审修正 https://dev.to/willcheah/your-agents-memory-is-an-attack-surface-1fi7（id `5119922`；正文 14773 字符；页面核对 3 表 / 8 个 h2 / 2303 词；description 已换成「Code review can't see the Markdown…」版） |
| LinkedIn | ✅ 已发布（2026-11-26，1072 字符，个人动态页可查） |

**发布方式（可复用）**：dev.to 内部接口 `POST /api/articles`，body `{article:{title, body_markdown, tags, canonical_url, description, published}}`，带 `x-csrf-token`（取自页面 `meta[name=csrf-token]`）+ `credentials:"include"`，返回 201 与 id；再 `PUT /api/articles/<id>` 传 `{article:{published:true}}` 发布。正文 14.5 KB，直接从 raw.githubusercontent 取，免去粘贴。

**LinkedIn 文案**（发 post，不建 article；链接放正文首条评论或正文末尾均可）：

> Your agent's memory is an attack surface — and most reviews still only look at code.
>
> Four failure shapes I keep seeing, none of them in the code: a low-privilege writer plants "the prod DB is read-only" and the next session believes it; a decision is reversed but the old conclusion stays in the memory file; instruction-shaped text arrives through auto-injected memory and reaches the action layer unread; two sessions edit the same handoff and the loser is "what we are doing and why".
>
> The part that matters more is the verifier. A gate that skips when the worktree is dirty is not a check, it is a claim wearing a check's name. Mine did that, and reported green.
>
> And there is a boundary no tool crosses: record integrity is testable — hash the words at consent, mutate one character, the check must turn red. Quote truth is not: no second copy, no fixture. Mark it "attested, not verified" and never let it print green.
>
> Write-up, defensive only, no exploit steps: https://dev.to/willcheah/your-agents-memory-is-an-attack-surface-1fi7
>
> #AISecurity #AgenticAI #AppSec #LLM

### 7.4 CSDN（已于 2026-11-28 发布）

正文：`publish/agent-memory-attack-surface.md`（修正后版本）。**已于 2026-11-28 发布**：https://blog.csdn.net/WillCheah/article/details/171523055 （先知未过审、安全客未回，用户决定不再等首发）。

**实测结果**：导入用文件名当标题成功；自定义标签在博客等级 <3 时被拒（`博客等级不满足三级，无法创建自定义标签`），只能选推荐标签，本篇用 `网络安全`；摘要 74 字；原创 / 全部可见；管理列表 `全部(2) / 已发布(2)`，没有产生第二篇；正文没有加 `本文首发于` 行。

操作要点（2026-11-26 实测）：

- 编辑器 `https://editor.csdn.net/md/` 已登录（`UserName=WillCheah`）；`#import-markdown-file-input` 存在，标题输入框存在。
- **导入用文件名当标题**：把 File 的 `name` 设成 `Agent 的记忆是攻击面：投毒、过期事实与假绿门禁.md`，标题就自动正确；否则导入后手动重填（导入会覆盖标题）。
- 标签和摘要在点「发布文章」之后的弹窗里；标签必须点 autocomplete 建议项，直接回车报「博客等级不满足三级」。
- 摘要用 `publish/agent-memory-attack-surface.meta.md` 里的短摘要（≤100 字）。
- 「文章备份到 GitCode」保持关闭。
- 发布后核对：文章 id 是新的、管理列表里只有这一篇（不是两篇）、正文搜「假绿门禁」确认没被截断。

## 8. 红线

- 不出现客户名、生产 URL、内部数据、本机路径。
- 不承诺"装上就不会漂移"、不写"自动挖洞"；不绕过任何平台的人机验证。
- 评论区只回技术问题，不接单、不报价。
