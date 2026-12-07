# homeproxy-build

用 ImmortalWrt SDK 云编译 [VIKINGYFY/packages](https://github.com/VIKINGYFY/packages) 里的 HomeProxy，输出可直接安装的 APK。

- 目标架构：`aarch64_cortex-a53`（mediatek filogic，APKv3 格式）
- 适用固件：ImmortalWrt 24.10+ / snapshot（apk 包管理器），如 Super Gateway S20P
- 上游：`sing-box` + `luci-app-homeproxy` + 中文语言包，全部取自 VIKINGYFY 的维护分支

## 下载

固定文件名，每次成功构建覆盖旧文件：

- [sing-box.apk](https://github.com/estasweetz189-pixel/homeproxy-build/releases/download/latest/sing-box.apk)
- [luci-app-homeproxy.apk](https://github.com/estasweetz189-pixel/homeproxy-build/releases/download/latest/luci-app-homeproxy.apk)
- [luci-i18n-homeproxy-zh-cn.apk](https://github.com/estasweetz189-pixel/homeproxy-build/releases/download/latest/luci-i18n-homeproxy-zh-cn.apk)

Release 页面：<https://github.com/estasweetz189-pixel/homeproxy-build/releases/tag/latest>

每次构建同时保留 Actions Artifact（`homeproxy-apk`，仅保留 90 天）。

## 安装

把三个 APK 传到路由器 `/tmp`，逐条执行：

```
apk add --allow-untrusted /tmp/sing-box.apk
apk add --allow-untrusted /tmp/luci-app-homeproxy.apk
apk add --allow-untrusted /tmp/luci-i18n-homeproxy-zh-cn.apk
```

装完刷新 LuCI，在「服务 → HomeProxy」里配置。升级时重复同样命令即可覆盖。

## 构建机制

- 手动触发：Actions → `Build HomeProxy APK (VIKINGYFY)` → Run workflow
- 定时触发：每周五 10:00（CST，cron `0 2 * * 5`）
- 定时任务先比对 `VIKINGYFY/packages` main 的 commit 与 `state/VIKINGYFY_packages.commit`，没有新提交就直接跳过，不浪费构建时间；构建成功后自动回写该文件
- 手动触发无条件编译

## 源码补丁

`VIKINGYFY/packages` 默认从 SagerNet 拉取 GeoIP 规则集（`geoip-cn.srs`）。本仓库在编译前自动打补丁，改用 Loyalsoldier 的规则集：

| 文件 | 原值 | 替换为 |
| --- | --- | --- |
| `root/etc/homeproxy/scripts/update_resources.sh` | `cdn.jsdelivr.net/gh/SagerNet/sing-geoip@rule-set/geoip-cn.srs` | `cdn.jsdelivr.net/gh/Loyalsoldier/geoip@release/srs/cn.srs` |
| 同上 | `github.com/SagerNet/sing-geoip/releases/latest` | `github.com/Loyalsoldier/geoip/releases/latest` |
| `root/usr/share/rpcd/ucode/luci.homeproxy` | `cdn.jsdelivr.net/gh/SagerNet/sing-geoip@rule-set/geoip-cn.srs` | `cdn.jsdelivr.net/gh/Loyalsoldier/geoip@release/srs/cn.srs` |

补丁步骤在每个文件里 `grep -q Loyalsoldier` 校验，任何一处没替换成功都会让 workflow 直接失败，不会带着旧源继续编译。

## 目录

```
.github/workflows/build.yml   # 完整构建流程：下载 SDK、换源、打补丁、编译、发布
state/VIKINGYFY_packages.commit  # 上次成功构建对应的上游 commit（自动生成）
```

## 说明

本项目只做打包，不改上游功能代码。HomeProxy、sing-box 的版权与许可归各自上游作者所有。
