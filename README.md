# ImmortalWrt x86_64 / 倍控 N100 云编译工程

GitHub Actions 云端编译 ImmortalWrt，产物是可直接 `dd` / Rufus 写入的 x86_64 整盘镜像。

- **目标平台**：x86_64 Generic（N100 / N5105 / N100 四核小主机通用）
- **overlay**：默认 **4.4 GiB 可用**（可一键改成名义 4096 MiB，见第 3 节）
- **内置**：LuCI + 简体中文 + **nikki**(mihomo-meta) + **AdGuard Home**
- **引导**：BIOS 与 UEFI 双镜像都产出

---

## 1. 目录结构

```
.
├── .github/workflows/build.yml        # 编译流水线
├── seed.config                        # 内核种子配置（.config 模板）
├── files/etc/uci-defaults/
│   └── 99-n100-defaults               # 首启定制：hostname / 时区 / LuCI 中文
├── .gitattributes                     # 强制 LF，防止 CRLF 毁掉脚本
└── README.md
```

## 2. 三步开跑

1. 新建 GitHub 仓库（**公开**仓库可用免费 runner；私有仓库同样能跑，只是分钟数计入配额），把本目录推上去：

   ```powershell
   cd E:\Workspace\immortalwrt-n100-build
   git init
   git add .
   git commit -m "init: ImmortalWrt N100 build"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```

2. 打开仓库 → **Actions** → 左侧 `build-immortalwrt-n100` → **Run workflow**。
   直接点绿色按钮即可，两个输入框留默认值。

3. 等 **60~90 分钟**（首次含下载 + 全量编译；开源 runner 4 核，比本机慢），
   在 run 页面底部 **Artifacts** 下载 `immortalwrt-n100-<run号>.zip`。

> 想发布正式版：`git tag v1.0.0 && git push --tags`，会自动建 Release 并挂上固件。

Artifacts 里通常有：

| 文件 | 用途 |
|---|---|
| `...squashfs-combined-efi.img.gz` | **UEFI 启动**，N100 小主机优先用这个 |
| `...squashfs-combined.img.gz` | Legacy BIOS 启动 |
| `sha256sums` | 校验 |
| `nikki / mihomo-meta / adguardhome` 包 | 日后免刷机单独升级 |
| `immortalwrt-commit.txt` | 本次编译对应的上游 commit |

> 文件名里的 `squashfs` 是关键：**只有 squashfs 镜像首启会生成 `/overlay`**。
> 工作流已显式关掉 ext4 rootfs，并会在收集产物时剔除 `*ext4*`，
> 所以正常情况下你只会看到 squashfs 这两套。

## 3. overlay 大小怎么算（重要）

x86 的 overlay **不是独立分区**。`combined.img` 里只有 kernel 分区 + rootfs 分区，
squashfs 装在 rootfs 分区起始处，首次启动时 `fstools`（`rootdisk` 驱动）在
squashfs 结尾到分区末尾的剩余空间上建 ext4 并挂载为 `/overlay`。

```
/overlay 可用 ≈ CONFIG_TARGET_ROOTFS_PARTSIZE - squashfs 实际大小 - 64 KiB 对齐
```

本配置的 squashfs（LuCI + 双中文 + AdGuard Home + nikki + mihomo）约 70~110 MiB：

| `CONFIG_TARGET_ROOTFS_PARTSIZE` | 实际 `/overlay` | 说明 |
|---|---|---|
| `4096` | ≈ 3.85 GiB | 名义 4G，写盘占用正好 4 GiB |
| **`4608`（默认）** | **≈ 4.4 GiB** | 实打实 ≥ 4 GiB 可用，推荐 |

所以"overlay 初始是 4g"两种理解：

- **要名义 4G**：改 `seed.config` 里 `CONFIG_TARGET_ROOTFS_PARTSIZE=4096`。
- **要 4 GiB 真可用**（默认）：保持 `4608`，或跑 workflow 时把 `rootfs_size_mb` 填 `4608`。

固件编好后不用重编也能验证，开机执行：

```sh
df -h /overlay          # Size 就是实际可用
block info              # 看 /dev/loop0 与 rootfs_data 状态
```

## 4. 写入 N100 小主机

**UEFI 机型（绝大多数 N100）** — 用 `combined-efi.img.gz`：

```sh
# Linux / PE 环境，确认目标盘后执行，/dev/sdX 千万别写错
gunzip -c immortalwrt-x86-64-generic-squashfs-combined-efi.img.gz | sudo dd of=/dev/sdX bs=4M status=progress oflag=sync
```

Windows 下用 **Rufus**（DD 模式）烧到 U 盘，或直接用 balenaEtcher。
也可以把 `.gz` 解压后当 U 盘镜像用 Rufus `dd` 写入。

首次启动后浏览器打开 `http://192.168.1.1`（默认无密码，先设密码）。

## 5. 编译完先做这几件事

```sh
# 1) 确认包都装上了
apk list --installed | grep -E 'nikki|adguardhome|mihomo'   # master 是 APK
# 老版本用：opkg list-installed | grep -E 'nikki|adguardhome|mihomo'

# 2) 确认 overlay 大小
df -h /overlay

# 3) AdGuard Home：LuCI → 服务 → AdGuard Home，先设初始参数再启用
#    注意它默认抢 53 端口，会跟 dnsmasq 冲突，启用前先把
#    LuCI → 网络 → DHCP/DNS 的「DNS 转发」指向 127.0.0.1#5353，或改 dnsmasq 端口

# 4) nikki：LuCI → 网络 → Nikki，导入订阅/配置后再启动（默认不自动开启）
```

> 本工程刻意让 **AdGuard Home 与 nikki 只装不启**：两者都会改 DNS 与路由，
> 首次开机自动拉起极易直接断网。按需在 LuCI 里手动开。

## 6. 常见问题

| 现象 | 原因 / 处理 |
|---|---|
| 编译报 `package/feeds/... not found` | nikki 源加失败。看日志里 `feeds.conf.default` 是否有 `src-git nikki ...`；该源要求内核 ≥5.13、firewall4 |
| `mihomo-meta` 编译失败 | 它是 Go 包，需 `golang/host`。master 分支自带上游 golang 包，若报错多为上游 Go 版本漂移，重跑一次或把 `immortalwrt_ref` 填某个具体 commit |
| `adguardhome` 编译失败 | 前端 tarball hash 随上游版本变；本工程用 immortalwrt/packages 的 1.0.2，若上游已升版本，把 `immortalwrt_ref` 固定到能编的 commit |
| 磁盘不足 `No space left on device` | 已在第一步清理 runner，但若加大 `PARTSIZE` 或全量 `ALL`，可再删 `/usr/share/dotnet` 等；本配置约需 25~30 GB |
| 烧好起不来 | N100 多数是 UEFI，确认烧的是 `combined-efi`；进 BIOS 关 Secure Boot |
| 开机后 overlay 很小 | 说明烧的是 ext4 版镜像或 `rootfs.img`。必须烧 `...squashfs-combined*.img.gz` |
| 中文界面没生效 | 确认 `CONFIG_LUCI_LANG_zh_Hans=y` 生效；`files/` 里的 uci-defaults 是否保留了 `0755` 权限（workflow 已自动 `chmod`） |

## 7. 想改配置

- **加/减包**：改 `seed.config` 里的 `CONFIG_PACKAGE_xxx=y`，
  跑 workflow 时看「校验关键包已被选中」这一步的输出确认是否真的生效。
- **固定上游版本**：Run workflow 时 `immortalwrt_ref` 填 commit sha（如 `fd1d588c8662`），
  master 天天变，重要固件建议固定。
- **完全自定义**：临时在 workflow 里加一步 `make menuconfig` 不现实（无交互），
  推荐本地 `make menuconfig` 后把 `.config` 覆盖 `seed.config` 提交。

## 8. 说明

- 本工程不持有任何固件签名密钥；如需自签 `SIGNED_PACKAGES`，请自行生成并保管 `key-build*`。
- ImmortalWrt master 使用 **APK** 包管理；若你后续切到 `openwrt-24.10` 分支则为 OPKG，
  workflow 的产物收集已同时兼容 `.apk` 与 `.ipk`。
