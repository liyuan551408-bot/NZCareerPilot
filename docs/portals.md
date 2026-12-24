# 多端账号与招聘流程

三个工作区共用 Supabase Auth。登录后由 API 根据已验证的用户 ID 判定角色。管理员名单优先，其次是已登记企业的所有者，其他用户默认为求职者。选错入口或访问其他角色的网址会返回自己的首页，跨角色业务请求返回 403。三端均可编辑个人资料。

- 求职者从 `/login` 登录，在 Discover 中查看已发布的站内岗位，在 Applications 中跟踪投递。个人 Jobs 记录与站内投递独立。保存岗位不会自动申请。
- 企业从 `/login?workspace=employer` 登录或注册，每个账号可管理一家企业。企业注册时的偏好仅用于显示登记表。非管理员首次提交企业资料后，该账户转入企业端，无法继续使用求职工具。待审、被拒或暂停期间仍保留企业身份。提交后等待人工核验，通过后可提交岗位供审核、关闭岗位、查看本企业的投递并更新面试、录用或拒绝状态。
- 管理员从 `/login?workspace=admin` 登录，审核企业、岗位，暂停或恢复企业，查看最近 100 条审核记录。不能审核自己的企业和岗位。请通过可信渠道核验企业及联系人，提交网址和邮箱本身不能证明所有权。

## 首位管理员

先正常注册登录，在 Profile 复制 Account ID。项目根目录执行以下命令，将占位符换成受信任账号的 UUID。

```powershell
dotnet user-secrets set "Portal:AdminIds" "<UUID>" --project backend/src/NZCareerPilot.Api
```

重启开发环境 API 并刷新页面。部署环境使用服务端环境变量 `Portal__AdminIds`。多个 UUID 用英文逗号分隔，设置会替换完整名单。未配置时无人获得管理员权限。移除授权也需要重启 API。

## 资料边界

求职者确认投递后，企业可见姓名、联系邮箱、留言和用户选定的简历文本快照。修改或删除原 CV 不会修改已提交的快照。每个账号对同一岗位只能投递一次。撤回会清空该投递的个人资料字段，保留撤回状态，无法收回企业此前已经复制的内容。企业暂停期间其岗位不再公开，企业无法读取投递。管理员审核接口不提供申请人资料。

## 数据与验证

迁移 `HiringPortals` 新增 companies、openings、submissions、moderation_log，启用 RLS 并关闭客户端直接访问。业务请求经 `/api/v1/portal` 验证身份、归属、状态与版本。并发冲突返回 409，请刷新后重试。

运行 `dotnet test -c Release --filter FullyQualifiedName~JobsApiTests.Portal`。设置 `CAREERPILOT_POSTGRES_TEST=1` 并配置数据库连接可运行真实 PostgreSQL 回滚测试。在 frontend 目录执行 `npm.cmd test -- -g "hiring portals"` 运行模拟 API 的浏览器流程测试。
