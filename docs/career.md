# Phase 7–9 · 岗位发现、面试练习与求职计划

## 从岗位到面试

1. 登录后打开 [Discover](http://localhost:5173/discover)。在 Preferences 中输入偏好，多项岗位名称和技能用逗号分隔。职称命中、技能命中各计一次，按不同命中词数量排序，同分时优先显示近期发布的岗位。
2. 地点、工作方式、职位类型、发布日期、年薪重叠区间和签证需求作为筛选条件。Graduate 取决于标题中是否包含该词。薪资仅对能识别的 NZD 年薪区间做比较。签证筛选仅识别描述中的部分明确表述。勾选严格筛选可以排除相关信息未知的记录。是否符合条件需以雇主信息为准。
3. 可选 Semantic sort。核对查询与前八个岗位的标题、描述开头各 1200 个字符并确认后，当前服务商会生成向量。服务器以余弦相似度重排本次候选，结果不是简历匹配百分比。不会自动向外部服务发送简历，向量仅用于当次请求。
4. 点击 Save job 按原始链接去重保存。Analyze Match 进入已有的简历版本选择、RAG 证据检索、工作权核对与求职信授权流程。
5. 进入 [Practice](http://localhost:5173/practice) 选择岗位。可选择完成的匹配报告，优先采用其中一道问题，否则使用岗位相关的练习题。每次练习包括求职动机、技术和行为问题。保存自评仅提供通用提示。选择 AI 反馈时，每次都要核对题目、回答和服务商，第三题选择 AI 会增加一轮追问。模型建议需自行核对。题目、回答和反馈保存在账号下，可删除整个会话。切换岗位前请保存回答。
6. 进入 [Planner](http://localhost:5173/planner)。阶段变化会替换原阶段的任务和手动调整。完成当前面试阶段开始后的练习，会自动勾选练习任务。Dashboard 提醒到期或逾期任务，日期按浏览器本地时间显示，编辑日期后移出焦点保存。跟进信和感谢信可在本地编辑、复制。不会自动发送邮件或投递岗位。

| 阶段 | 建议任务 | 相对阶段开始日期 |
|---|---|---|
| Saved | 核对要求、审核求职信、检查投递入口 | 当天、第 1 天、第 2 天 |
| Applied | 查看回复、准备跟进消息 | 第 5 天、第 7 天 |
| Interview | 练习、核实时间、准备感谢信 | 当天、第 1 天、第 2 天 |
| Offer | 审核条款、决定回复方式 | 当天、第 2 天 |
| Rejected / Withdrawn | 停止提醒 | 无 |

这些日期仅用于计划，需按实际截止日期修改。Download calendar 下载选定岗位范围内全部未完成任务的 .ics 文件，包含任务名、岗位参考编号和全天事件提醒，不包含简历、联系方式或面试回答。导入日历后提醒由日历应用处理，文件不会持续同步。

## 数据来源与运行

使用 [Ashby Job Postings API](https://developers.ashbyhq.com/docs/public-job-posting-api) 读取 Xero、Halter、Tracksuit 的公开列表。仅接收已列出且符合新西兰地区规则、可以核对 Ashby 域名与岗位标识的记录。没有接入 SEEK、LinkedIn、Trade Me 等平台。公开接口的覆盖范围与可用性可能变化，商业发布前需确认数据使用授权。

ASP.NET Core BackgroundService 每十分钟检查缓存，正常列表缓存三十分钟，首次访问按需读取。部分来源异常时列明不可用来源；全部失败时最多展示三小时内的缓存并提示。缓存按服务实例保留，重启后重新读取。已保存的岗位为当时快照，原始岗位下线时不会删除个人记录。

Agent 新增 SearchJobs、DiscoverJobs、FilterJobs、RecommendNewJobs、GetJobDetails 和 SaveJob。检索使用保存的筛选条件及模型提供的英文关键词，最多返回十个未保存岗位。工具只向模型返回数量和状态。保存操作需本人在卡片上点击。原有岗位和检索工具见 [Agent 使用说明](agent.md)。

## API

以下路由均在 /api/v1/career 下，需要登录。

| 方法与路径 | 用途 |
|---|---|
| GET discover | 偏好、候选、刷新时间、来源状态及向量模型 |
| PUT preferences | 保存个人偏好 |
| POST discover/{key} | 从服务端列表保存岗位 |
| POST semantic | 需独立授权的向量排序 |
| GET practice/{job} | 读取练习历史 |
| POST practice/{job}?report={id} | 开始练习，report 可选 |
| POST practice/{id}/answer | 按 revision 提交回答，approval 为空时自评 |
| DELETE practice/{id} | 删除练习 |
| GET plans | 当前阶段的计划 |
| PATCH plans/{job} | 按阶段更新时间和版本修改任务 |

CareerWorkspace 迁移增加 jobs.source_url、applications.plan、search_profiles 和 practice_sessions。个人表沿用 EF 的用户过滤，练习通过岗位归属隔离，直接访问对 anon 和 authenticated 关闭。RLS 默认拒绝直接访问，服务端数据库连接需能访问私有 schema。部署新代码前运行迁移。

## 验证

后端运行 dotnet test。设置 CAREERPILOT_CAREER_TEST=1 会启用真实招聘列表、PostgreSQL 及智谱服务验证，使用合成岗位与回答并回滚事务，需要开发库和已配置的智谱密钥，可能产生费用。浏览器用独立接口夹具测试。前端目录运行 npm.cmd run lint、npm.cmd run build、npm.cmd run test:unit 和 npm.cmd test。


岗位要求解析和匹配证据比较会严格检查原文与引用。对已收到但未通过内容校验的结构化结果，服务器最多向同一模型重试一次，可能增加调用费用。重复失败会停止分析，不会将未验证内容保存为成功报告。
