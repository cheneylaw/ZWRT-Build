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

关键点：**插件名写错不会白等一小时**。「应用插件清单」这一步会对每个包做 `grep` 校验，名字不存在或依赖不满足时立刻 `::error::` 并退出。但这一步排在装依赖和 `feeds update` 之后，所以整条流程最快也要 10 分钟左右才出结果——仍远好过等一小时编译完才失败。

---

## 支持的机型

上游 `target/linux/zte/image/` 目前定义了 **15 个机型**，**全部 15 台都已接入工作流**（都是勾选项），默认勾选前四台（SG350H / F7005TV3 / F7005MV3 / G7615），一次构建全出这四台；其余按需点开。

| 默认 | input | Profile | 机型 | 产物 |
|:---:|---|---|---|---|
| ✅ | `dev_star_sg350h` | `star_sg350h` | STAR SG350H<br>*兼容 SG351 / SG350 v1.1* | sysupgrade + itb |
| ✅ | `dev_zte_f7005tv3` | `zte_f7005tv3` | ZTE ZXHN F7005TV3<br>*中国电信 10G-EPON 无 Wi-Fi，2026-12-09 新增* | sysupgrade + itb |
| ✅ | `dev_zte_f7005mv3` | `zte_f7005mv3` | ZTE ZXHN F7005MV3 | sysupgrade + itb |
| ✅ | `dev_zte_g7615` | `zte_g7615` | ZTE ZXHN G7615<br>*有线可用，Wi-Fi 暂关* | sysupgrade + itb |
| | `dev_zte_g7615av5` | `zte_g7615av5` | ZTE ZXHN G7615AV5<br>*测试，未实机验证* | sysupgrade + itb |
| | `dev_cmdc_hx5-9salite` | `cmdc_hx5-9salite` | CMDC HX5-9saLite<br>*OEM F627 V6.0* | sysupgrade + itb |
| | `dev_skyworth_sk-d840n` | `skyworth_sk-d840n` | Skyworth SK-D840N<br>*中国移动无 Wi-Fi ONU* | sysupgrade + itb |
| | `dev_skyworth_sk-d849n-cu` | `skyworth_sk-d849n-cu` | Skyworth SK-D849N CU<br>*测试，未实机验证* | sysupgrade + itb |
| | `dev_zte_f7015uv3b` | `zte_f7015uv3b` | ZTE ZXHN F7015UV3b<br>*测试，未实机验证* | sysupgrade + itb |
| | `dev_zte_f7015tv3` | `zte_f7015tv3` | ZTE ZXHN F7015TV3<br>*2026-12-05 新增* | sysupgrade + itb |
| | `dev_zte_f7615uv3b` | `zte_f7615uv3b` | ZTE ZXHN F7615UV3b<br>*测试，未实机验证* | sysupgrade + itb |
| | `dev_zte_g7615v2` | `zte_g7615v2` | ZTE ZXHN G7615V2<br>*测试，未实机验证* | sysupgrade + itb |
| | `dev_zte_g7715v5` | `zte_g7715v5` | ZTE ZXHN G7715V5<br>*2026-12-05 新增，Wi-Fi 7 · QCN9224* | **仅 itb，纯内存引导** |
| | `dev_zte_zxslc-sr1010` | `zte_zxslc-sr1010` | ZTE ZXSLC SR1010 | sysupgrade + itb |
| | `dev_zte_zxslc-sr1010-max` | `zte_zxslc-sr1010-max` | ZTE ZXSLC SR1010 Max | sysupgrade + itb |

定时构建编 `star_sg350h` + `zte_f7005tv3` + `zte_f7005mv3` + `zte_g7615`，四台并行、一次出齐；面板前四台就是这四台。

> **G7615 已恢复 `sysupgrade.bin`，但当前是无 Wi-Fi 形态**：上游 2026-12-09 的 PR #139 不再清空该机型的 `IMAGES`，现在和 G7615V2 / G7615AV5 一样出 `sysupgrade.bin` + `initramfs.itb`，flash 到 flash 升级可用。同一个补丁把设备树里的 PCIe 控制器（`pcie0/1/2`、`msi0/1/2`、`woe`）全部设为 `disabled`，因为 ZX279132 冷启动时 PCIe 探测约有 **60% 概率挂死 AXI 总线**——所以这一版**有线口正常、Wi-Fi 起不来**，等上游后续 PCIe 冷启动补丁（`pcie-zx279133.c` 的 `PERST#`/DBI 时序）。
>
> **带 Wi-Fi 的 PON 机型**（G7615AV5、SK-D849N CU、F7615UV3b、G7615V2、G7715V5）上游统一标注“测试 / 未实机验证”，刷机前请确认能自行救砖。
>
> **G7715V5 暂不能直接刷**：上游把 `IMAGES` 和 `ARTIFACTS` 都置空，只因 SPI-NAND 分区在设备侧 SecBoot 校验通过前保持只读，目前只出内存引导的 `initramfs.itb`。

### 接入一个新机型

上游加了新机型时，在 `build-firmware.yml` 里改三处，缺一处就会“勾了不生效”：

1. `workflow_dispatch.inputs` 下加一个布尔项，例如 `dev_zte_xxx`
2. `prepare` 步骤的 `env:` 里加 `D16: ${{ inputs.dev_zte_xxx }}`（当前 D1~D15 已被占用）
3. `prepare` 的 `run:` 里加 `[ "$D16" = "true" ] && list="$list zte_xxx"`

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
| `check_only` | ⬜ | 只验证配置不编译，约 10 分钟，用来验证包名 |
| `upstream_ref` | `master` | 上游的 ref，可填分支 / 标签 / commit |

只想验证配置时记得把 `release` 关掉，否则 `check_only` 会先把 `release` 挡掉——两者同时为真时 `check_only` 优先，不会误发。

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

`时间戳` 为北京时间 `yymmdd-HHMM`（如 `261205-2130`），同一次构建的版本号会同时写进文件名和 `/etc/openwrt_release`，刷完后在 LuCI 概览页可以对照。

**两种镜像**

| 文件 | 用途 |
|---|---|
| `*-squashfs-sysupgrade.bin` | 系统内升级（LuCI「备份/刷写固件」或 `sysupgrade`） |
| `*-initramfs.itb` | U-Boot / 原厂工具首次刷入、救砖 |

**例外：ZTE G7715V5 只出 `initramfs.itb`**，上游把该机型的 `IMAGES` 与 `ARTIFACTS` 都置空，只能内存引导。其余机型（含 G7615）均为两种齐全。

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

**G7615 补充**：这一版刷完只有有线口和 PON 可用，Wi-Fi 是关掉的（原因见上面机型说明）。想用 Wi-Fi 就别刷这一版，或者刷完保留一份 `sysupgrade -b` 的配置备份方便回退。

---

## 目前编入的内容

插件清单以 `plugins.conf` 为准，这里只列大类：

- **ZTE 光猫（机型默认）**：`luci-app-zte-pon`、`luci-app-zte-sqm`、`npu-qos`、`sqm-npu-policy`（NPU 硬件整形，Smart SQM v4，含 USB WAN 自动选择与热插拔）、`zte-pon-tools`、`zte-core`
- **IPTV**：`luci-app-zte-iptv` + `zte-iptv-omcproxy` + `zte-iptv-msd`（来自 `plugins.conf`，非机型默认）
- **内网穿透**：EasyTier、ZeroTier、Lucky
- **网关**：Lumen（纯 C 轻量网关，Lucky 的替代实现）
- **工具**：ttyd（Web 终端）
- **主题**：Maofan（猫点饭，默认）、Argon、Vantage（含实时仪表盘）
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
- 主题：[luci-theme-maofan](https://github.com/huladabang/luci-theme-maofan)

各组件版权归原作者所有，遵循各自的许可证。

---

<sub>本仓库仅存放构建配置。固件按「原样」提供，不对任何设备损坏、数据丢失或法律风险负责。</sub>
