> 2026-12-02 状态补录：用户已决定停止该 TEST 路径。以下保留原始检查记录，当前下一步见 [status.md](status.md)。

# M7.2.A — SPN Scanner POC

## 2026-11-30 测试进展

- 用户确认 M7.1 核心需求已确定，进入 Track C 的 SPN Scanner POC。
- 执行工作区为 SMO Analytics - Dev，ID `cc9ce2d3-5e27-47e3-9e69-06cf7324dbb4`，已在登录后的 Fabric 首页看到。
- 用户提供目标用户 `zeon@zeon365.onmicrosoft.com`，目标 workspace ID `80f3fbdf-eced-4e09-bdab-2e04a1499adc`。
- 用户提供已注册应用 SMO demo，client ID `980ae4d1-d7df-43a8-b7ea-712bcadd023a`。应用配置尚未核验。
- 当前浏览器管理员会话访问目标工作区时，Fabric 明确显示 Sorry, you don't have access to that group，并返回个人工作区。此观察仅说明当前交互账号的工作区访问状态，不能据此判断 SPN 权限。
- 尚未授予权限，尚未执行 SPN 身份验证或模型扫描。
- 当前分支中未检索到 M7.1 / M7.2 / Track C 需求文档，需将用户确认的需求补充为可执行测试约束。

## 后续验证

1. 核验 TEST tenant、应用 service principal、现有凭据引用和允许 SPN 调用的租户设置。
2. 确定目标模型 ID 和扫描所需的最小权限，记录授权前状态。
3. 在实际授权操作前确认具体权限范围，执行授权、SPN 扫描、撤权与撤权后访问验证。
4. 保存非敏感运行证据和结果。凭据和客户数据不得进入 Git。
