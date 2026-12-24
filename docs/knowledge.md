# Phase 4 · CV knowledge

在 CVs 中打开一份简历，选定版本并进入 Knowledge Base。检查 Passage preview 后点击 Build Knowledge Base。确认框显示服务商、模型和将发送的内容。任何真实简历都应先由本人检查并确认。识别手机号、网址和邮箱的规则不能保证去除全部隐私信息。

## 数据流

```mermaid
flowchart LR
  CV[Saved CV version] --> P[Local preview and hash]
  P --> C[User confirmation]
  C --> J[Postgres job]
  J --> W[Leased worker]
  W --> E[Embedding service]
  E --> V[User cache and pgvector]
  Q[Confirmed question] --> X[Query embedding]
  X --> K[Scoped cosine Top K]
  V --> K
  K --> S[Search passages]
  K --> L[Ask AI · select evidence IDs]
  L --> A[Validated quotes and citations]
```

未校对的简历使用原文分块。校对后以保存的四个字段为准，额外从原文保留识别到的个人简介和证书。未归类的原文不会自动补回校对后的字段。位置按来源字段计算，行号从 1 开始，start 和 end 为 UTF-16 左闭右开区间。长行按字符边界拆分并保留约 100 字符重叠。未保存页码或扫描图片 OCR。

每批最多 8 段，按 UTF-8 字节预算缩小批次。相同用户、服务商、模型、维度和内容摘要共用向量。校对变化触发索引失效，删除最后一处引用时清除缓存。新版本各自授权。相同版本重建时保留可用索引直到新索引完成。取消任务可阻止后续批次和迟到结果，不能撤回已发出的请求。临时网络错误、408、429、5xx 每批最多尝试 3 次。工作进程崩溃后租约约 2 分钟到期。

Search passages 只发送问题做向量化。Ask AI 还发送问题和相关片段供模型选择证据。前端默认取 5 条，服务端允许 1–10 条。相似度用于排序，不表示事实概率。答案采用抽取式引用，模型最多选择 3 条，服务端从原文组装结果。缺少证据时明确提示，非法编号拒绝返回。模型仍可能选错相关段落，请核对来源。

## 接口

所有路径以 `/api/v1` 开头，都要求登录。版本路径为 `resume-versions/{versionId}`。

| 方法 | 路径 | 用途 |
|---|---|---|
| GET | knowledge/providers | 服务商、向量模型、维度、问答模型、可用状态 |
| GET | 版本路径/chunks/preview | 本地预览与 sourceHash |
| GET | 版本路径/knowledge | 当前任务、进度和可用索引 ID |
| POST | 版本路径/indexing | 显式批准并入队，返回任务 ID |
| GET | indexing-jobs/{id} | 任务详情 |
| POST | indexing-jobs/{id}/cancel 或 retry | 取消或重新授权重试 |
| GET | 版本路径/chunks | 已启用的分块 |
| POST | 版本路径/search 或 ask | 语义检索或引用问答 |
| DELETE | 版本路径/knowledge | 删除此版本的索引及任务 |

授权体包括 consent、provider、model、dimensions、sourceHash。重建带 rebuild，查询带 indexId、question、topK，问答另带 generationModel。禁止把密钥放入浏览器。业务复用入口为 IResumeKnowledgeSearch，当前没有 Agent 执行器。

## 运维与验证

通过现有 EF 迁移安装 extensions.vector 和 careerpilot_rag 非登录角色。迁移需要创建扩展和角色的权限。服务沿用原连接，任务调度用原数据库角色领取任务元数据，知识库查询在事务中切换到受 RLS 限制的角色。原连接仍具较高权限，应只保存在受信后端。不要向浏览器开放私有 schema。

沿用 AI:Provider。Zhipu 使用 embedding-3（1024 维）和配置的 glm-4-flash。OpenAI 使用 text-embedding-3-small（1536 维）与配置的问答模型。切换服务需重新授权，无自动回退。

默认测试执行 `dotnet test`。开发库中将 CAREERPILOT_RAG_TEST 设为 1 可启用真实智谱与 PostgreSQL 集成测试，可能产生费用。测试在单个回滚事务中创建临时合成用户、PDF 和 DOCX。需使用具备相应权限的测试连接。不要将此环境开关设为生产服务的默认值。浏览器测试使用隔离的接口夹具。

