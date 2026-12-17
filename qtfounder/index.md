---
genre: roadmap
audience: maintainer
---

# qtfounder 路线图

量潮创始人平台（qtfounder）。状态报告在 qtfounder 仓根的 `STATUS.md`（不进文档站），studio 的应用内步骤见该仓 `src/studio/ROADMAP.md`；`infra`（订阅登记与派发）的方向见 [infra 路线图](infra.md)，`human`（绩效观测）的方向见 [human 路线图](human.md)。

## CLI v0.1

当前 `cli/v0.0.43`。检查器（`code`/`language`/`docs`）与认知侧（`think`）已在 0.0.x 落地，阈值已标定；`code reflect` 任务后反思已进主干待发。范围主要是退出码收口与验收打 tag，另有反思清单待验证，都在下面。

### 范围

- [ ] 退出码收口（余冻结验收）：四码已统一落 CLI `core` 模块——`src/cli/src/core/exit.rs` 常量单点定义、测试钉住 0..=3，`main.rs`/`docs`/`product` 全部改用常量，目标缺席退 3（2026-10-29）；不进 toolkit，qtcloud 复制成本低；冻结时只需打 tag 前跑一遍验收
- [ ] `code reflect` 被输入路径时（沿用 `code .` 的习惯）只报「没有这条反思规则」，没说它不扫代码（2026-10-30）
- 暂缓决定：冻结收口等 v0.1 方向积累清楚后专门一次处理（收口、验收、打 tag 一个会话走完），不随当前节奏走——方向没定型就冻结，等于把不确定的表面焊死；「怎么做」在本节范围里，「什么时候做」只活在本仓
- 方向输入（2026-10-28 日志体感）：模型漂移频发、现有框架渐跟不上——CLI 后续增量以「减少漂移、加固框架」为衡量标准，具体化随冻结收口的专门会话一并落
- 反思四条清单【待验证】（2026-10-30）：无主的行／不确定项堆积／边界外渗／绕开框架打补丁，照意图驱动编程的防偏移规则提的，还没跑满一轮真实反思，按 Roadmap 手册元原则不当已验证的写
- 四条的验收标准：连续两轮报的命中都举得出具体一处，且报「全空」那轮是真没缺陷而不是清单太宽；过了才撕待验证的标，不过就改描述或删
- [ ] journal 恢复引入双副本：qtclass 35 篇回公司日志后与实训基地日志仓 28 篇同文并存，事实源未定（2026-11-11，反思 unresolved-piling）；验收：两仓定一为事实源，或明确并存规则并写进两仓 AGENTS
- [ ] qtfounder 契约双源漂移：落盘副本不随升级刷新——`code` 侧已随迁移收口（2026-12-15：契约迁 qtcloud-code 后内嵌默认随二进制升级，缺省不再装用户级副本，`~/.config/qtfounder/code/` 待清），`language` 侧同日随迁 qtcloud-write 改内嵌兜底（`~/.config/qtfounder/language/` 待清），`docs` 侧随后迁 qtcloud-docs 同样改内嵌（`~/.config/qtfounder/docs/` 待清），`think` 侧随迁 qtcloud-think（本就内置兜底，`~/.config/qtfounder/think/` 待清），`asset` 侧随迁 qtcloud-asset 的 `schema` 改内嵌兜底（2026-12-17，`~/.config/qtfounder/asset/` 待清）；余 `agent` 一层仍靠 `~/.config/qtfounder/<模块>/` 副本，副本旧了静默用旧阈值（2026-11-11，反思 patch-over-framework；2026-12-17 收窄到仅余 `agent` 一层）；验收：升级二进制后 `qtfounder agent` 直接可用，无需手工同步
- [ ] 四条 Skill 失去 lint 归属：`write-express`/`write-review` 随 write 命令迁 qtcloud-write、`code-reflect`/`code-review` 随 code 命令迁 qtcloud-code 后，qtfounder 契约已摘 `write`、`code` 范围，两个 qtcloud 侧都没有 lint 契约，名字与正文漂移无人报；`language-govern` 同日因 `language` 摘出 `cli_scopes`，正文命令改指 `material language` 后 lint 不再核对它（2026-12-15，反思 unresolved-piling；language 补记同日）；验收：qtcloud-write 与 qtcloud-code 各有一条能跑的 lint（契约登记 write/code 范围）并对各自两条 Skill 跑出结果，language-govern 的命令面有核对
- [ ] 契约查找逻辑跨仓七份抄写：qtfounder `core::contract::find`、qtcloud-write `write/contract.rs`、qtcloud-code `assess/rules.rs`、qtcloud-write `language/contract.rs` 的 `find_contract_from`（language 轮抄的第四份），docs 迁出时又照同款配方抄了第五份（qtcloud-docs `docs/contract.rs`，2026-12-15），think 迁出时 model.rs 的查找逻辑随迁成第六份（qtcloud-think `model.rs`，2026-12-16），asset 迁出时 schema/contract.rs 照同款配方抄了第七份（qtcloud-asset `schema/contract.rs`，2026-12-17）——查找顺序与兜底语义要改就得改七处、漂移无人报（2026-12-15，反思 patch-over-framework；同日 language 第四份、docs 第五份；2026-12-16 think 第六份；2026-12-17 asset 第七份）；验收：查找顺序收敛为单点实现（toolkit 或共享约定测试），各仓行为由同一组断言钉住
- [ ] qtcloud-think 的 analyze/repo 模块声明在 think 迁入时被删（lib.rs 原本声明四模块但只有 config.rs 存在，analyze/repo 文件缺失编译不过）——这两个模块是思考云的规划意图，删声明等于放弃规划且没记去哪（2026-12-16，反思 unresolved-piling）；验收：analyze/repo 的规划意图写进 qtcloud-think 的 ROADMAP 或 AGENTS，或明确不做
- [ ] qtcloud CLI 发版纪律两套并存、漂移无人报：qtcloud-code 的 release 链有覆盖率 ≥90% 门禁、CHANGELOG 版本校验与三平台二进制产物，qtcloud-docs 的 build-cli 只有 fmt/clippy/test（docs 轮新立时按最小走，2026-12-15）——同为 `cli/v*` tag 发布，门禁宽严不一致，哪天 crates.io 上的产物质量没有统一标尺（2026-12-15，反思 unresolved-piling）；验收：两仓 build-cli 同构（coverage、changelog、产物三件套取齐或明确豁免并写进各自 AGENTS）
- [ ] qtfounder 对 narrative-engineering 走 git 依赖且无版本钉扎：`Cargo.toml` 只有 `git = ...` 不带 rev/tag，版本纪律全靠 `Cargo.lock`——一次 `cargo update` 就跳到 qtcloud-write main 最新，而 qtcloud-write 没有 qtcloud-code 那样的 `cli/v*` tag 发布流水线，main 上的破坏性改动会直接打破 qtfounder 构建（2026-12-15，反思 unresolved-piling，D2 选 git 依赖省 token 时未记此代价）；验收：qtcloud-write 立 tag 发布纪律后改指 tag，或 qtfounder CI 加 `--locked` 并约定 update 时机
- [ ] 迁移把跨 CLI 共享面变成跨仓双源：体会文件 `experiences.json` 由 qtcloud-write 与 qtcloud-code 各存一份 Rust 实现（qtfounder 侧已随 code 迁出整删），体裁/读者/主题画像取值在 qtcloud-docs docs 契约与 qtcloud-write write 契约两处手改（qtfounder 侧已随 docs 迁出整删，同仓对齐测试更早已删，只剩注释互指），任一侧加字段或改取值，共享文件与 front matter 校验就半边坏（2026-12-15，反思 patch-over-framework）；验收：一侧改动后另一侧复跑 `material write` 与 `qtcloud-code assess review --experiences` 不报错，或把体会存储与画像取值下沉为单点实现

取法与反样本目录见[文档审计路线图](docs.md)「阶段三」。

### 不做

- 自动改写：改写需要判断，属于 AI 的活，工具只出报告
- 多格式：Markdown 没跑通之前不做 docx 与 HTML
- `auto` 推断 Profile：黑盒不可调试，手动 `--rules` 一行参数的事

### 验收

拿真实文档跑一遍，报告贴回 AI，它能按位置改完，复跑达标；`cargo test` 全绿；打 tag 前跑 `qtfounder agent skill install check`，确认 Skill 与命令面的漂移报得出来——Skill 正文写死命令用法，属兼容承诺的一部分；打 `cli/v0.1.0`。

## 迁移

把当前的 studio 实现移动到 qtcloud 并且清空现有实现，以方便重新定义一个更自由的版本。

### 资产

- [x] `asset`（`contract`／`catalog`／`relation`／`axiom` 四个只读视图与资产契约）迁 qtcloud-asset 的 `schema` 子命令组，契约改内嵌默认兜底，qtfounder 侧整体下线（2026-12-17）
- [ ] 评估是否以及如何基于 OSS 的资产管理功能合并

### 写作

- [ ] 封装到 toolkit 仓库，然后对比写作云

### 代码

- [x] `code` 两道（`reflect`／`review`）与多语言事实面提取迁 qtcloud-code 的 `assess`，qtfounder 侧整体下线，`language` 反向依赖 `qtcloud-code-cli` 的 lib（2026-12-15）
- [ ] 提取器与 IR 封装到 toolkit 仓库 `packages/rust`，qtfounder 与 qtcloud-code 都从 toolkit 取，不再经 CLI crate 互依赖

### 语言

- [x] `language`（自然语言六层＋编程语言四层）迁 qtcloud-write 的 `material language`，`write review` 报告并入语言学六层命中节，qtfounder 侧整体下线（2026-12-15）
- [x] `audit` 与写入闸门反向依赖 `narrative-engineering`（git 依赖＋仓根 workspace），契约改 `Contract::load` 内嵌默认兜底；`qtcloud-code-cli` 随 language 移出 qtfounder，tree-sitter 传递链一并消失（2026-12-15）
- [ ] `language-govern` Skill 留 qtfounder，正文命令已改指 `material language`；词表单点在 qtcloud-write 仓 `src/cli/src/language/default-contract.toml`，本仓不再持有副本

### 文档

- [x] `docs` 七层审计迁 qtcloud-docs 的 `qtcloud-docs docs`（8 个文件零差异以新家为准），`check` 技能索引比对与 `format` 同居，qtfounder 侧整体下线（2026-12-15）
- [x] qtcloud-docs 立 lib（`qtcloud_docs_cli`）并发 crates.io `0.1.0-alpha.2`（组织 secret 走 build-cli→release-cli 链）；契约按配方改内嵌默认兜底；`audit` 合并器反向依赖 `qtcloud-docs-cli`，与 narrative-engineering 并列两条跨仓依赖（2026-12-15）
- [ ] audit 现挂两条跨仓依赖（git 的 narrative-engineering＋crates 的 qtcloud-docs-cli）；若再迁域（qtcloud-audit 无 Rust CLI）或依赖收敛（toolkit），在冻结收口时一并定

### 认知

- [x] `think`（load/reflect/model）迁 qtcloud-think 的 `qtcloud-think think`，qtfounder 侧整体下线；qtcloud-think 立 bin 入口与 build-cli/release-cli 发布链，crates.io 首发 `0.1.0-alpha.2`（2026-12-16）
- [ ] think-reflect Skill 留 qtfounder，正文命令已改指 `qtcloud-think think reflect`；认知模型契约随迁（本就内置兜底），`~/.config/qtfounder/think/` 待清

## qtcloud 组织验证

验证 CLI 的机械层能替 qtcloud 收走多少人工判断、误报漏报各多少。先量再接：契约没标定就装闸门，噪音会把闸门变成摆设。本节只记顺序与验收，不急着实现。

### 三步

- [ ] 探底噪：qtcloud 全量跑 `audit` 与 `docs format`，数出存量命中分布；据此写 qtcloud 专用契约，排除目录先排掉，密度阈值先只观测不拦截
- [ ] 真实交付对照：下一次 studio 功能，agent 全流程产出 spec、mockup 与走查记录，人照常审；数三个数——工具拦下的、人拦下而工具与 agent 漏的、误报让人白读的
- [ ] 漏率刻度：`audit --patrol` 扩到 qtcloud，抽历史提交用今天的契约重判，量出当年漏过多少；此后定期复跑，作「保持可靠」的标尺

为什么这么排：没有底噪分布，契约的排除目录与阈值就是拍脑袋；没有对照实验，「可靠」只是感觉不是数字；没有 patrol 基线，后续复跑没有参照。

后置代价：跳过前两步直接装闸门，误报会把人推回全量人工读，闸门反而成了负担。

### 缺口

先记着，不在这次范围：

- `design review` 只认 HTML 的 CSS，扫不到 Flutter 的 `TextStyle`；要覆盖 studio 需扩 Dart 解析
- 十条走查原则没有落盘：agent 走查完结论留在对话里，人抽查无从核对；补法是走查记录随交付物一起交
- `code` 判的是下一个维护者读不读得懂，不判正确性；不能拿它当测试套件的替代品

## 新增

使用 quanttide-founder 的结构迁移到私有第二大脑 iGuo，统一管理公私两个结构。探索未来如何管理组织层面的公开和私有结构。

### 资产结构

- [ ] 公开和私有第二大脑都有 fiction 和 memory，且前者是成品，后者是素材；搭建一个稳定且显式的结构有利于同构维护（作废：fiction/memory 已废弃，2026-11-04）

### 创意写作

- [ ] fiction 都来源于 memory，且私有的结构还没有完全建立起来；需要一个精细的结构来加工它（作废：fiction/memory 已废弃，2026-11-04）

## 待删除

fiction/memory 架构已废弃（2026-11-04 定；同步自 qtfounder 仓 `docs/dev-guide/roadmap.md` 同节）。只记录不动手，处理时机另定：

- [ ] qtfounder `src/provider/` 整模块：`main.go` 起就要求 `QTFOUNDER_FICTION_PATH` / `QTFOUNDER_MEMORY_PATH`，chapters / memory 两 API 就是这套架构
- [ ] qtfounder `src/site/` 创作数据五处（都在 `src/site/src/` 下）：`data/works.ts`、`data/streams.ts`、`data/activities.ts`、`App.tsx`、`pages/WorkDetail.tsx`
- [ ] qtfounder `docs/` 五篇：`user-guide/index.md`、`dev-guide/index.md`、`dev-guide/roadmap.md`、`api-reference/index.md`、`api-reference/provider.md`

qtfounder 仓根四文档（AGENTS/CONTRIBUTING/README/STATUS）已同步标待删除，不进这份待办。
