# Phase 5 · 岗位匹配

在 Jobs 打开已保存岗位，选择 Analyze Match。指定已经建立知识库的简历版本，可选填写 Work eligibility。预览发送范围后确认，离开页面后可以通过 Match history 继续查看。取消只能阻止后续处理，已经发出的请求无法撤回。

## 如何读报告

- 岗位名称、公司、地点来自已保存的岗位。模型提取技术、工作经历、项目、学历、职位类型及工作权要求。每项附岗位引文。没有提到的字段保留 Unknown。
- 各维度查询最多 500 个字符，RAG 按当前用户和简历版本检索，合并去重后最多提供 12 段。点击技能或展开 Evidence 可核对章节、行号和原文。No Evidence 表示没有检索到支持性内容，可能遗漏实际具备的能力。
- JobMatching 配置的默认权重依次为技术 40、工作 25、项目 20、学历 15。未提出要求的维度从分母剔除。必需和其他要求同时存在时各占 80% 和 20%。Matched、Partial、Transferable 分别计 100%、60%、30%，其他状态为零。没有可评分的维度时不生成数值。每份报告保留证据、规则快照和模型信息，重新解析可能产生不同分类。
- 工作权独立评估。自报字段只在服务端比较，简历正文中的个人信息仍可能被分享。存在明确冲突或需要核实时不进入 Dashboard 推荐。以雇主要求和个人实际工作条件为准。
- 模型选择匹配证据及面试侧重点，后端依据选项组织建议和学习步骤。Generate Cover Letter 需要独立确认。模型筛选直接支持的事实编号，服务端以英文模板和真实引用生成草稿。编辑、核对署名和所有事实后再使用，系统不会发送邮件或自动申请。

## API 与存储

所有接口位于 /api/v1，要求 JWT。通过 jobs/{id}/matches/preview 提交 versionId，核对 authorization，确认后传入 consentGiven=true 向 jobs/{id}/matches 提交任务。相同地址 GET 返回历史。后台任务有租约，临时错误最多尝试三次。

| 路径 | 功能 |
|---|---|
| jobs/{id}/analysis | GET 解析缓存，POST 授权解析 |
| matches/{id} | GET 报告，DELETE 删除 |
| matches/{id}/cancel | POST 取消 |
| matches/{id}/evidence、skill-gaps、recommendations、interview-questions | GET 报告各部分 |
| matches/recommended-jobs | GET 已完成报告排名，可选 versionId |
| matches/{id}/cover-letters | GET 草稿，POST 独立授权生成，letterFor 必须等于报告 ID |
| cover-letters/{id} | PUT 编辑，DELETE 删除 |
| profile/work-eligibility | GET 查看，PUT 更新或将三项设为 null |

EF 迁移 JobMatching 新增五张私有 RLS 表。调度器使用原连接领取任务元数据，业务读写使用事务内受限角色。岗位、校对内容或工作资格变更后，保留过期报告供历史查阅。删除岗位、简历或相应知识库会清除关联报告、证据和草稿。

## 验证

默认执行 dotnet test。开发库设置 CAREERPILOT_MATCH_TEST=1 后执行 dotnet test --filter LiveMatchingFromSyntheticCv，可用合成 DOCX、测试岗位和回滚事务验证真实数据库与智谱接口，可能产生 API 费用。前端在 frontend 目录执行 npm.cmd run lint、npm.cmd run build、npm.cmd run test:unit 和 npm.cmd test。浏览器测试夹具只用于测试。
