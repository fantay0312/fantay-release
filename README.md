# Fantay

Fantay 是一个原生桌面 AI 智能体工作区。这个仓库只发布安装包和应用内更新文件，源码暂未公开。

## 下载

最新版本在 [Releases](https://github.com/fantay0312/fantay-release/releases/latest)，也可以从 [tokentosea.com/fantay](https://tokentosea.com/fantay/) 下载（中国大陆网络更快）。

| 系统 | 芯片 | 文件 |
| --- | --- | --- |
| macOS 14 及以上 | Apple 芯片 | `Fantay-<版本>-macos-arm64.dmg` |
| macOS 14 及以上 | Intel | `Fantay-<版本>-macos-x64.dmg` |
| Windows 10 及以上 | x64 | `Fantay-<版本>-windows-x64-setup.exe` |
| Windows 11 | ARM64 | `Fantay-<版本>-windows-arm64-setup.exe` |
| Linux | x64 | `Fantay-<版本>-linux-x64.tar.gz` |
| Linux | ARM64 | `Fantay-<版本>-linux-arm64.tar.gz` |

某个系统的文件不在最新版本里，说明该系统的这一版还在构建或没有发布，请到更早的版本里取。

## 版本号

版本号是「年份.月日.当日序号」：`26.1206.1` 是 2026 年 12 月 6 日的第 1 个版本，`27.0101.1` 是 2027 年 1 月 1 日的第 1 个版本。

## 应用内更新

应用在「设置 → 关于」检查更新，更新渠道可选 TokenToSea 或 GitHub，默认按网络所在地区自动选择。更新优先下载增量包，只取两个版本之间变化的部分。

其余文件供应用内更新使用，不需要手动下载：`*.bundle.tar.gz` 是完整更新包，`*.patch.tar.gz` 是增量包，`*.tree.json` 是文件清单，`update-<系统>.json` 与 `.sig` 是带签名的更新说明。

Linux 版解压后运行 `fantay-rust/install.sh`，会装到 `~/.local/lib/fantay-rust` 并加入应用菜单；需要 WebKitGTK 4.1 与 GTK 3（Ubuntu 22.04 及以上）。
