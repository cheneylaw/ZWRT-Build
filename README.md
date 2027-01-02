# ZWRT-Build

![Build Firmware](https://github.com/cheneylaw/ZWRT-Build/actions/workflows/build-firmware.yml/badge.svg)

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **ZX279133 / ZX279132 光猫自动编译仓库**。

这里不含任何上游源码，只放「怎么编」和「编哪些插件」。每次构建时实时拉取上游，打上本仓库的配置，产出可直接刷机的 ImmortalWrt 固件。

---

## 这是什么

一个纯配置的构建仓库：

- 源码永远是上游最新（或你指定的某个 ref），不持有副本，不存在 fork 同步冲突
- 插件清单、外部包来源、构建参数全部在这里版本化管理
- 构建产物发布在本仓库的 Releases，按机型分 tag，自动保留最近 5 次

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
├── prebuilt/                               # 预编译包：原始 APK + 解包后的本地包
│   ├── Prism-RS-WZFX-2.0.0-r121.apk        #   Prism-RS 原始 APK（留档/更新来源）
│   └── pig/                                #   本地包（Makefile + files/，编进固件）
└── README.md
```

| 文件 | 作用 | 不写会怎样 |
|---|---|---|
| `build-firmware.yml` | 定义编译、打包、发布、清理全流程 | 无法构建 |
| `plugins.conf` | 一行一个包名，`-` 前缀表示强制关闭 | 只编机型默认包 |
| `packages.extra.conf` | `包名 仓库地址 包目录`，从外部仓库拉源码 | 外部插件不可用 |
| `feeds.extra.conf` | 追加 `src-git` feed | 只用上游四个默认 feed |
| `files/` | 直接覆盖到固件根目录（如 `files/etc/config/network`） | 使用上游默认配置 |
| `prebuilt/` | 预编译包目录（`prebuilt/<包名>/` 含 Makefile 与 files/），构建前拷入 `package/` | 未启用预编译插件 |

同一目录还可以放 `plugins-<机型>.conf`，只对指定机型生效，优先级高于 `plugins.conf`。

---

## 工作方式

```
触发（定时 / 手动）
   │
   ├─ 准备 /mnt 编译盘、安装编译依赖（check_only 跳过安装依赖）
   ├─ 检出本仓库到 cfg/          ← 拿 plugins.conf 等配置
   ├─ 克隆 fxfall/ZWRT 到 /mnt   ← 拿源码，checkout 到 upstream_ref，记录 commit
   ├─ 拷入 cfg 里的配置清单
   ├─ 恢复 dl + ccache 共享缓存（check_only 跳过）
   ├─ feeds update && install
   ├─ 追加外部插件（同一仓库只 clone 一次）
   ├─ 追加预编译包（prebuilt/<包名>/ → package/<包名>）
   ├─ 写入基础配置并按 Device profile 自动识别 subtarget（zx279133 / zx279132）
   ├─ 应用插件清单 → make defconfig（每个包逐个校验，缺一个就报错退出）
   ├─ 写入版本号（含编译时间戳）
   ├─ make download && make -j$(nproc)（启用 ccache，失败自动回落 make -j1 V=s）
   ├─ 按运行编号轮换一个机型任务保存 dl + ccache 共享缓存
   ├─ 收集产物 → 上传 artifact → 创建 Release
   └─ 清理：每个机型只保留最近 5 次，共享缓存只保留最近 1 份
```

关键点：**插件名写错不会白等一小时**。「应用插件清单」这一步会对每个包做 `grep` 校验，名字不存在或依赖不满足时立刻 `::error::` 并退出。`check_only` 模式会跳过编译依赖安装和 `dl + ccache` 共享缓存恢复，只保留上游 clone、feeds 与外部插件准备，通常 2~5 分钟就能出结果——仍远好过等一小时编译完才失败。

---

## 支持的机型

上游 `fxfall/ZWRT @ master` 的 README 支持矩阵目前列出 **40 个机型 Profile**（状态：🟢 已验证 20、🟡 部分可用 6、🔵 测试中 10、🧪 仅内存版 4）；上游正文说明 `target/linux/zte/` 共有 **69 个 `.mk` Profile**（含 `-nowifi` 变体），另含 `ZX279131`/`ZX279128` 独立目标。

本仓库工作流已接入其中 **19 个常用 ZX279133 / ZX279132 Profile**（均为 `workflow_dispatch` 勾选项），默认勾选前四台（SG350H / G7615 / F7005MV3 / G7615AV5），一次构建全出这四台；其余按需点开。

| 默认 | input | Profile | 机型 | 上游状态 | 产物 |
|:---:|---|---|---|---|---|
| ✅ | `dev_star_sg350h` | `star_sg350h` | STAR SG350H<br>*兼容 SG351 / SG350 v1.1* | 🟢 已验证 | sysupgrade + itb |
| ✅ | `dev_zte_g7615` | `zte_g7615` | ZTE ZXHN G7615<br>*ZX279132，Syzygy 双 UBI；刷闪存前需先刷 Syzygy U-Boot* | 🔵 测试中 | sysupgrade + itb |
| ✅ | `dev_zte_f7005mv3` | `zte_f7005mv3` | ZTE ZXHN F7005MV3<br>*移动版* | 🟢 已验证 | sysupgrade + itb |
| ✅ | `dev_zte_g7615av5` | `zte_g7615av5` | ZTE ZXHN G7615AV5<br>*FTTR 主网关* | 🟢 已验证 | sysupgrade + itb |
| | `dev_zte_f7005tv3` | `zte_f7005tv3` | ZTE ZXHN F7005TV3<br>*电信版* | 🟢 已验证 | sysupgrade + itb |
| | `dev_cmdc_hx5-9salite` | `cmdc_hx5-9salite` | CMDC HX5-9saLite<br>*OEM F627 V6.0* | 🟢 已验证 | sysupgrade + itb |
| | `dev_skyworth_sk-d840n` | `skyworth_sk-d840n` | Skyworth SK-D840N<br>*移动版，无 Wi-Fi* | 🟢 已验证 | sysupgrade + itb |
| | `dev_skyworth_sk-d849n-cu` | `skyworth_sk-d849n-cu` | Skyworth SK-D849N CU<br>*联通版，默认未勾无线包* | 🔵 测试中 | sysupgrade + itb |
| | `dev_zte_f7015uv3b` | `zte_f7015uv3b` | ZTE ZXHN F7015UV3b<br>*联通版* | 🔵 测试中 | sysupgrade + itb |
| | `dev_zte_f7015tv3` | `zte_f7015tv3` | ZTE ZXHN F7015TV3<br>*电信版，部分指示灯待核对* | 🟡 部分可用 | sysupgrade + itb |
| | `dev_zte_f7615uv3b` | `zte_f7615uv3b` | ZTE ZXHN F7615UV3b<br>*联通 FTTR，下行 FTTR 口暂未适配* | 🔵 测试中 | sysupgrade + itb |
| | `dev_zte_f7615mv3` | `zte_f7615mv3` | ZTE ZXHN F7615MV3<br>*移动版* | 🟢 已验证 | sysupgrade + itb |
| | `dev_zte_f7615mv30` | `zte_f7615mv30` | ZTE ZXHN F7615MV30<br>*移动版* | 🟢 已验证 | sysupgrade + itb |
| | `dev_zte_f7615tv3-4m` | `zte_f7615tv3-4m` | ZTE ZXHN F7615TV3 (4M)<br>*4 MiB 校准分区，与 2M 版不可混刷* | 🟢 已验证 | sysupgrade + itb |
| | `dev_zte_g7615v2` | `zte_g7615v2` | ZTE ZXHN G7615V2<br>*联通 FTTR* | 🔵 测试中 | sysupgrade + itb |
| | `dev_zte_g7715v5` | `zte_g7715v5` | ZTE ZXHN G7715V5<br>*持久化 NAND/PON/USB 正常，Wi-Fi 7 QCN9224 与下行 FTTR 待修复* | 🟡 部分可用 | sysupgrade + itb |
| | `dev_zte_g301` | `zte_g301` | ZTE ZXHN G301<br>*ZX279132，Syzygy 双 UBI；刷闪存前需先刷 Syzygy U-Boot* | 🟢 已验证 | sysupgrade + itb |
| | `dev_zte_zxslc-sr1010` | `zte_zxslc-sr1010` | ZTE ZXSLC SR1010<br>*工作流未提供外部引导文件，按上游默认仅出内存版* | 🟢 已验证 | **仅 itb** |
| | `dev_zte_zxslc-sr1010-max` | `zte_zxslc-sr1010-max` | ZTE ZXSLC SR1010 Max<br>*单槽合并布局* | 🟢 已验证 | sysupgrade + itb |

定时构建编 `star_sg350h` + `zte_g7615` + `zte_f7005mv3` + `zte_g7615av5`，四台并行、一次出齐；面板前四台就是这四台。

### 上游已支持、本工作流暂未接入的机型

以下机型上游 `master` 已提供 Device Profile，但尚未在 `workflow_dispatch` 中提供勾选项；需要时可按下方「接入一个新机型」加入：

- 🟢 已验证：`skyworth_sk-d840l`（SK-D840L）、`star_sg651h`（SG651H）、`skyworth_sk-d847n`（SK-D847N）、`zte_g7615a`（G7615A，ZX279132）、`zte_g7716v6`（G7716V6）、`cmdc_hx5-fm1pro`（CMDC HX5-FM1Pro，ZX279132）、`skyworth_sk-d849n-cm`（SK-D849N CM）、`cmcc_fxm6000`（FXM6000）
- 🟡 部分可用：`zte_zxslc-sr7420`（问天 BE7200 MAX / SR7420，需外部引导文件）、`zte_zxhn-z500`（ZXHN Z500，`zx279128` 独立目标）、`zte_hx5_fm1pro`（HX5-FM1Pro，ZX279132，需 BootWeb/第三方引导）、`cmdc_dcmg150`（DCMG150）
- 🔵 测试中：`skyworth_sk-d841n`（SK-D841N）、`zte_f7015mv3`（F7015MV3）、`zte_f7615tv3`（F7615TV3）、`skyworth_sk-d849l`（SK-D849L）、`zte_g7615tv2`（G7615TV2）
- 🧪 仅内存版（仅 `initramfs.itb`）：`zte_g7611v2`（G7611V2）、`star_sg659hz`（SG659HZ）、`zte_g100s-17n3`（G100S/G100P-17N3 512M 闪存版）、`ruijie_t60g`（Ruijie T60G，`zx279131` 独立目标）

> **G7615 V1 / G301 刷机提示**：上游当前标记为 🔵 测试中 / 🟢 已验证，均采用 Syzygy 双 UBI 持久化方案；原厂 U-Boot 可以 TFTP 跑内存版，刷入闪存需先刷现代 Syzygy U-Boot。刷前请确认能自行救砖并保留原厂固件备份。
>
> **F7615TV3 4M 刷机提示**：F7615TV3 存在 2 MiB 与 4 MiB 两种校准分区布局，`zte_f7615tv3-4m` 仅适用于 4 MiB 版本（`parameter tags` 4M @0x500000、`wlan` 4M @0x900000），与 `zte_f7615tv3` 的镜像不可混刷；刷前请用 `cat /proc/mtd` 核对分区。
>
> **带 Wi-Fi 光猫状态**：G7615AV5、F7615MV3、F7615MV30 已实机验证；G7715V5 部分可用（QCN9224 Wi-Fi 7 与下行 FTTR 仍待修复）；G7615、G7615V2、F7615UV3b、SK-D849N CU 仍为测试中；F7615TV3（2M 版）、G7615TV2、SK-D849L 等上游已支持但本工作流暂未接入；F7615TV3 4M 版与 G301 本次已加入。
>
> **G7715V5 持久化 NAND 提示**：已产出 `sysupgrade.bin` + `initramfs.itb`，采用 16 MiB kernel + 217 MiB 全 UBI 布局，会覆盖原厂 `kernel2/rootfs2` 等分区，已无原厂双系统后路，刷前务必备份原厂固件。

### 接入一个新机型

上游加了新机型时，在 `build-firmware.yml` 里改三处，缺一处就会“勾了不生效”：

1. `workflow_dispatch.inputs` 下加一个布尔项，例如 `dev_zte_xxx`
2. `prepare` 步骤的 `env:` 里加 `D20: ${{ inputs.dev_zte_xxx }}`（当前 D1~D19 已被占用）
3. `prepare` 的 `run:` 里加 `[ "$D20" = "true" ] && list="$list zte_xxx"`

`list` 里写的是 **Target Profile 名**，必须与 `target/linux/zte/image/**/*.mk` 中 `define Device/<名字>` 完全一致。写错不会静默出错，「写入基础配置」那步会用 `grep` 校验并在 2 分钟内报 `机型未生效`。

### 关于输入页的排版

GitHub 的 Run workflow 面板是按 input 顺序竖排的一列，无法分组或折叠。所以这里的做法是：

- 按「默认勾选 → 其他光猫 → 路由器 → 开关」排序，常用的永远在最上面
- description 全部压到一行以内（`SG350H · 211M UBI` 这种），避免每个选项占三行
- 产品名放 description，Profile 名放 README，面板里保持干净

---

## 怎么触发

**手动**

Actions → 左侧 `Build Firmware` → `Run workflow`，按需勾选：

| 参数 | 默认 | 说明 |
|---|:---:|---|
| `dev_*` | 前四台 | 要编哪些机型，可多选，并行上限 4 |
| `release` | ✅ | 编完创建 Release；定时触发总是创建 |
| `check_only` | ⬜ | 只验证配置不编译，约 2~5 分钟，用来验证包名 |
| `upstream_ref` | 留空 | 上游的 ref，可填分支 / 标签 / commit；留空时用 `vars.UPSTREAM_REF` 或 `master` |

只想验证配置时勾 `check_only` 即可，编译、上传 artifact 和 Release 都会自动跳过（不需要再手动关 `release`）。

一个机型都不勾会直接 `::error::` 退出，不会偷偷回落到默认四台（回落只对定时触发生效）。

**定时**

默认每天两次，北京时间 **09:07** 和 **21:07**：

```yaml
  schedule:
    - cron: '7 21 * * *'
      timezone: "Asia/Shanghai"
    - cron: '7 9 * * *'
      timezone: "Asia/Shanghai"
```

改间隔只动这个 block：

```yaml
    - cron: '7 21 * * *'        # 每天 21:07（当前）
    - cron: '7 21 */3 * *'      # 每 3 天 21:07
    - cron: '7 21 * * 1'        # 每周一 21:07
```

三个要点：

- `timezone` 填 IANA 时区名（`Asia/Shanghai`），cron 按该时区解释，**不用再自己换算 UTC**。如果哪天发现任务晚了 8 小时，先检查 `timezone`，别急着手动减 8。
- 分钟故意写 `7` 而不是 `0`：整点是 `schedule` 最拥堵的时刻，容易被延迟几分钟甚至直接丢弃。
- 写两条是为了容错：某一条被高负载丢弃时，另一条当天还有机会兜住。
- `schedule` 只认默认分支上的 workflow 文件。

---

## 固定上游版本

不填 `upstream_ref` 时，定时触发会优先读取仓库变量 `UPSTREAM_REF`（Settings → Secrets and variables → Actions → Variables），变量未设置则跟随 `master`，上游推什么就编什么。手动触发可在 `upstream_ref` 输入框直接覆盖。想复现某次成功的构建，或者上游推了半成品想回退：

```yaml
upstream_ref: '9c7a7060'          # 某个 commit（示例）
upstream_ref: 'master'            # 跟随最新
```

这比 fork + Sync 更直接：不需要合并，不需要解决冲突，只改一个输入或仓库变量。每次 Release 的发布说明都会记录本次实际构建的上游短 commit 与 ref。

---

## 产物

**命名**

```
immortalwrt-<版本号>-<时间戳>-zte-zx279133-star_sg350h-squashfs-sysupgrade.bin
immortalwrt-<版本号>-<时间戳>-zte-zx279133-star_sg350h-initramfs.itb
```

`时间戳` 为北京时间 `yymmdd-HHMM`（如 `261205-2130`），同一次构建的版本号会同时写进文件名和 `/etc/openwrt_release`，刷完后在 LuCI 概览页可以对照。`ZX279132` 机型（如 `zte_g7615`）的目录与文件名前缀为 `zte-zx279132`。

**两种镜像**

| 文件 | 用途 |
|---|---|
| `*-squashfs-sysupgrade.bin` | 系统内升级（LuCI「备份/刷写固件」或 `sysupgrade`） |
| `*-initramfs.itb` | U-Boot / 原厂工具首次刷入、救砖 |

**例外：`zte_zxslc-sr1010` 因工作流未提供外部引导文件，按上游默认只出 `initramfs.itb`**；其余已接入机型（含 `F7615MV3`、`G7615`、`G7715V5`、`SR1010 Max`）均为两种齐全。

`initramfs-factory.bin` 已由上游移除（kernel1 槽只有 31.5 MiB，装不下带大插件的 initramfs）。需要救砖场景请自备一份历史 factory 镜像长期保存。

**保留策略**

- Actions artifact：30 天，每个机型保留最近 5 次
- Release：每个机型自动保留最近 5 次
- Actions 缓存：所有机型共享一份 `dl + ccache` 缓存，只保留最近 1 份；ccache 容量上限 6G；旧版按机型拆分的 `dl-*` / `ccache-*` 缓存会被自动清理

---

## 刷机

1. 核对机型，确认文件名里的 `DEVICE` 与你的设备一致
2. 备份原厂固件和当前配置（`sysupgrade -b`）
3. `squashfs-sysupgrade.bin` 用于系统内升级；`initramfs.itb` 用于 U-Boot 救砖
4. 刷入后首次登录**立刻修改密码**

默认管理地址 `192.168.1.1`，用户 `root`，密码按上游默认（空）。刷机有风险，务必保留原厂固件备份。

**G7615 V1 补充**：上游已恢复 PCIe/Wi-Fi 与 `sysupgrade.bin`，但 G7615 V1 目前仍属上游测试/未实机验证机型。刷前做好救砖准备，刷入后首次登录立即修改密码并保留一份 `sysupgrade -b` 的配置备份。

---

## 目前编入的内容

插件清单以 `plugins.conf` 为准，当前实际启用的内容包括：

- **ZTE 光猫（机型默认）**：`luci-app-zte-pon`、`luci-app-zte-sqm`、`npu-qos`、`sqm-npu-policy`（NPU 硬件整形，Smart SQM v5，含 USB WAN 自动选择与热插拔）、`zte-pon-tools`、`zte-core`
- **ZTE 专用功能**：`luci-app-zte-iptv` + `zte-iptv-omcproxy` + `zte-iptv-msd`（IPTV）、`luci-app-zte-oc`（ZX279133 / ZX279132 NPU / CCI / NPPT 频率控制，带 20 秒确认与自动回滚）、`luci-app-zmesh`（EasyMesh 管理，配合上游 `zte-meshd`）
- **代理 / 网关**：`pig`（Prism-RS / WZFX 2.0.0-r121 预编译包：Concord 代理核心 + LuCI「Prism Rs」面板，已替换原来的 `luci-app-prism`）、`luci-app-lumen`（纯 C 轻量网关）、EasyTier（`easytier` + `luci-app-easytier`，来自 `packages.extra.conf`）
- **端口映射**：`natmap` + `luci-app-natmap`（全锥型 NAT 下的 TCP/UDP 端口映射，来自上游 packages/luci feed）
- **工具**：`luci-app-ttyd`（Web 终端）
- **固件在线更新**：`luci-app-zwrt-update`（从 `cheneylaw/ZWRT-Build` 的 GitHub Releases 检测匹配当前机型的 sysupgrade 固件，校验 SHA-256 和镜像后在线刷入，默认保留配置）
- **主题**：仅保留 Design（`luci-theme-design`）、Vantage（`luci-theme-vantage` + `luci-app-vantage`）、Maofan（`luci-theme-maofan` + `luci-app-maofan` + `maofan-data` + `maofan-stun`）、Carbon（`luci-theme-carbon`，毛玻璃风格）、Lusion（`luci-theme-lusion`，毛玻璃风格，默认主题）；其他主题已显式禁用
- **默认主题**：`files/etc/config/luci` 将 `/luci-static/lusion` 设为默认主题；`files/etc/uci-defaults/` 中覆盖的 Lusion、Design、Vantage、Carbon 与 `99-zx279133-theme` 脚本只负责注册主题和迁移失效的 Bootstrap 默认值，不会在首次启动或升级时覆盖当前有效主题
- **排除 Bootstrap 主题**：上游 `luci`、`luci-light`、`default-settings` 及其中文包会通过依赖强制选入 `luci-theme-bootstrap`。`plugins.conf` 因此关闭这些元包，并显式保留 `luci-app-package-manager`、`rpcd-mod-rrdns`；原 `default-settings` 的时区、NTP、DNS 与中文软件源初始化脚本已原样放入 `files/etc/uci-defaults/99-default-settings*`
- **中文界面**：`CONFIG_LUCI_LANG_zh_Hans=y`，已启用包的中文翻译自动编入；`files/etc/config/luci` 中 `lang` 为 `auto`，按浏览器语言自动选择
- **隐藏 WireGuard 菜单**：上游 ZX279133 平台通过 Kconfig `select` 强制编入 WireGuard 三件套，无法从 `plugins.conf` 禁用；`files/etc/uci-defaults/99-hide-wireguard` 在首次启动时删除 `luci-proto-wireguard` 的菜单 JSON，隐藏「状态 → WireGuard」入口，内核模块与接口协议选项保留

完整清单在每次 Release 的 `packages-<机型>.txt` 附件里，可逐项核对。`plugins.conf` 中仍保留 ZeroTier、Lucky、FlowProxy、LXC、Docker、fwupdate、dae 等注释项，需要时取消注释并在 `packages.extra.conf` / `feeds.extra.conf` 补齐来源即可。

### 预编译插件：Prism-RS（`pig`）

Prism-RS（WZFX）只提供预编译 `.apk`，仓库用 `prebuilt/` 托管并在每次构建时打进固件：

- 原始安装包：`prebuilt/Prism-RS-WZFX-2.0.0-r121.apk`
- 解包内容：`prebuilt/pig/files/`（已去掉原包自带的 `lib/apk/packages/pig.list`）
- 本地包定义：`prebuilt/pig/Makefile`，包名/版本与厂商 APK 一致（`pig 2.0.0-r121`），依赖 `curl`、`ca-bundle`
- 构建时 workflow 的「追加预编译包」步骤会把 `prebuilt/<包名>/` 拷进源码树 `package/<包名>`，再由 `plugins.conf` 中的 `pig` 选中编入固件
- 原 `luci-app-prism` 已从 `plugins.conf` 移除，避免两个代理面板/数据面同时存在

**更新 Prism-RS 版本**：用新的 `.apk` 替换 `prebuilt/` 下的原始包 → 解包覆盖 `prebuilt/pig/files/`（同样排除 `lib/apk/packages/*.list`）→ 同步修改 `prebuilt/pig/Makefile` 的 `PKG_VERSION` / `PKG_RELEASE`。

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

`dl + ccache` 现在是所有机型共享的一份缓存；遇到旧包时到 Actions → Caches 删除最新的 `zwrt-shared-*` 缓存即可，下一次构建会自动重建。

**想用旧 fork 的产物**

旧 fork 的 Release 不会自动迁移，链接会失效。需要历史版本请提前下载留档。

---

## 致谢

- 源码与补丁：[fxfall/ZWRT](https://github.com/fxfall/ZWRT)
- 上游基线：[ImmortalWrt](https://github.com/immortalwrt/immortalwrt) / [OpenWrt](https://github.com/openwrt/openwrt)
- 主题：[luci-theme-vantage](https://github.com/anothaDev/luci-theme-vantage)
- 主题：[luci-theme-maofan](https://github.com/huladabang/luci-theme-maofan)
- 主题：[luci-theme-carbon](https://github.com/mrjoechen/luci-theme-carbon)
- 固件在线更新：[luci-app-zwrt-update](https://github.com/cheneylaw/luci-app-zwrt-update)

各组件版权归原作者所有，遵循各自的许可证。

---

<sub>本仓库仅存放构建配置。固件按「原样」提供，不对任何设备损坏、数据丢失或法律风险负责。</sub>
