# 开发记录

## 2026-12-22 · 手动管理岗位

已创建 .NET 10 解决方案，完成岗位增删改查、联合筛选和健康检查。5 个单元测试与 2 个 HTTP 集成测试通过。

## 跟踪一次修改请求

1. 在 Api 的 JobsController.Update 设置断点。ASP.NET Core 把 JSON 绑定到 JobRequest，客户端无法通过这个 DTO 直接修改创建时间。
2. 进入 Application 的 JobService.Update。依赖注入提供 IJobRepository，业务代码通过接口读取原岗位。
3. 进入 Domain 的 JobPosting 构造函数。decimal? 用 null 表示薪资未公开，零仍是有效值。校验失败时会抛出异常，保存操作不会执行。
4. Revise 使用 C# record 的 with 表达式复制已通过校验的数据，并保留原岗位的 ID 和创建时间。private init 限制了外部代码对这两个属性的赋值。
5. Infrastructure 的 JobRepository 通过 SaveChangesAsync 写回 PostgreSQL。仓储和 CareerDbContext 都按 HTTP 请求创建，AsNoTracking 让读取的原记录与更新对象不会在同一个上下文中重复跟踪。

## 动手练习

在 JobsApiTests.cs 中增加一个用例，先创建有薪资范围的岗位，再用 PUT 提交不含薪资的请求。通过 GET 验证两个薪资字段都变为 null，且创建时间未变。运行 `dotnet test --filter JobsApiTests` 检查结果。

## 2026-12-22 · PostgreSQL 持久化

InitialJobs 已通过 Supabase SQL 应用到 careerpilot 架构，版本记录保存在 __EFMigrationsHistory。岗位表和迁移记录均启用 RLS，匿名用户不可访问。迁移使用 Supabase 预设角色 anon 和 authenticated。SourceType 固定为 Manual，尚未支持其他来源。

使用 `dotnet tool restore` 恢复 EF CLI。运行 `dotnet ef migrations has-pending-model-changes --project backend/src/NZCareerPilot.Infrastructure --startup-project backend/src/NZCareerPilot.Api` 检查模型是否与迁移一致。

已通过云端 SQL 验证读写及薪资约束。本机 API 也已通过以下实测，使用真实的 Supabase PostgreSQL，测试岗位为临时虚构数据。

1. 数据库健康检查通过。通过 POST 创建岗位，停止 API 进程并重新启动，按原 ID 读回相同的标题和薪资下限。
2. 使用小写关键词和大写地点片段联合筛选，正确返回该岗位。
3. 修改薪资上限后重新读取，确认创建时间没有变化。将下限改为高于上限的值，接口返回 400，原下限保持不变。
4. 删除测试岗位返回 204，再次查询返回 404。数据库健康检查仍正常。

上述实测在启用认证前完成。

## 2026-12-22 · Supabase Auth 与岗位归属

JobOwnership 迁移已应用。迁移时岗位表为空。owner_id 必填并引用 auth.users，删除账号会级联删除其岗位。个人显示名存储在 Supabase 用户元数据中，不参与授权。

从 Authentication.cs 的 OnTokenValidated 开始阅读，跟踪 sub 如何通过请求作用域中的 ICurrentUser 传给 JobService 和 CareerDbContext。HasQueryFilter 自动限制查询范围，IsConcurrencyToken 让更新和删除的条件也包含原始 owner_id。当前开发连接使用 postgres 时可绕过 RLS，应用层过滤仍然必要。上线前应配置受限数据库角色和相应的用户上下文，并启用 HTTPS。

5 个单元测试和 5 个集成测试通过。集成测试使用临时 ES256 签名和两个不同的用户 ID，验证了跨用户请求及客户端伪造 ownerId 的处理。云端已核实外键、RLS 和策略，实际 API 已验证未登录返回 401。真实邮箱确认、登录、资料更新及登录后的云端岗位读写待验证，步骤见 README。

练习：在 AuthenticationTests.cs 中给 RejectsUntrustedIdentities 添加一个 sub 为全零 GUID 的用例，运行 `dotnet test --filter RejectsUntrustedIdentities`，再找出拒绝该令牌的代码。

## Phase 2 · Task 2.2 · React 工程初始化

frontend 使用 Vite、React、严格模式 TypeScript 和 Tailwind CSS。开发服务器将 /api 和 /health 代理至本机 5144 端口。临时连接检查页使用真实健康检查，浏览器测试单独模拟数据库不可用和恢复。下一步为 Task 2.3，统一主题和设计令牌。

练习：打开浏览器的 Network 面板，点击 Check again，观察两个健康检查请求。对照 vite.config.ts 理解为何浏览器请求的是 5173 端口，而 API 运行在 5144 端口。

## Phase 2 · Tasks 2.3–2.14 · 全栈求职工作区

登录和注册页已取代临时检查页。应用提供邮箱确认引导、令牌刷新、资料编辑、Dashboard、岗位列表和看板。AI 匹配和 Career Agent 仍待后续阶段开发。启动和测试命令见 [前端说明](../frontend/README.md)。

### 从一次拖拽理解数据流

1. Jobs.tsx 中的 Motion 拖拽手柄和状态下拉菜单调用同一个 mutation。TanStack Query 暂存旧值并提前显示新状态。请求失败时恢复旧值，最后重新请求统计和动态。
2. api.ts 负责携带令牌、合并并发刷新请求和验证 JSON。退出后清除内存会话和查询缓存。
3. ApplicationsController 校验枚举，ApplicationTracker 通过 CareerDbContext 的用户过滤器查找记录。状态更新与活动记录共用一次 SaveChangesAsync，updated_at 用于发现并发写入。
4. ApplicationTracking 迁移为每个岗位建立一条投递记录，并保留状态变化历史。Dashboard 的进度统计按当前阶段计算，不等于历史累计投递量。

### 验证边界

后端测试覆盖身份隔离和状态写入，另启用 PostgreSQL 只读测试验证实际查询。浏览器测试在隔离环境下模拟接口，覆盖注册、会话、岗位 CRUD、拖拽、冲突回退和无障碍扫描。未发送真实注册邮件，也未用真实用户完成认证后的全链路写入。正式部署前还需要验证 Supabase 邮箱回跳地址、真实账号登录和受限数据库角色。

## Phase 3 · 简历版本库与文本校对

已完成 CVs 页面、上传和版本历史、原文与结构化内容对照、校对保存及级联删除。DocumentReader 处理文件格式，ResumeParser 按标题提取四类文本，ResumeLibrary 负责用户范围内的版本持久化。每个版本独立保留原文，修订校对内容不改变原文件提取结果。尚未建立向量索引或岗位匹配模型。

浏览器流程使用独立接口测试数据，ASP.NET Core 测试使用生成的 PDF、DOCX 和隔离数据库。PostgreSQL 只读测试验证实际数据库中的列表和版本查询。未使用私人简历或在云端写入测试简历。

练习：在 ResumeParser 中增加一种你常用的英文简历标题，再为它编写一个不依赖数据库的测试。验证新标题后的段落归属，确认遇到下一个标题时能正确结束。

## Phase 3 · 可选 AI 校对

OpenAiResumeExtractor 使用 Responses API 严格 JSON Schema，只请求原文行号。ResumeExtractionController 依次检查同意、版本所有权、服务配置和输入长度。预览不会写数据库。浏览器支持逐项比较、应用到草稿和独立保存。没有密钥时保留原有手动流程。

测试使用隔离的 HTTP 处理器，验证拒绝越权请求、未确认时不调用模型、预览不覆盖数据库及异常输出拦截。没有进行真实 OpenAI 调用。下一项验证是用已配置的开发密钥和非敏感测试文本检查实际模型输出。

## Phase 3 · 智谱 GLM-4-Flash 接入

默认提供方改为 Zhipu，模型为 glm-4-flash。两种服务商共用 LineResumeExtractor 校验行号。前端提交确认时必须同时回传配置中的 provider 和 model，避免服务商切换时沿用旧授权。使用生成的中英文 DOCX、测试身份和隔离数据库完成真实智谱请求，四类内容均通过断言。OpenAI 路径仍使用模拟响应验证。

## Phase 4 · 简历知识库与语义检索

已应用 ResumeKnowledge 和 KnowledgePolicyIndexes。向量模型使用智谱 embedding-3，1024 维。问答由 glm-4-flash 选择证据，服务端按原文返回引用。简历校对变化立即清理旧索引，重新索引需用户确认。架构图和接口详见[知识库说明](knowledge.md)。

真实智谱和 PostgreSQL 测试使用合成 PDF、DOCX 和回滚事务，覆盖中英文检索、无证据拒答、用户隔离、取消、缓存、重新授权、校对后建索引及删除清理。浏览器检查使用测试接口，覆盖 375px 深色及 1440px 浅色视图。OpenAI 未进行真实调用。后续可扩充多语言检索评测集，持续评估相关性。未开发岗位匹配和 Agent。

## Phase 5 · AI 岗位匹配与技能差距

JobMatching 迁移建立五张启用 RLS 的私有表。岗位详情提供 Analyze Match 和 Match history。后台按简历版本检索 RAG 证据，使用可配置的 C# 规则评分。工作权、最低工作年限和执业条件单独核对。求职信采用独立授权、模型选择证据和模板组装，支持保存、编辑和复制。未添加 Agent 调度或自动投递。

已通过 22 个后端单元测试、36 个集成测试、3 个前端单元测试及 11 个 Playwright 场景。真实 PostgreSQL 与智谱验证使用合成数据和回滚事务，浏览器使用隔离接口夹具。最低经验提示调整后复跑了 22 个单元测试和 33 个非外部 AI 集成测试。OpenAI 未进行真实调用。使用说明见[岗位匹配](matching.md)。

## Phase 6 · Career Agent

已应用 CareerAgent 迁移，接入 Semantic Kernel、七个受限工具、会话历史和独立操作授权。真实智谱与 PostgreSQL 使用合成数据完成多轮验证，事务回滚后两张会话表均无测试记录。通过 22 个后端单元测试、40 个集成测试、3 个前端单元测试和 14 个浏览器场景。旧版简历解析、RAG 和岗位匹配的三个外部 AI 测试本轮跳过。OpenAI 未实测。详见[使用说明](agent.md)。

## Phase 7–9 · 岗位发现、面试练习和求职计划

已应用 CareerWorkspace 迁移，接入 Xero、Halter、Tracksuit 在 Ashby 发布的岗位。Discover 支持条件筛选和授权语义排序，Agent 增加六个工具。Practice 支持从匹配报告取题、逐题反馈与自评。Planner 按投递阶段生成任务，支持调整日期、跟进草稿和日历文件。完成本阶段的面试练习会更新对应任务。详见[开发与使用说明](career.md)。

最终验证通过 22 个后端单元测试、49 个集成测试、4 个前端单元测试及 17 个 Playwright 场景。首轮真实匹配拒绝了无效证据，加入一次受限重试及两条回归测试后，启用所有外部测试的全套验证通过。真实调用使用智谱和合成个人数据，浏览器使用独立接口夹具。OpenAI 未实测。

## Career Agent 扩展

AgentStudio 迁移已应用。任务分解、五个角色协作、复核补救、显式跨会话记忆和可恢复的后台执行见[任务与记忆](agent-studio.md)。全套回归通过 22 个后端单元测试、57 个集成测试、4 个前端单元测试和 20 个 Playwright 场景。继续任务时增加业务记录核对后，复跑 8 个 Agent 专项测试通过，含真实智谱与 PostgreSQL。最后调整浏览器截图操作后，前端构建和 3 个新增浏览器场景通过。日程测试验证入队、到期条件与取消，未进行连续多日实跑。OpenAI 未做真实调用。
