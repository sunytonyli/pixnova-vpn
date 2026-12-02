# Pixnova VPN — 风险与待验证项

更新时间：2026-12-02。文档记录源码检查与 Codex 输出，**未进行 iOS/macOS 成功构建验证**。

| 风险 | 等级 | 当前事实 | 缓解措施 |
| --- | --- | --- | --- |
| `libclash_vpn_service` 无可访问来源 | **阻塞** | 路径 `../libclash-vpn-service/` 缺失；上游已有历史 Issue | 优先向维护者确认源码/授权/提交；没有来源则重新选型 |
| `board_service` 无可访问来源 | **阻塞** | 路径 `../board-service/` 缺失；具体实现未验证 | 检查调用点和原生依赖，取得源代码后评估 |
| VPN 原生扩展可复现性 | **高** | iOS/macOS Extension 项目存在，但不代表完整编译链存在 | macOS runner + Apple 签名/授权真实验证 |
| Flutter SDK 下载 403 | 中高 | Codex 报告代理 CONNECT 返回 403；新环境未复测 | 官方域名和可信镜像授权，SHA-256 校验 |
| 上游许可/供应链 | 高 | 主仓库 GPL-3.0；第三方、缺失组件许可未知 | 审查各依赖许可证、来源、更新和安全性 |
| Linux Clang / GTK3 缺少 | 低（本阶段） | 暂不构建 Linux GUI | 优先 iOS/macOS，不安装无关依赖 |
| 自动故障切换可靠性 | 待验证 | 尚无客户端端到端测试 | 后续加入可复现网络切换测试 |

## 对基础项目的判断

上游公开问题显示同一缺失依赖现象并非首次出现：
- 2025-07：https://github.com/KaringX/clashmi/issues/95
- 2026-06：https://github.com/KaringX/clashmi/issues/466
- https://github.com/KaringX/clashmi/issues/372

部分参与者认为没有公开核心代码，但这属于反馈者陈述，**不能由此直接断定代码永久不公开或存在安全问题**。然而对需要独立二次开发、CI 和安全审计的项目而言，关键源码不可得是严重风险。

## 下一步决策

1. **保持当前 Fork 不动**：不修改代理内核、签名、生产服务器；不借由空实现绕过编译错误。
2. 给上游维护者提出明确的源码/许可/可复现构建请求。
3. 若不能确认两包的合法可用来源与 Apple 构建流程，改为选择完整开源且能构建的 Apple VPN 客户端作为基础（例如检查 sing-box for Apple 的实际授权、功能与维护状况）；不得以 Star 数替代源码完整性验证。
4. 新选型确定前，不启动纯白 UI 重构。

## 当前明确未完成

- Flutter SDK 在云端下载复测：UNVERIFIED
- 两个依赖的来源和 SHA：UNVERIFIED
- iOS 构建：UNVERIFIED
- macOS Intel 构建：UNVERIFIED
- Apple Network Extension 签名/真机运行：UNVERIFIED
