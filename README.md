# ZeroWrt packages feed

社区维护的软件包（应用、内核模块与库），以及 ZeroWrt 定制软件包。

本仓库是 [ZeroWrt](https://github.com/zerowrt) 组织的 `packages` feed，基于官方 OpenWrt 25.12.7 钉版 feed，在其之上叠加 ZeroWrt 定制提交。默认分支为 `zerowrt-25.12`，跟随官方 25.12.x 小版本合并更新。

## 使用

在 OpenWrt/ZeroWrt 构建树的 `feeds.conf.default`（或 `feeds.conf`）中加入：

```
src-git packages https://github.com/zerowrt/packages.git;zerowrt-25.12
```

然后更新并安装本 feed 的全部软件包定义：

```sh
./scripts/feeds update packages
./scripts/feeds install -a -p packages
```

## 说明

- 官方基线之上的定制内容见本分支提交历史。
- 问题反馈与交流请到 ZeroWrt 组织主页：https://github.com/zerowrt

## 许可证

见 [LICENSE](LICENSE) 文件。
