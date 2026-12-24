# Phase 6 · Career Agent

登录后打开 [/agent](http://localhost:5173/agent)。先问“列出我最近保存的岗位”，接着问“分析第一个岗位的要求”。也可以先选择岗位与简历版本，再请求匹配。岗位推荐基于已完成的报告，尚无报告时先完成一次匹配。

## 调用与授权

点击发送会保存对话，并向页面显示的服务商提交本条消息、最多六轮历史对话、选择状态和工具摘要。手动粘贴的内容也会发送，请勿输入密码或不希望分享的个人信息。当前配置使用智谱 glm-4-flash。更换服务商或模型后需要新建对话，失败时不会自动切换。

模型通过原生函数调用提出动作，服务端校验工具名和位置参数，再由 Semantic Kernel 调用当前用户范围内的业务服务。每轮最多四次，工具不能重复，遇到空结果、缺少选择或等待确认时停止。模型只收到工具执行状态和记录数。记录由网页通过登录后的业务接口读取，通用建议单独标注，不能作为个人经历证明。

| 工具 | 返回内容或下一步 |
| --- | --- |
| GetSavedJobs | 最近保存的十个岗位 |
| RecommendJobs | 最多三份符合条件的已完成匹配 |
| AnalyzeJob | 查看已有岗位分析，或核对描述后授权解析 |
| MatchResume | 检查知识库并打开匹配授权页 |
| SearchResumeKnowledge | 查看或编辑检索问题，确认后提交检索 |
| AnalyzeSkillGap | 查看已有报告中的技能差距 |
| GenerateCoverLetter | 基于匹配证据，单独授权生成草稿 |

聊天授权不能替代岗位、简历、检索或求职信流程的授权。没有自动投递、发邮件、删除岗位或修改简历的工具。对话中的操作卡保留当时的目标引用，记录删除后可能无法再次打开。

## 存储与接口

应用 CareerAgent 迁移后，私有 schema 中的 agent_threads 和 agent_turns 启用 RLS。数据库保存用户输入、通用答复、工具状态与记录引用。删除对话级联删除轮次，保留岗位、简历和匹配报告，也无法撤回已提交给服务商的内容。

所有接口要求登录，并禁止缓存响应。

- GET /api/v1/agent/threads 获取本人的会话列表。
- GET /api/v1/agent/threads/{id} 读取完整会话。
- DELETE /api/v1/agent/threads/{id} 删除本人的会话。
- POST /api/v1/agent/turns 提交 message、consent、provider、model、threadId、revision 及可选 jobId 和 versionId。首轮 threadId 为空且 revision 为 0。后续使用返回的版本号。版本冲突时刷新确认，每轮限 1200 字符，每个会话限 50 轮，服务端超时为 100 秒。
- GET /api/v1/jobs/{id}/analysis/preview 获取岗位分析授权预览。

## 验证

在项目根目录运行 `dotnet test --filter FullyQualifiedName~Agent`。设置 PowerShell 环境变量 `$env:CAREERPILOT_AGENT_TEST='1'` 后执行同一命令会调用真实智谱和 PostgreSQL，可能产生费用。此用例在事务中创建合成用户与岗位并回滚，需要开发数据库具备测试权限。前端在 frontend 中运行 `npm.cmd test -- -g "agent history"`，浏览器测试使用隔离的 API 夹具。

Phase 7 增加六个岗位发现工具，保存仍需人工确认，详见[岗位发现](career.md)。

即时聊天之外的多角色计划、执行复核、语义记忆和后台任务见[任务与记忆](agent-studio.md)。
