# Tsubasa 定制内核｜Clash Verge Rev 定制版

本分支在 [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) 的基础上，把内置和可升级的 mihomo 内核替换为 [mihomo-tsubasa](https://github.com/zhengxiongzhao/mihomo-tsubasa)，从而可以直接在桌面客户端中使用 `type: tsubasa` 出站。

Tsubasa 协议的服务端要求、节点参数、分享链接写法等见 [mihomo-tsubasa 的 README](https://github.com/zhengxiongzhao/mihomo-tsubasa)。**这是客户端，不提供节点或服务端。**

## 版本与兼容性

| 项目 | 版本 |
| --- | --- |
| Clash Verge Rev 上游基线 | `v2.6.0`，本仓库分支 `feat/tsubasa` |
| 内置内核 | [mihomo-tsubasa](https://github.com/zhengxiongzhao/mihomo-tsubasa) 最新 `mihomo-tsubasa-v*` 发布 |
| Tsubasa 协议库 | [v1.312.25](https://github.com/AFK-in-RL/tsubasa/tree/v1.312.25)，以 mihomo-tsubasa 的 [go.mod](https://github.com/zhengxiongzhao/mihomo-tsubasa/blob/feat/tsubasa/go.mod) 为准 |
| 构建工具链 | Rust `1.101.0`、Node `26.15.1`、pnpm `12.31.0` |

上游 release 为 `v2.6.0`，本分支基于其后的 `dev` 提交，因此安装包内部版本可能显示 `2.6.1`。

## 与上游的差异

| 项目 | 上游 | 本分支 |
| --- | --- | --- |
| 内核来源 | `MetaCubeX/mihomo` | `zhengxiongzhao/mihomo-tsubasa` |
| 构建时下载内核 | 上游 release | fork 的 `version.txt` / `mihomo-tsubasa-v*` 产物 |
| 应用内升级内核 | 上游稳定版 / `Prerelease-Alpha` | fork 的稳定版；Alpha 通道也指向同一发布 |
| 应用内更新 | 上游 updater 源 | 指向本 fork；未发布签名 updater 产物，请到 Releases 手动更新 |
| 自动发布 | 上游 Release Build | 每周五 13:00 检查上游 release，审批后合并到 `feat/tsubasa`，自动构建并发布 `tsubasa-v*` |
| 其它功能 | — | 与上游一致 |

## 下载与安装

请到本仓库的发布页面下载对应安装包：[zhengxiongzhao/clash-verge-rev Releases](https://github.com/zhengxiongzhao/clash-verge-rev/releases)

| 平台 | 架构 | 安装包 |
| --- | --- | --- |
| Windows | x64 / arm64 | NSIS `*-setup.exe` |
| macOS | Intel (x64) / Apple Silicon (arm64) | `.dmg` |
| Linux | x64 / arm64 / armhf | `.deb`、`.rpm` |

这些安装包为未签名构建：

- macOS 首次打开需要移除隔离属性：`xattr -dr com.apple.quarantine "/Applications/Clash Verge.app"`
- Windows 可能会出现 SmartScreen 提示，选择“仍要运行”即可

安装后在内置内核 `verge-mihomo`（界面里显示为 `Mihomo`）即已包含 Tsubasa 出站，无需再替换内核。请确认没有切换到手动下载的上游内核。

## 使用 Tsubasa 节点

节点的字段、服务端要求和分享链接格式以 [mihomo-tsubasa README](https://github.com/zhengxiongzhao/mihomo-tsubasa) 为准。最简配置示例：

```yaml
proxies:
  - name: TS-01
    type: tsubasa
    server: 203.0.113.10
    port: 15300
    password: 'replace-with-a-long-random-password'
    udp: true
```

客户端界面用法和通用功能（配置增强、TUN、WebDAV 等）见 [上游文档](https://clash-verge-rev.github.io/)。

## 开发与构建

安装好 Tauri 的前置依赖后，在本仓库根目录执行：

```shell
pnpm i
pnpm run prebuild        # 会从 zhengxiongzhao/mihomo-tsubasa 下载对应平台内核
pnpm dev
```

`pnpm run prebuild` 默认获取最新内核；`pnpm dev` 在调试模式下运行，配置目录隔离在 `.dev`。

本地构建未签名安装包（关闭 updater 签名产物）：

```shell
pnpm build --config src-tauri/tauri.fork.conf.json
```

## 常见问题

| 现象 | 先检查什么 |
| --- | --- |
| 不认识 `type: tsubasa` | 确认使用的是本 fork 的安装包，且实际运行的 `verge-mihomo` 内核来自 mihomo-tsubasa。 |
| 节点连接失败 / 握手超时 | 按 [mihomo-tsubasa README](https://github.com/zhengxiongzhao/mihomo-tsubasa) 检查服务端 `-streams`、端口、密码、防火墙和 `transport` 设置。 |
| macOS 提示应用已损坏 | 执行 `xattr -dr com.apple.quarantine "/Applications/Clash Verge.app"`，安装包未签名。 |
| 应用内检查更新没有新版本 | 本 fork 指向自己的更新源且未发布签名 updater 产物，请到 Releases 页面手动下载新包。 |
| 内核升级来源不对 | 应用内“升级内核”会读取 mihomo-tsubasa 的 `version.txt` 并从其 release 下载；版本号形如 `mihomo-tsubasa-v1.19.36.1` 属正常。 |
| 上游有新版本却没自动合并 | 每周五 13:00 触发同步，需在 Actions 的 `Sync Upstream Release` 运行中手动批准后才会合并和发布。 |

## 来源与许可

本项目基于 [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev)，采用 [GPL-3.0](LICENSE)。内置内核基于 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)（GPL-3.0）和 [Tsubasa](https://github.com/AFK-in-RL/tsubasa)（[PolyForm Noncommercial 1.0.0](https://github.com/AFK-in-RL/tsubasa/blob/v1.312.25/LICENSE)），仅限非商业用途。分发前请核实两者的许可兼容性和授权要求。

本项目为非官方定制分支，与 Clash Verge Rev、MetaCubeX 及 Tsubasa 官方无关。上游 `mihomo` 声明非关联下游项目不得在其名称中使用 `mihomo`，请留意相关限制。
