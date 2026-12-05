# ZWRT-Build

![Build Firmware](https://github.com/cheneylaw/ZWRT-Build/actions/workflows/build-firmware.yml/badge.svg)

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **ZX279133 光猫自动编译仓库**。

这里不含任何上游源码，只放「怎么编」和「编哪些插件」。每次构建时实时拉取上游，打上本仓库的配置，产出可直接刷机的 ImmortalWrt 固件。

---

## 这是什么

一个纯配置的构建仓库：

- 源码永远是上游最新（或你指定的某个 ref），不持有副本，不存在 fork 同步冲突
- 插件清单、外部包来源、构建参数全部在这里版本化管理
- 构建产物发布在本仓库的 Releases，按机型分 tag，自动保留最近 3 次

## 这不是什么

- 不是 ZWRT 的分支，不接受上游代码的 PR，上游的 issue 请提到 [fxfall/ZWRT](https://github.com/fxfall/ZWRT/issues)
- 不提供定制编译服务，不保证任何机型/插件组合可用
- 不包含原厂固件备份，刷机前请自行备份

---

## 仓库结构

```
ZWRT-Build/
├── .github/workflows/build-firmware.yml   # 唯一的构建流程
├── plugins.conf                            # 插件清单（会被拷进源码树）
├── packages.extra.conf                     # 上游没有、需要从 GitHub 拉源码的包
├── feeds.extra.conf                        # 可选：额外 feed
├── files/                                  # 可选：覆盖到固件根目录的文件
└── README.md
```

| 文件 | 作用 | 不写会怎样 |
|---|---|---|
| `build-firmware.yml` | 定义编译、打包、发布、清理全流程 | 无法构建 |
| `plugins.conf` | 一行一个包名，`-` 前缀表示强制关闭 | 只编机型默认包 |
| `packages.extra.conf` | `包名 仓库地址 包目录`，从外部仓库拉源码 | 外部插件不可用 |
| `feeds.extra.conf` | 追加 `src-git` feed | 只用上游四个默认 feed |
| `files/` | 直接覆盖到固件根目录（如 `files/etc/config/network`） | 使用上游默认配置 |

同一目录还可以放 `plugins-<机型>.conf`，只对指定机型生效，优先级高于 `plugins.conf`。

---

## 工作方式

```
触发（定时 / 手动）
   │
   ├─ 准备 /mnt 编译盘、安装编译依赖
   ├─ 检出本仓库到 cfg/          ← 拿 plugins.conf 等配置
   ├─ 克隆 fxfall/ZWRT 到 /mnt   ← 拿源码，checkout 到 upstream_ref
   ├─ 拷入 cfg 里的配置清单
   ├─ feeds update && install
   ├─ 应用插件清单 → make defconfig（每个包逐个校验，缺一个就报错退出）
   ├─ 写入版本号（含编译时间戳）
   ├─ make -j$(nproc)（失败自动回落 make -j1 V=s 输出详细错误）
   ├─ 收集产物 → 上传 artifact → 创建 Release
   └─ 清理：每个机型只保留最近 3 次
```

关键点：**插件名写错不会白等一小时**。「应用插件清单」这一步会对每个包做 `grep` 校验，名字不存在或依赖不满足时立刻 `::error::` 并退出，通常 2 分钟内就能看到结果。

---

## 支持的机型

上游 `target/linux/zte/image/` 目前定义了 **13 个机型**，本工作流默认只把这些里的 6 个暴露成可勾选项，其余按需接入。

### 已接入（可直接勾选）

| input | Profile | 机型 | 硬件概况 | 产物 |
|---|---|---|---|---|
| `dev_star_sg350h` | `star_sg350h` | STAR SG350H<br>*兼容 SG351 / SG350 v1.1* | ZX279133，512 MiB；10G XG-PON / 10G-EPON 光口；1×2.5G + 3×1G + USB；`zxboot` 32 MiB kernel1 槽 + 211 MiB UBI | sysupgrade + itb |
| `dev_zte_g7615av5` | `zte_g7615av5` | ZTE ZXHN G7615AV5<br>*测试，未实机验证* | ZX279133，512 MiB；Combo PON（默认 10G XG-PON，支持 GPON / 10G-EPON）；1×2.5G + 3×1G + MT7916 Wi-Fi 6 | sysupgrade + itb |
| `dev_zte_g7615` | `zte_g7615` | ZTE ZXHN G7615<br>*测试，未实机验证* | **ZX279132 四核**，512 MiB；10G XG-PON / 10G-EPON；1×2.5G + 3×1G + USB + MT7916 | **仅 itb**（见下） |
| `dev_zte_f7005mv3` | `zte_f7005mv3` | ZTE ZXHN F7005MV3 | ZX279133，512 MiB；10G XG-PON / 10G-EPON；1×2.5G + 3×1G | sysupgrade + itb |
| `dev_zte_zxslc-sr1010` | `zte_zxslc-sr1010` | ZTE ZXSLC SR1010 | ZX279133，512 MiB；1×2.5G WAN + 4×2.5G LAN（RTL8372N DSA）；128 MiB SPI-NAND 原厂双槽可互切 | sysupgrade + itb |
| `dev_zte_zxslc-sr1010-max` | `zte_zxslc-sr1010-max` | ZTE ZXSLC SR1010 Max | 同上，改为 16 MiB kernel + 106 MiB 单槽 UBI | sysupgrade + itb |

定时构建只编 `star_sg350h` 与 `zte_g7615av5`。

> **G7615 目前不出 `sysupgrade.bin`**：上游 `pon-onus.mk` 里 `IMAGES :=` 被清空，等待社区 webuboot 分区方案定型，现阶段只能出 `initramfs.itb` 做内存引导测试。

### 上游已支持、本工作流未接入

| Profile | 机型 | 备注 |
|---|---|---|
| `cmdc_hx5-9salite` | CMDC HX5-9saLite | OEM F627 V6.0，无 Wi-Fi |
| `skyworth_sk-d840n` | Skyworth SK-D840N | 中国移动无 Wi-Fi ONU，ZX279133 |
| `skyworth_sk-d849n-cu` | Skyworth SK-D849N CU | 联通，带 MT7916 Wi-Fi，测试阶段 |
| `zte_f7015uv3b` | ZTE ZXHN F7015UV3b | 联通无 Wi-Fi 光猫 |
| `zte_f7015tv3` | ZTE ZXHN F7015TV3 | 2026-12-05 新增，上游 README 机型表尚未收录 |
| `zte_f7615uv3b` | ZTE ZXHN F7615UV3b | 联通 FTTR 主网关，带 Wi-Fi，测试阶段 |
| `zte_g7615v2` | ZTE ZXHN G7615V2 | 联通 FTTR 主网关，带 Wi-Fi，测试阶段 |

> 所有带 Wi-Fi 的 PON 机型（G7615、G7615AV5、SK-D849N CU、F7615UV3b、G7615V2）上游均标注为**测试阶段、未实机验证**，刷机前请确认能自行救砖。

### 接入一个新机型

在 `build-firmware.yml` 里改三处，删掉任何一处都会导致勾了不生效：

1. `workflow_dispatch.inputs` 下加一个布尔项，例如 `dev_zte_f7015tv3`
2. `prepare` 步骤的 `env:` 里加 `D7: ${{ inputs.dev_zte_f7015tv3 }}`
3. `prepare` 的 `run:` 里加 `[ "$D7" = "true" ] && list="$list zte_f7015tv3"`

`list` 里写的是 **Target Profile 名**，必须与 `target/linux/zte/image/**/*.mk` 中 `define Device/<名字>` 完全一致。写错不会静默出错，「写入基础配置」那步会用 `grep` 校验并在 2 分钟内报 `机型未生效`。

---

## 怎么触发

**手动**

Actions → 左侧 `Build Firmware` → `Run workflow`，按需勾选：

| 参数 | 说明 |
|---|---|
| `dev_*` | 要编哪些机型，可多选，并行上限 2 |
| `check_only` | 只解析配置不编译，约 2 分钟，用来验证包名 |
| `release` | 编完是否创建 Release（定时触发总是创建） |
| `upstream_ref` | 上游的 ref，默认 `master`，可填分支 / 标签 / commit |

**定时**

默认每两天一次，UTC 偶数日 20:00（北京时间次日 04:00）。改间隔只动一行：

```yaml
  schedule:
    - cron: '0 20 * * *'      # 每天
    # - cron: '0 20 */2 * *'  # 每两天（当前）
    # - cron: '0 20 * * 1'    # 每周一
```

> `schedule` 只认默认分支上的 workflow 文件。

---

## 固定上游版本

不填 `upstream_ref` 就是跟随 `master`，上游推什么就编什么。想复现某次成功的构建，或者上游推了半成品想回退：

```yaml
upstream_ref: '9c7a7060'          # 某个 commit（示例）
upstream_ref: 'master'            # 默认，跟随最新
```

这比 fork + Sync 更直接：不需要合并，不需要解决冲突，只改一个输入。

---

## 产物

**命名**

```
immortalwrt-<版本号>-<时间戳>-zte-zx279133-star_sg350h-squashfs-sysupgrade.bin
immortalwrt-<版本号>-<时间戳>-zte-zx279133-star_sg350h-initramfs.itb
```

`时间戳` 为北京时间 `yymmdd-HHMM`（如 `261205-0430`），同一次构建的版本号会同时写进文件名和 `/etc/openwrt_release`，刷完后在 LuCI 概览页可以对照。

**两种镜像**

| 文件 | 用途 |
|---|---|
| `*-squashfs-sysupgrade.bin` | 系统内升级（LuCI「备份/刷写固件」或 `sysupgrade`） |
| `*-initramfs.itb` | U-Boot / 原厂工具首次刷入、救砖 |

**例外：ZTE G7615 只出 `initramfs.itb`**，上游暂时清空了该机型的 `IMAGES`，等 webuboot 分区方案定型后再恢复 `sysupgrade.bin`。其他机型均为两种齐全。

`initramfs-factory.bin` 已由上游移除（kernel1 槽只有 31.5 MiB，装不下带大插件的 initramfs）。需要救砖场景请自备一份历史 factory 镜像长期保存。

**保留策略**

- Actions artifact：30 天
- Release：每个机型自动保留最近 3 次，更早的连同 dl 缓存一起清理

---

## 刷机

1. 核对机型，确认文件名里的 `DEVICE` 与你的设备一致
2. 备份原厂固件和当前配置（`sysupgrade -b`）
3. `squashfs-sysupgrade.bin` 用于系统内升级；`initramfs.itb` 用于 U-Boot 救砖
4. 刷入后首次登录**立刻修改密码**

默认管理地址 `192.168.1.1`，用户 `root`，密码按上游默认（空）。刷机有风险，务必保留原厂固件备份。

---

## 目前编入的内容

插件清单以 `plugins.conf` 为准，这里只列大类：

- **ZTE 光猫**：`luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-app-zte-iptv`、`zte-pon-tools`、`zte-core`（机型默认）
- **内网穿透**：EasyTier、ZeroTier、Lucky
- **网关**：Lumen（纯 C 轻量网关，Lucky 的替代实现）
- **工具**：ttyd（Web 终端）
- **主题**：Argon、Vantage（含实时仪表盘）、AeroWRT
- **中文界面**：`CONFIG_LUCI_LANG_zh_Hans=y`，已启用包的中文翻译自动跟进来

完整清单在每次 Release 的 `packages-<机型>.txt` 附件里，可逐项核对。

---

## 常见问题

**`::error::插件 'xxx' 在配置里不存在`**

三种可能：包名拼错；所在 feed 没装（检查 `feeds.conf.default`）；包在上游不存在（`upstream_ref` 太旧）。先跑 `check_only` 定位。

**`::error::插件 'xxx' 存在但被关闭了`**

依赖不满足，或与其它包冲突。多为第三方包对内核版本敏感（本仓库是 Linux 7.3）。

**构建一小时才失败在 `target/linux/install`**

多为镜像超出分区槽位。检查是否又把体积大的插件塞进了 initramfs 路径。

**Release 创建 403**

新仓库默认只读。Settings → Actions → General → Workflow permissions 改成 `Read and write permissions`。

**上游改了 feed，缓存里是旧包**

`dl` 缓存 key 不含上游 commit，手动到 Actions → Caches 清一次对应机型的缓存即可。

**想用旧 fork 的产物**

旧 fork 的 Release 不会自动迁移，链接会失效。需要历史版本请提前下载留档。

---

## 致谢

- 源码与补丁：[fxfall/ZWRT](https://github.com/fxfall/ZWRT)
- 上游基线：[ImmortalWrt](https://github.com/immortalwrt/immortalwrt) / [OpenWrt](https://github.com/openwrt/openwrt)
- 主题：[luci-theme-vantage](https://github.com/anothaDev/luci-theme-vantage)
- Lucky：[gdy666/luci-app-lucky](https://github.com/gdy666/luci-app-lucky)

各组件版权归原作者所有，遵循各自的许可证。

---

<sub>本仓库仅存放构建配置。固件按「原样」提供，不对任何设备损坏、数据丢失或法律风险负责。</sub>
