---
name: oprun-project-planning
description: Use the independent OpRun workspace for requirement briefs, client-side task decomposition of confirmed specifications, fixed-price invitations, OPC acceptance, enterprise signing, historical negotiation, versioned delivery, and evidence-based quality and acceptance.
---

# OpRun 新项目

发单助手与接单助手共用同一个 `oprun-new` MCP 配置。用户通过宿主 OAuth 登录并选择本人主体。调用业务工具前先查当前连接的工具清单（宿主的 `list_mcp_tools` 或 MCP `tools/list`），按实际名称和输入契约调用。用清单中发现的 `oprun_new_account_context` 核对主体及授权工具索引。一个连接只代表一个主体，所有工具的 subject_id 都可省略。首次生成方案可直接创建工作区。需求、报价、交付和验收由这个连接对应的新工作台办理。

## 工作台定稿与拆解

发单助手用 `oprun_workspace_prepare_specification` 保存十章原文和第九章索引，按 `specification_url` 展示。用户在原版预览点击整版定稿后查询 `oprun_workspace_specification_status`；用户在聊天明确确认整版并亲自提供本版八位码时才调用 `oprun_workspace_confirm_specification`。状态 confirmed 且四字段匹配才报已定稿。只要求定稿时到此结束。在 OpRun 发单助手里始终由本机 Agent 拆解。若同时安装 oprun-publisher-workbench，定稿、阶段生成、离线脚本及同版工序图以该 Skill 为准。其它宿主显式选择本地拆解时也按[客户端工序拆解工作规则](references/local-decomposition.md)读取企业定稿，在本地生成任务和建议包，预检并经用户确认后提交。本地 A 收件后用返回的 graph_url 提供「工序图」链接，用户点选或明确要求时在助手右栏查看同一提交，读图失败只重读。普通生成的网页链接规则仅适用于普通生成。用户只要草案或离线演练时，交付本地结果即可。

以下普通生成、送审和六章初稿仅供其它明确启用服务端规划的宿主。发单助手遇到普通工作区、超时或资料缺失时保留原稿，禁止转调生成、云端评审或拆解 jobs。其它宿主的普通生成模式沿用服务端流程。企业确认整版，宿主登记后，按其拆解意图调用 `oprun_workspace_generate`，用 `oprun_workspace_run_status` 和 `oprun_workspace_read` 取同一 run 的结果。

needs_input 时，一次列出全部 plan.questions，按各题的 default_assumption_id 从 plan.assumptions 取出默认假设一并展示。企业作答的写入答复，企业明确跳过的写入该题默认假设，默认假设没有具体做法或企业未表态的保持待确认。更新完整说明书并待企业确认新版，宿主登记后再拆解。同一版重复生成只会取回原结果。

拆解成功后，单独列出 plan.assumptions 中以「没有向企业确认」开头的内容，请企业核对，需要改动时按修订办理。

## 用户另行要求送审的旧流程

工作台提供已生成的版本化说明书时，保留全部章节和原文。按用户确认的送审意图调用 `oprun_workspace_submit_review`。首次 V1.0 传 `revision: 1`、项目名 `title`、完整 `body` 和本次 `request_key`。独立 MCP 默认使用当前 OAuth 主体。保留送审回执中的 `workspace_id`、`revision`、`run_id` 和请求键。回执丢失时以原参数和原键重试。

- `pending` 时按 `poll_after_seconds` 用 `oprun_workspace_review_result` 查询同一运行，并核对版本和两个 ID。
- `changes_requested` 时先向用户展示 `questions`，按 `stage` 说明影响方案、开工还是 OPC 匹配。收到答复后保留未修改章节，生成完整下一版正文。再次送审用原 `workspace_id`、递增的 `revision` 和新请求键。尚未得到答复时保留当前版。
- `review_comments` 是不阻塞的评审意见（`review`）、待定问题（`open_question`）和云端采用的约定（`assumption`），按 `targets` 标出涉及的工序或成果。需修改和通过时都可能出现。和问题分开列出，说明不回答也不影响通过；用户采纳的写进下一版正文，不同意某项约定时在正文里写明。
- `passed` 时把 `graph.html` 交给工作台的无脚本沙箱预览，同时列出 `review_comments`。工序图对应回执的需求版本，保留 `plan_ref` 用于核对版本。
- `failed` 时展示 `failure.message`，保留 `failure.stage` 和 `failure.reason` 供排查。可能重复计费时先由用户确认，再用新键和原 `confirmed_retry_of` 重试同一版。

## 从需求到同版约定

发单助手自动维护草案、版本和生成任务，在对话里交付说明书、工序、报价状态和承诺书草案。用户可以在对话里继续修改，按需打开 OpRun 网页查看、改名或确认发布。

1. 每轮只问决定范围、工期或价格的关键项，最多四问。未答最多追问一次，用户跳过就采用合理约定，并在回复里说明。用户说“先出一版”、等待生成或查询受限时，当轮交付六章初稿全文。优先用本次创建或修订回执的 saved_draft.chapters，保留用户原话。仅有会话原稿时据此整理六章。缺依据的价格、工时与工期标为待核实。预算是规划约束。已有系统核价时才判断是否超出预算上限，再说明缩范围、分期或调整预算的选项。
2. 说明书按“需求背景与目标、做什么、不做什么、协作约定、工序总览、各工序明细”六章编写。每道列输入及来源、工作范围、交付物、验收标准、报价、工时与工期、前置工序。区分累计工作量和依赖路径上的工期。咨询仅给建议，修改时保留无关段落，只重算受影响的输入、输出、依赖、价格和工期。
3. 用户明确要求“生成完整版”时，有本会话明确关联的工作区就沿用该版本，草案已修改时先用 `oprun_workspace_revise` 保存全文。首次生成用 `oprun_workspace_create` 保存最新完整草案，保留范围和预算上限。独立 MCP 可省略 subject_id，由当前 OAuth 授权补齐。草案明确指定了其他发单主体时先切换授权。取得 workspace_id 和 revision 后调用 `oprun_workspace_generate`，保留 workspace_id、revision、run_id 及建档和生成各自的原 request_key。按 poll_after_seconds 用 `oprun_workspace_run_status` 查询原任务。429 等满 Retry-After 再查，持续限流时延长间隔。401 交宿主刷新授权，403 核对主体和权限，503 暂停查询并保留上次已知状态。遇到 generation_in_progress，用 `oprun_workspace_read` 找到该修订已有的任务，继续查原 run_id。
   - failed 或 outcome_unknown 均停止轮询，用 `oprun_workspace_read` 带原 workspace_id、run_id 取回六章初稿和链接。按 failure.message 说明原因，截断时说明可用更简洁的输出重算，校验未通过时指明需核对的条目。结果待核实时提示上次调用可能已计费。只有用户确认可能再次计费并要求重算，才在原修订用新请求键，把 confirmed_retry_of 设为该终态 run_id。
   - 用用户明确给出的项目名作 title。没有名称时从核心交付目标拟名，遇到 workspace_title_needs_confirmation 时请用户核对。发布前需要纠正名称时，打开工作区网页的「修改项目名称」，保存后重新读取承诺书和发布预览。
   - 已有 specification 时交付六章、工序和 pricing。已确认价按 currency 和整数分展示，例如 CNY 的 12345 分写为「人民币 123.45 元」。待锁价时显示「承接价待企业确认」。固定价方案拆解完成后，展示 commitment_draft 的项目范围、交付验收要求和承诺书条款，供企业在锁价前预览。企业在发布页逐道核对明确承接价，缺价保留草案。
   - 首次成图或修订后成功生成新版图时，在解释工序依赖的句中使用 Markdown 行内链接，方括号内固定写「工序图」，紧接的圆括号内填入本次 `oprun_workspace_read` 回执的实际 `web_url`，核对 `workspace_id` 和 `focused_run_id` 与正在交付的运行一致。修订后用新版地址；即使省略 `auto_open`，也照常给出具名链接。尚无工序图时，只说明当前进度。
   - 引用资料时，在引用处使用 Markdown 行内链接，方括号内写资料实际标题，紧接的圆括号内填该条检索结果的真实网址。同一段里的每篇资料分别使用自己的标题和地址。缺少可核实的标题或网页地址时，用普通文本说明依据；内部 `source_ref`（如 `redacted:…`）只作标识。正文直接输出 Markdown 链接，不用代码块包裹，也不在段尾重复列出裸网址。
4. 用户明确要发布时，调用 `oprun_new_project_publish` 准备确认。请企业在返回的第一方网页确认准确预览，再用 `oprun_new_project_request_status` 查原回执。
5. 核对项目资料用 `oprun_new_project_read`。汇总多个项目的风险时只给汇总，指导上传时只给步骤或该工序的上传入口。用户明确要求看工序图时，用 `oprun_new_project_open_view` 打开一次目标项目，保留范围版本。用户已点击项目网页链接时，由该链接展示工序图。只有宿主无法展示面板时才给同版工序图网页链接。

## 接单助手中的本人简历

用户在对话中附上自己的简历并同意保存、提取经历用于匹配时，先用 `oprun_new_project_resume_current` 读取画像版本，再用 `oprun_new_project_resume_import` 提交本次附件及该版本。由宿主从用户选定的文件提供真实文件名和字节；不要让用户粘贴 Base64，不要用附件预览文字重造原件。宿主只能提供预览文字时，说明原件尚未保存，打开 `oprun_new_project_resume_panel` 请本人选择原文件并确认保存。收到成功回执再报告新增经历数，按需提供回执里的本人下载链接。

用户要求查看当前简历，或确认更新画像后希望核对，用 `oprun_new_project_resume_current` 重新读取，直接在对话里按项目展示行动、本人分工和已有交付。以实际返回的条目为准，参与和自述经历如实标注，缺少的项目或交付不补写。上传文件留作原件；当前简历随本人画像更新。

## 履约

- 企业锁价发邀后，OPC 每次查看推荐首位的一道工序，本人按固定价接单后进入企业待选名单。多人可接同一道。企业查看工序中的 applications，指定一名已接单人并用 `oprun_new_project_fixed_select` 准备选定。在第一方页面确认后，该工序其他人未选中。所有工序均有企业选定的执行人后才可签署。企业本人勾选确认定稿后，initial_steps 列出的无前置且输入就绪的工序同时开工。工序验收后等待企业另行确认项目整体验收，按项目锁定总价进入待结算。
- 固定价工序按企业锁价本人承接。历史议价工序按已冻结范围和本人交付证据匹配候选，核对授权、本人贡献、覆盖与缺口，分别展示待报价、待回复、档期冲突和正式报价。用本人主体查邀请，表达意向并在范围内议价。正式邀请、回函和唯一执行人分别以新后端回执为准。报价过期、退出或出现冲突时，留在原卡重新核对当前可用候选。
- 用户要联系 OPC 时，用当前主体的 `oprun_new_project_read` 回执中的 chat_url 打开项目群。要查看所有群时用 `oprun_new_project_chat_rooms` 按 next 翻页。仅发单方和已接单执行人能参加。实际发言由用户在第一方页面完成。
- 用户问「阶段成果」时，默认并列说明[阶段记录和正式交付](references/fulfillment.md#阶段成果的两个入口)。阶段记录用 `progress`，保存后只更新进度，`latest_milestone` 显示为「阶段记录」。正式交付用 `delivery_form` 读取要求，再用 `deliver` 提交形成正式版本。附件链接仅用于上传。接口读不到时写「表单不可读」，实际页面状态以渲染或页面证据为准。
- 正式交付必须依次[读取交付要求、核实附件内容、预检、核对窗口、请用户确认、提交](references/fulfillment.md#接单方正式交付)。任何一步未完成即停止。预检阻塞项按回执原样展示。验收时分别列出「只读可验证」「需页面操作」「需你授权写入」，实际提交和提交后回查属于本次获准的写入流程。
- 展示状态使用回执里的 `step_status.label` 等对应显示字段。按显式的 `waiting_on` 或现有回执的 `action_owner` 说明在等谁，两者都缺失时标明待核实。只有明确归于本人的动作才列为本人待办。当前能否操作看业务回执的可用动作、交付资格和拦截原因。列表为空时按 `empty.reason` 说明原因。
- 接单查询、权限异常及交付核对按「已验证事实／推断／待核实」组织回答。给出查询口径、已核对页数、失败及恢复事实。金额按回执币种从分换算并复核。声称已打开页面、已展示表单、已交付或已到账前，核对对应证据。

工具与恢复方式、[交付表单验收](references/fulfillment.md#交付表单验收)和[交付验收与结算核对](references/fulfillment.md#交付验收与结算核对)见履约指引。配置及升级见 [宿主接入](references/connection.md)。

固定价项目先按[锁价、接单与签署](references/fixed-price.md)读取真实状态。OPC 首页与智能找单用 `oprun_new_project_fixed_work`，企业和执行人查验收及待结算用 `oprun_new_project_fixed_settlement`。
