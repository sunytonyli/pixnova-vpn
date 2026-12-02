# Pixnova VPN — Codex P0 项目分析任务

> 当前阶段：P0，**只做源码审计与开发规划，不修改业务代码，不启动生产服务**。

## 项目目标
基于 Clash Mi (Flutter + Mihomo) 开发无广告的 iOS / macOS 客户端。**视觉风格必须为纯白极简**：背景 #FFFFFF、卡片 #F6F6F6、主要文字和按钮 #171717、辅助文字 #8E8E93；仅连接状态使用少量绿/红色。不使用深蓝、渐变、霓虹或复杂装饰。

功能目标：VLESS Reality、VLESS WebSocket TLS、二维码和链接导入、中国大陆直连/国外代理、Apple 服务直连、DNS 规则、主备节点优先与健康检测、自动重连。可保留其他操作系统支持，但优先 iPhone 和 Intel/Apple Silicon Mac。

## P0 验证任务
1. 绘制真实的 Flutter、Mihomo、iOS Packet Tunnel / Network Extension、macOS Service Extension 依赖关系，引用源码路径。
2. **首先检查 pubspec.yaml 中 ../libclash-vpn-service/ 与 ../board-service/ 的本地 path 依赖**，说明这些代码从哪里取得、能否在云端重现构建；不要靠猜测替换。
3. 检查 SDK 要求（Flutter >=3.44.0，Dart >=3.12.2）、Apple 编译 / 签名 / VPN entitlement、Intel Mac 支持；记录需要的 macOS runner。
4. 验证 Reality、WS TLS、XHTTP、规则分流、DNS、节点健康检查、自动切换的代码路径及已支持/待开发功能。
5. 盘点 .github 下现有 CI（目前没有 .github/workflows 目录），提出最小 CI 方案，**本阶段不创建可执行工作流**。
6. 核对 GPL-3.0 与第三方组件许可证的再分发要求，保留上游声明；标出未核实之处。
7. 制定按 P1 构建基线→P2 纯白 UI→P3 分流/主备→P4 iOS/macOS CI 与测试 的验收计划。

## 交付文档
- ARCHITECTURE.md
- DEVELOPMENT_PLAN.md
- BUILD.md
- RISK_REPORT.md
- UI_DESIGN_SPEC.md
- AGENTS.md（仅在与现有指令不冲突的前提下）

要求：以真实源码为依据，不确定事项标注 UNVERIFIED；所有修改放独立分支，创建 Draft Pull Request；不得自动合并；不得加入任何真实 VPN UUID、节点凭证、私钥或 Apple 签名信息；不得连接/改动生产 RackNerd VPS。