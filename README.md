# fish for TerraMaster TOS

在终端运行 fish，使用带有自动建议和 Tab 补全的交互式 Shell。上游开发者为 fish-shell contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）和 `SHA256SUMS`，核对摘要后在应用中心手动安装，也可从应用中心卸载。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-fish/releases)

```sh
fish
string upper alpha
```

运行 `fish` 进入子 Shell，运行 `exit` 返回原 Shell。

## 上游与许可证

安装包使用 soarpkgs 固定清单的上游 Linux 可执行文件，并附有许可证。 [上游项目](https://github.com/fish-shell/fish-shell) · [对应版本源码](https://github.com/fish-shell/fish-shell/tree/4.9.3) · [源码归档](https://github.com/fish-shell/fish-shell/archive/refs/tags/4.9.3.tar.gz)
