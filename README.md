# NZ CareerPilot

面向新西兰留学生的求职管理平台。Supabase Auth 管理邮箱账号，ASP.NET Core 验证 JWT，EF Core 按登录用户读写 Supabase PostgreSQL 中的岗位。以下 HTTP 示例仅限本机开发。

## 本地运行

前端见 [frontend 运行说明](frontend/README.md)。在下方后端启动后，另开终端进入 frontend 并运行 `npm.cmd ci` 和 `npm.cmd run dev`。

在项目根目录使用 .NET 10 SDK。首次连接指定 Supabase 项目时，在本机运行 `./scripts/Connect-Supabase.ps1` 并在隐藏输入提示中输入数据库原始密码。默认角色为 postgres，可用 `-Role` 指定已授权的专用角色。脚本验证 CA 文件并设置 VerifyFull。连接串存入本机 .NET User Secrets，该存储不加密，仅供开发。也可通过环境变量 `ConnectionStrings__CareerPilot` 提供 Npgsql 格式的连接串。

当前目标库已应用迁移至 HiringPortals。参见[多端账号、管理员配置和招聘流程](docs/portals.md)。

默认测试使用 EF InMemory、临时签名密钥和模拟的 Auth 服务。设置环境变量 `CAREERPILOT_POSTGRES_TEST=1` 后运行 `dotnet test` 可额外执行 PostgreSQL 读取和事务回滚测试，需要配置连接。运行以下命令启动 API。

```powershell
dotnet build
dotnet test --no-build
dotnet run --project backend/src/NZCareerPilot.Api
```

## 注册与登录

在另一个 PowerShell 窗口从项目根目录运行。新账号执行 `$registration = .\scripts\Account.ps1 register`，这会向填写的邮箱发送确认邮件。完成邮箱确认后再登录。已有账号可直接登录。请使用个人账号密码，勿输入数据库密码。把登录结果赋给变量，避免令牌显示在终端。

| 方法 | 路径 | 请求与结果 |
| --- | --- | --- |
| POST | /api/v1/auth/register | email、password，需确认邮箱时返回 202 |
| POST | /api/v1/auth/login | email、password，返回 accessToken、refreshToken、expiresIn |
| POST | /api/v1/auth/refresh | refreshToken，使用响应中的新令牌替换原令牌 |
| GET | /api/v1/auth/me | 读取 id、email、displayName |
| PUT | /api/v1/auth/me | 更新 displayName，最多 80 字符 |

个人资料和岗位请求需要 `Authorization: Bearer <accessToken>`。未登录或令牌失效返回 401。访问他人岗位与访问不存在的岗位均返回 404。以下测试岗位为虚构数据。

```powershell
$base = 'http://localhost:5144'
Invoke-RestMethod "$base/health"
Invoke-RestMethod "$base/health/database"
$headers = .\scripts\Account.ps1 login
Invoke-RestMethod "$base/api/v1/auth/me" -Headers $headers
$body = @{
    title = 'Graduate Developer'
    company = 'Example Test Ltd'
    location = 'Auckland'
    description = 'C# and ASP.NET Core'
} | ConvertTo-Json
$job = Invoke-RestMethod "$base/api/v1/jobs" -Headers $headers -Method Post -ContentType 'application/json' -Body $body
Invoke-RestMethod "$base/api/v1/jobs?keyword=graduate&location=auckland" -Headers $headers
Invoke-RestMethod "$base/api/v1/jobs/$($job.id)" -Headers $headers
Invoke-RestMethod "$base/api/v1/jobs/$($job.id)" -Headers $headers -Method Delete
```

## 岗位 API

每个岗位自动创建一条同 ID 的投递记录，初始状态为 Saved。新增岗位与投递记录在同一次保存中写入。删除岗位级联删除投递及动态。

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | /api/v1/applications | 返回当前用户的 jobId、status、updatedAt |
| PATCH | /api/v1/applications/{jobId}/status | 提交 `{"status":"Applied"}`，支持 Saved、Applied、Interview、Offer、Rejected、Withdrawn |
| GET | /api/v1/activities | 返回当前用户最新 20 条记录，包含 id、jobId、status、occurredAt |

三个接口均要求登录。重复选择相同状态不会新增动态。无效状态返回 400，记录不存在或属于他人返回 404，并发更新冲突返回 409。

| 方法 | 路径 | 成功响应 |
| --- | --- | --- |
| POST | /api/v1/jobs | 201，返回岗位和 Location 响应头 |
| GET | /api/v1/jobs | 200，按创建时间倒序排列 |
| GET | /api/v1/jobs/{id} | 200，返回岗位 |
| PUT | /api/v1/jobs/{id} | 200，完整替换可编辑字段 |
| DELETE | /api/v1/jobs/{id} | 204，无响应体 |

列表支持 keyword 匹配标题、公司或描述，location 匹配地点。两个条件同时生效，均忽略大小写并支持部分匹配。

POST 和 PUT 均要求 title、company、location、description 为非空白文本。salaryMin 和 salaryMax 可分别省略，填写时必须非负且下限不得超过上限。PUT 省略的薪资字段会清空。服务端生成 id、createdAt 和 sourceType。输入不合法返回 400，目标不存在返回 404。

[开发记录与练习](docs/progress.md)

## Phase 3 · 简历管理与文本解析

登录后打开 [My CVs](http://localhost:5173/resumes)。Upload CV 创建独立简历，New version 在同一简历下追加版本。上传后先对照提取原文，再编辑 Education、Work experience、Projects 和 Technical skills，点击 Save review 保存。切换版本或离开前请先保存。删除整份简历将同时删除所有版本。

后端接受字段名为 file 的 multipart/form-data，限制 5 MiB、提取文本 100,000 字符、PDF 30 页和 DOCX 主文档 XML 4 MB。PDF 采用 PdfPig 按内容顺序提取，DOCX 读取正文 XML。标题匹配支持常见中英文标题，不保证复杂双栏或非标准标题的识别准确性。图片不做 OCR。仅存文件名、原文、校对字段和版本元数据，不保留二进制原件。普通上传和手动校对不调用 AI。

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | /api/v1/resumes | 当前账号的简历列表 |
| POST | /api/v1/resumes | 上传并自动解析首版 |
| POST | /api/v1/resumes/{id}/versions | 追加并自动解析新版 |
| GET | /api/v1/resumes/{id}/versions | 按版本倒序查看历史 |
| GET | /api/v1/resume-versions/{id} | 查看提取原文及校对结果 |
| PUT | /api/v1/resume-versions/{id}/review | 替换 education、experience、projects、skills 四个校对字段 |
| DELETE | /api/v1/resumes/{id} | 永久删除该简历和所有版本 |

需要 Bearer 令牌。访问他人的记录返回 404。解析失败返回 422。ResumeLibrary 迁移已应用到 Supabase，表在 careerpilot 架构中。部署到公网前应为不可信文档解析配置独立进程、CPU 和内存预算，并完成真实账号验证。


## 岗位匹配与技能差距

在 Jobs 打开岗位，选择 Analyze Match，指定已建知识库的简历版本。Match history 提供历史报告和可编辑的求职信草稿。详见[评分、权限与测试](docs/matching.md)。

## 简历知识库

进入 CVs，打开简历版本并选择 Knowledge Base。先查看分块，再确认是否分享给指定服务商。Search passages 只发送问题，Ask AI 还会分享相关片段。使用和部署详情见[知识库说明](docs/knowledge.md)。

## 可选 AI 简历校对

默认使用智谱 Zhipu 的 glm-4-flash。后端读取 Zhipu:ApiKey 或环境变量 ZHIPU_API_KEY。模型名由 Zhipu:Model 指定。前端不能设置密钥、请求目标或模型。缺少密钥时仍可使用本地解析和手动校对。服务商调用失败不会自动改用其他服务商。

如需改用 OpenAI，设置后端环境变量 AI__Provider=OpenAI，配置 OPENAI_API_KEY 或运行 ./scripts/Connect-OpenAI.ps1。脚本使用开发环境的 .NET User Secrets，文件未加密。OpenAI 的默认模型为 gpt-5.4-mini，可用 OpenAI__Model 覆盖。更改环境变量后重启后端。勿把密钥放进前端或提交到仓库。

在 CVs 中打开一个版本，选择 AI review，核对目标服务商、模型和原文。点击 Send text to Zhipu 才会把该版本的提取文本按行编号后发送，包括可能存在的联系方式。不会发送原文件、文件名字段或手动校对结果。请求可能产生费用。关闭预览无法撤回已发送的请求。

- GET /api/v1/resume-versions/parsing 返回 available、provider 和 model。available 仅表示已配置密钥。
- POST /api/v1/resume-versions/{id}/parsing 接收 {"consent":true,"provider":"Zhipu","model":"glm-4-flash"}。必须与当前配置一致，否则返回 409，需重新打开确认框。需要登录和版本所有权，每用户每实例每分钟最多五次，原文限 30,000 字符。
- 模型按教育、工作、项目、技能返回行号。服务端拒绝越界、重复、空结果和无效结构，从原文重建建议。请核对后勾选替换项。Apply selected to draft 只修改草稿，Save review 才会保存。
- 默认测试不会向模型发送请求。设置 CAREERPILOT_ZHIPU_TEST=1 后运行 dotnet test --filter LiveGlm4FlashReviewsSyntheticCv 可用生成的中英文测试文档验证实际调用，该测试使用隔离数据库。

接口说明见[智谱 JSON 模式](https://docs.bigmodel.cn/cn/guide/capabilities/struct-output)和 [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)。

## Phase 6 · Career Agent

登录后进入 [Agent](http://localhost:5173/agent)。工具范围、对话存储、授权与验证见[使用说明](docs/agent.md)。

## Phase 7–9

进入 [Discover](http://localhost:5173/discover) 发现岗位，使用 [Practice](http://localhost:5173/practice) 练习面试，在 [Planner](http://localhost:5173/planner) 管理阶段任务和提醒。数据来源、模型授权和测试见[使用说明](docs/career.md)。

## Career Agent 扩展

打开 [Agent](http://localhost:5173/agent)，在 Tasks 运行多角色计划，在 Memory 保存、检索和选择跨会话偏好。授权、调度、成本和测试见[详细说明](docs/agent-studio.md)。
