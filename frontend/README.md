# NZ CareerPilot frontend

在此目录使用 Node.js 24 和 npm。启动后端的方法见[项目说明](../README.md)。

```powershell
npm.cmd ci
npm.cmd run dev
```

打开 [本地前端](http://localhost:5173)。Vite 将 /api 和 /health 转发到 http://localhost:5144。生产部署需配置 HTTPS、同源 API 代理和前端路由回退。数据库连接信息仅由后端持有。

## 使用流程

1. 通过 Create account 注册并按邮箱提示确认，回到登录页。已有账号可直接登录。浏览器只在内存中保存令牌，整页刷新或关闭标签后需要重新登录。Sign out 清空本地会话和缓存，不撤销其他设备的令牌。
2. 在 Dashboard 添加岗位，Jobs 页面支持搜索岗位、公司和描述，筛选地点及状态，按日期、标题或公司排序。当前对 API 返回的全部岗位进行客户端筛选。筛选条件保存在 URL 中。
3. 点击职位名称打开详情。可用状态菜单或看板卡片右上角的拖动手柄记录阶段。切换到 Applied 不会代替用户向雇主提交申请。删除岗位也会删除其投递历史。
4. Profile 可修改显示名。外观支持跟随系统、浅色和深色，偏好保存在本机。AI 匹配和 Career Agent 仅展示尚未开放的说明。

## 测试

```powershell
npm.cmd run build
npm.cmd run lint
npm.cmd run test:unit
npm.cmd test
```

Playwright 默认使用已安装的 Chrome。也可运行 `npx.cmd playwright install chromium` 并设置 `$env:PW_CHANNEL='chromium'`。测试只在 Playwright 中拦截 API，使用独立的测试记录，不发送注册邮件，不写入 Supabase。常规开发和生产构建均调用真实接口。axe 自动扫描覆盖登录页、空白 Dashboard 和岗位页，仍需人工复核屏幕阅读器体验。
