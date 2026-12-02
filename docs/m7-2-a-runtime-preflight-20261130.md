> 2026-12-02 状态补录：用户已决定停止该 TEST 路径。以下保留原始检查记录，当前下一步见 [status.md](status.md)。

# M7.2.A 执行前检查 — 2026-11-30

## 已验证

- SMO Analytics - Dev 工作区可访问，Data Collection 文件夹可列出 Load_SMO_Data、SMO_Optimization_Scanner、SMO_Scanner_Environment。
- 本地源码支持 user、测试用直接 SPN 凭据及 Key Vault 模式。无 Key Vault 不构成用户身份 POC 的阻塞。
- 官方 Admin Groups AddUserAsAdmin / DeleteUserAsAdmin 提供工作区授权及撤权操作，委托用户要求 Fabric administrator 和 Tenant.ReadWrite.All。浏览器登录本身尚不能证明 Notebook 获取的 token 具备该 scope。
- 目标 workspace 当前不可访问是预期授权前基线。

## 运行阻塞

从工作区可见链接打开 Deploy_SMO_Analytics 后，Notebook 应用显示：Sorry, we couldn't find that artifact. It may have been deleted or you may not have access to view it. 刷新一次后相同。
打开 SMO_Optimization_Scanner 的工作区可见链接也出现相同错误。
尚未确认原因，不能推断为目标 workspace 权限或 SPN 权限问题。

## 执行结果

授权 API 尚未调用，扫描尚未启动，本轮没有新增待撤销权限。
需先恢复执行工作区 Notebook 的正常打开，再验证管理员 token、授权前快照、临时授权、扫描及 finally 撤权。

## 官方资料

- https://learn.microsoft.com/en-us/rest/api/power-bi/admin/groups-add-user-as-admin
- https://learn.microsoft.com/en-us/rest/api/power-bi/admin/groups-delete-user-as-admin
