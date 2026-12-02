# Pixnova VPN — 构建基线与阻塞记录

状态：**BLOCKED / 未完成编译**。基于 `main` 提交 `c534ddf` 的 Codex 调查结果整理；本文件的提交不代表运行过构建或验证成功。

## 1. 两个缺失的本地依赖

`pubspec.yaml` 使用以下 `dependency_overrides`，其中两个同级目录未随 Fork 提供：

| Dart 包 | 本地路径 | 上游配置中注释的仓库线索 |
| --- | --- | --- |
| `libclash_vpn_service` | `../libclash-vpn-service/` | `KaringX/libclash-vpn-service` |
| `board_service` | `../board-service/` | `KaringX/board-service` |

Codex 调查称 `pubspec.lock` 里的依赖版本为 `0.12.15`。**版本号不等于可复现的 Git 提交 SHA**。这两个路径当前不存在，公开线索未定位到可获取的完整源码，禁止凭空创建占位依赖、修改锁文件掩盖错误，或声称应用已经可编译。

上游也有相关公开反馈：
- https://github.com/KaringX/clashmi/issues/95
- https://github.com/KaringX/clashmi/issues/466
- https://github.com/KaringX/clashmi/issues/372

这些 Issue 不能单独证明项目永久闭源；但在来源不明之前，构建仍然阻塞。

## 2. 上游历史调查（在可执行环境中执行）

```bash
git rev-parse --is-shallow-repository
git log --all -p -G 'libclash[-_]vpn[-_]service|board[-_]service' \
  -- README.md pubspec.yaml pubspec.lock
git ls-remote https://github.com/KaringX/clashmi.git HEAD
curl -fsSL https://raw.githubusercontent.com/KaringX/clashmi/HEAD/pubspec.yaml
```

如取得维护者确认的真实代码仓库及精确 SHA，再将依赖检出到指定目录，核对实际 Dart 包名、版本、iOS/macOS 原生构建依赖、Git LFS、子模块和生成脚本。不能依据注释猜测可下载地址。

## 3. Flutter SDK

项目清单当前要求 Flutter >=3.44.0、Dart >=3.12.2 <4.0.0。Codex 反馈其 Linux 云开发环境下载安装 Dart/Flutter SDK 时遇到 HTTP 403，后续环境离线，**尚未重新测试**。

官方安装归档：https://docs.flutter.dev/install/archive

官方发布清单：https://storage.googleapis.com/flutter_infra_release/releases/releases_macos.json

中国网络环境参考：https://docs.flutter.dev/community/china

只能使用可核验的官方发布版或可信镜像，保留 TLS 证书检查，并核对独立取得的官方 SHA-256；不要将下载成功与构建成功混为一谈。

## 4. 苹果平台编译计划（尚未执行）

必须先恢复真实依赖，并获得合适版本的 Xcode 和 Apple SDK。目标优先为 iOS / macOS，Linux Clang / GTK3 构建暂时搁置。

```bash
xcodebuild -version
flutter --version
flutter doctor -v
flutter pub get --enforce-lockfile
flutter build ios --debug --simulator --no-pub
flutter build macos --debug --no-pub
```

这些命令是待执行的检查步骤，不是已通过的测试。Network Extension 的签名、权限和 VPN 隧道运行需要额外的真机验证。

## 5. 验收门槛

P1 开始前必须先确认两个本地依赖的授权与可访问来源；确认无法获得时应重新评估基础仓库，而非强行在当前仓库开发 UI。
