# 客户端工序拆解工作规则

从企业确认的说明书出发，交出一组可派工、可交接、可验收的任务。客户端确定工序和依赖、估算工时。每项 result.tasks 对应一道同名工序和一行承接价。v2 的 packages 字段保留为建议分组。服务端收件后，按回执的 `workflow_version` 提供对应的业务动作，见下文「预检、确认与回执」。

在 OpRun 发单助手内，由当前客户端 Agent 按随发单 Skill 提供的本地阶段指令生成、预检及选稿。定稿成果编号、全部使用方、原文中的建议验法都须带到相应环节。这个入口仅收本地结果，普通生成或送审工具不能作为回退路径。

## 取同一版定稿

使用企业已授权的独立 MCP 连接，在工具清单核对下文的 context、validate 和 submit 三个工具。发单助手在展示前用 oprun_workspace_prepare_specification 固化完整原文、第九章索引和版号，使用 specification_url 展示。原预览点击整版定稿后只读 specification_status；聊天确认整版且用户亲自提供本版八位码时调用 confirm_specification（完整工具名均加 oprun_workspace_）。只在 confirmed 回执匹配该稿后继续。已由可信宿主登记的旧本地定稿可直接读取。

调用 `oprun_workspace_decomposition_context`，传 `workspace_id` 和 `contract_version: "oprun.local-decomposition.v2"`。记录同一次回执的版本、修订号、正文摘要、`body` 和 `business_steps`。若 `submission` 已有记录，先核对原收件并恢复其阶段。A 流程按下文打开该次工序图。缺工具、工作区模式不符或尚未定稿时，说明实际缺哪一步。用户给了说明书但暂无连接时，仍可按下列规则出本地草案，工作区标识和回执只取真实返回值。

## 从定稿生成工序卡

1. **认领成果。** 按原文顺序列出每个业务步骤、`outputs[].ref`、交付物原名、对应的验法、通过条件及须留存的证据，再记下 `input_outputs[]` 引用的上游成果。逐项落实生产任务。原文中显式编号的工序在任务标题或目标保留编号，交付物保留原文编号和名称；机器绑定使用 context 返回的原编号。共用成果只生产一次，每个使用方引用同一产物。章节标题只用来定位。
2. **判断哪里值得切开。** 先写清负责人拿到什么、交什么、下游凭什么收。如果中间成果可检查、交给另一人即可开工，或共同输入到位后两项成果可分别派人、并行验收，就在这里切开。专门角色即使只参与一小时，也可因独立责任而成卡。一个人能完成、一起交付和退改的工作可留在一张卡里。按钮、单条查询、执行一次测试通常是卡内步骤。停止条件是接手人已经能判断如何开工、交付和返修。
3. **倒查依赖。** 对每张卡问“少了哪个上游成果，就不能开工或不能验收？”把直接前置写入 `depends_on`，根任务填空数组。外部资料、账号或样表记明提供方和使用条件，可写入目标或前提。收尾工序接全要验的上游成果，检查无环、无跨期倒挂。若定稿说明某步使用上游产物且两者属于不同任务，任务之间必须有依赖路径。
4. **逐项归属验收。** 保留交付物和验收项的原意、顺序、数量和门槛。问“这条不通过，要退回哪项成果？”用样表验接口时，被验的是接口；只有验收离不开且属于本任务交付物的材料才列入 `needs`。多交付物任务优先成对写 `acceptance_links` 和 `deliverable_notes`：前者按每条验收列 `acceptance, deliverables, needs`；后者按每项成果列 `deliverable, standalone`，组件可写 `part_of`。下标从 0 开始，限本任务。无归属时按实情写 `other_task` 或 `no_matching_deliverable` 到 `unlinked`。定稿遗漏验法时，只补可由原文推出的存在性、完整性或可用性检查；会改变合同门槛的数字、工具或新增成果留给企业确认。
5. **估算与组包。** 按实际工作填岗位、工作大类、数量和单位。三点人时按选定级别的执行人、未计 AI 节省估算。记录 AI 适用性、修订轮数、有依据的现场要求与非人工成本。同角色且连续交付的工序可组包，现场工作单独组包。每个任务恰属一个建议包；同包任务间的依赖路径也须在包内。跨包按交接物写明谁给谁、能否凭草稿开工；同一成果的使用者若草稿开工条件不同，分别记录交接。
6. **处理歧义。** 先查原文和已答问题。连使用者或交付物都无法辨明，或选项会改变整块范围、使工作量相差一半以上且缺少合理依据时，集中问最多三个阻塞问题，每题说明影响和可执行的默认假设。一般资料暂缺可列入前提。等待答复时交付问题清单并停在本地；已锁定的定稿若需改变范围，回工作台新建本地工作区并重新确认。

**库存查询例**：如果定稿要求接口约定、查询接口、筛选页面和联调记录，接口与页面都可依赖接口约定，最后的联调依赖两者。前端能凭约定草稿开工时，在对应的跨包交接上填 `start_on_draft: true`。若定稿只要求使用现有接口做页面，沿用企业提供的接口资料；只为页面及其验收拆解，不凭示例增列接口开发、测试脚本或上线服务。

## 组装 v2 请求

按当前 MCP 工具公布的契约组装。只发送白名单字段，移除任务文本中的个人联系方式和证件号。技术约束写入相应交付物和可核验的验收条件。本地 v2 禁止任务字段 `skills`；候选人、简历和匹配评分由服务端处理。

| 位置 | 内容与检查 |
|---|---|
| 顶层 | 从同一次 context 原样复制 `contract_version, workspace_id, revision, source_hash`，附 `result, output_bindings`。正式提交另带 `request_key`，预检省略此键。 |
| `result` | 最终态 `status: "ready"`、`questions: []`，并填 `assumptions, out_of_scope, tasks, packages, handoffs`。前提、排除项、交接确实为空时填空数组。定稿已有分期才填 `phases` 和任务的 `phase`。 |
| `tasks[]` | 1–100 项。每项必填 `id, title, goal, work_category, role, estimate_level, hours, quantity, ai_applicable, onsite, non_labor_costs, depends_on, deliverables, acceptance, acceptance_method, revision_rounds`。ID 如 `T1`；交付物、验收各至少一条。 |
| 枚举与数值 | `work_category` 取 software、data、content、design、marketing、training_event、filming、hardware_robotics；`estimate_level` 取 junior、mid、senior、expert。`hours` 含正数 optimistic ≤ likely ≤ pessimistic；`quantity` 含正数 value 和 unit。`onsite.required` 为真时要有 city 和正数 days。成本每项含 item 和非负 amount_cny，无则填 []。修订轮数为非负整数。 |
| `packages[] / handoffs[]` | 1–100 个建议包，各含 `id, title, task_ids`，如 P1。交接含 `id, title, producer_task, consumer_tasks, start_on_draft`，如 H1；使用方属于其他包，且依赖产出方。 |
| `output_bindings[]` | 每个定稿输出恰好绑定一次，每个目标位置至多一次。例如 `{"output_ref":"D1","task_id":"T1","deliverable_index":0}`。额外技术中间件可作为本地交付物另列。 |

## 预检、确认与回执

- 提交前用定稿逐项核对成果覆盖、原文验收、并行分支和跨包交接。随后调用 `oprun_workspace_validate_decomposition` 预检完整内容；`valid: false` 时按 `problems[]` 修正再验。有离线接入包时，可用 `node check.mjs <提交样例.json> <配对定稿.json>` 先验格式和业务约束。
- 预检通过后向用户展示每个包交什么、谁等谁、主要估算和未确认前提。A 工作区以回执 packaging.packages 展示实际承接包、task_ids 和金额（amount_fen、total_fen 的单位为分），另列定稿工序数与本地任务数，按 quote_digest 留存该次报价。直传任务逐项形成同名节点；每行 task_ids 应只有该项任务。若回执的数量、标题或映射不一致，保留草稿并提示差异。旧服务没有 packaging 时明确标为本地建议包，实际包和价以提交后的同版工序图为准。取得对这版结果的提交同意，再保存完整请求与本次唯一提交键，调用 `oprun_workspace_submit_decomposition`。请求键 8–100 位，只用 ASCII 字母、数字及 `_.:-`。紧凑 JSON-RPC 总请求上限为 128 KiB，超限时精简重复叙述再预检，整个项目一次提交。
- `accepted: true` 表示收件成功。保存 `workspace_id`、`submission_id`、`result_hash` 和 `web_url`，有 `project_id` 时一并保存。链接由宿主保管，按实际工作流交付。
  - `local_a_v1`（引擎 A）：用户看到「拆解已提交」和「查看工序图」。正文中「工序图」链接指向本次提交或同版 context 返回的 graph_url，明确要看图或点选时在当前助手右栏展示一次。该只读资源按 workspace_id 和 run_id=submission_id 核对成功 run 与冻结的定稿修订和摘要。缺图时保留收件状态并只重读；本地发单流程不展示工作区页、通用 web_url 或内部编号，不响应该读操作的 auto_open。核价和发布另按企业明确意图办理。发布前，context 中的 `submission.stage` 为 `awaiting_publish`，此时没有项目编号。发布后可从 context 读取 `published` 阶段和 `project_id`。
  - `engine_b_local_v1`（引擎 B）：企业在报价页选包、确认报价范围后进入人员匹配。
- 业务拒绝时展示 `problems[]`。版本冲突时重读定稿并核对。同一工作区只收一份最终结果，幂等冲突时读取已有回执。超时或断线先查 context，确认尚未收件才用原键和原内容重试。429 遵守 Retry-After。
