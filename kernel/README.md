# openEuler 6.6 · MetaX GPU 显存直连补丁

适用于 **AArch64、UB/UDMA、MetaX C500**。目标内核版本为 `6.6.0-gdr-ai-innovation-v2`。内核补丁向 UDMA 提供显存物理段映射接口，配套的 `urma_driver` 负责注册显存、调用映射接口并连接 MetaX 驱动。

| 组件 | 固定基线 |
|---|---|
| [内核源码](https://atomgit.com/TongX123/kernel) | `openEuler-24.03-LTS-SP4` 分支，`07d554b4b2ca83070eddb60dd4bbb77ee03a336c` |
| [外置 URMA 驱动](https://github.com/gjiee/urma_driver/tree/785b5d6c881a8e8e72579b36b0cf8d2efdbdde9b) | `gaogao` 分支，`785b5d6c881a8e8e72579b36b0cf8d2efdbdde9b` |
| 参考环境 | openEuler 24.03 LTS SP5 用户态、GCC 12.3.1、4 KiB 页、MetaX KMD 3.100.0、MACA 3.9.0.29 |

内核仓库的分支头 `0430649` 已含早期 GDR 和 PCIe 修改。请从上表的**固定基线**开始。SP3、SP5 发行版的 kernel-devel 包只提供构建所需的部分文件，完整内核构建使用下面拉取的源码。

## 1. 取源码并应用补丁

在目标机的同一个 Bash 会话中按顺序执行。选用有足够空间、可长期保留的本地 Linux 文件系统。构建目录会用于后续 DKMS 编译。安装阶段需要管理员权限，先保留可启动的原内核和控制台入口。

```bash
set -euo pipefail
export LOCALVERSION=''
ROOT=$(mktemp -d "$HOME/gdr-build.XXXXXXXX")
echo "$ROOT"
K="$ROOT/linux"
P="$ROOT/uccl/kernel"
D="$ROOT/urma_driver"
BASE=07d554b4b2ca83070eddb60dd4bbb77ee03a336c
DRV=785b5d6c881a8e8e72579b36b0cf8d2efdbdde9b

git clone --depth=1 --filter=blob:none --sparse --single-branch \
  --branch codex/gdr-kernel-v2 https://github.com/ShockingJerryfun/uccl-ep-xpu.git "$ROOT/uccl"
git -C "$ROOT/uccl" sparse-checkout set kernel

git init -q "$K"
git -C "$K" remote add origin https://atomgit.com/TongX123/kernel.git
git -C "$K" fetch --depth=1 --no-tags origin "$BASE"
git -C "$K" checkout --detach FETCH_HEAD
test "$(git -C "$K" rev-parse HEAD)" = "$BASE"

git clone --branch gaogao --single-branch https://github.com/gjiee/urma_driver.git "$D"
git -C "$D" checkout --detach "$DRV"
test "$(git -C "$D" rev-parse HEAD)" = "$DRV"

cd "$K"
patches=("$P/patches/0001-ummu-gpu-phys-sg.patch" "$P/patches/0002-udma-gpu-sq.patch")
git apply --check --whitespace=error-all "${patches[@]}"
git apply --whitespace=error-all "${patches[@]}"
git diff --check
git diff --stat
```

| 补丁 | 作用 |
|---|---|
| [0001 · UMMU 映射](patches/0001-ummu-gpu-phys-sg.patch) | 新增 `ummu_sva_matt_map_phys_sg` 和 `ummu_sva_matt_unmap_phys_sg`。逐段映射 GPU 物理地址并回读校验。常规跟踪使用 `pr_debug`，保留错误日志。 |
| [0002 · Jetty UAPI](patches/0002-udma-gpu-sq.patch) | 从 `udma_create_jetty_ucmd` 的保留位划出一位 `is_gpu_seg`，描述 GPU 上的发送队列。注册显存段使用独立的 REGISTER_SEG 接口。 |
| [0003 · 可选 PCIe 实验](patches/optional/0003-pcie-resize-bar.patch) | 来自原仓库的 RTX 4090 ReBAR 实验。跳过 `pci_resize_resource()` 的 `preserve_config` 限制，影响整机 PCIe 设备。默认不应用。 |

默认两份补丁共修改 3 个文件。AArch64 下创建 Jetty 的命令结构体保持 72 字节。基线的通用 `iommu_map_sg()` 已无早期调试打印，无需另打日志补丁。仅当平台已评估上述 PCIe 行为且需要复现该实验时，在编译前另执行 `git apply --check "$P/patches/optional/0003-pcie-resize-bar.patch"`，检查通过后去掉 `--check` 再执行。

## 2. 配置与编译内核

准备 GCC、GNU Make、binutils、bc、flex、bison、Perl、Python 3、openssl-devel、elfutils-libelf-devel、dwarves（pahole）、rsync、kmod、DKMS、dracut、grubby。以下使用内核自带的 AArch64 openEuler 配置，叠加 [GDR 配置片段](config/gdr.config)。有专用启动盘、根文件系统或签名要求时，合并前先核对本机启动所需的选项。

```bash
cd "$K"
test "$(uname -m)" = aarch64
JOBS=8
scripts/kconfig/merge_config.sh -m arch/arm64/configs/openeuler_defconfig "$P/config/gdr.config"
make olddefconfig
while IFS= read -r opt; do
  case "$opt" in
    CONFIG_*|'# CONFIG_'*) grep -Fxq "$opt" .config || { echo "配置未生效 $opt"; exit 1; } ;;
  esac
done < "$P/config/gdr.config"

make -j"$JOBS" Image modules
REL=$(make -s kernelrelease)
test "$REL" = 6.6.0-gdr-ai-innovation-v2
test -s arch/arm64/boot/Image
test -s System.map
for sym in ummu_sva_matt_map_phys_sg ummu_sva_matt_unmap_phys_sg; do
  awk -v sym="$sym" '$2 == sym {print; found=1} END {exit !found}' Module.symvers
done
```

`CONFIG_UB_UMMU_SVA_SEPARATED_PAGES=y` 使 `core_matt.o` 参与构建。参考配置保留内核 BTF，关闭模块 BTF。启用了 `CONFIG_MODVERSIONS`，外置模块需要完整构建生成的 [Module.symvers](https://docs.kernel.org/6.6/kbuild/modules.html)。请按目标内核分别编译，避免跨机器直接复用二进制模块。

## 3. 安装内核模块并准备 MetaX 驱动

先确认厂商的 `metax-linux` 3.100.0 DKMS 源已经安装，且当前主机允许加载对应签名的模块。下面的安装只面向新版本。遇到同名内核或模块目录时停止，另选版本后缀并同步调整上面的 `REL` 检查，保留已有部署。

```bash
cd "$K"
MOD="/lib/modules/$REL"
IMG="/boot/vmlinuz-$REL"
INIT="/boot/initramfs-$REL.img"
OLD=$(sudo grubby --default-kernel)
test -n "$OLD"
test -d /usr/src/metax-linux-3.100.0
for path in "$MOD" "$IMG" "$INIT" "/boot/System.map-$REL" "/boot/config-$REL"; do
  if sudo test -e "$path" || sudo test -L "$path"; then
    echo "目标已存在，停止安装 $path"
    exit 1
  fi
done

sudo env LOCALVERSION= make modules_install
test "$(readlink -f "$MOD/build")" = "$(pwd -P)"
sudo env LOCALVERSION= dkms install -m metax-linux -v 3.100.0 -k "$REL"
MX="$MOD/extra/metax.ko"
MS="$MOD/extra/Module.symvers"
test -s "$MX"
test "$(modinfo -F version "$MX")" = 3.100.0
test "$(modinfo -F vermagic "$MX" | awk '{print $1}')" = "$REL"
grep -w metax_p2p_acquire_mem "$MS"
```

上述路径对应 MetaX 3.100.0 的 DKMS 安装布局。若实际模块经过压缩，按目标内核的安装结果调整 `MX` 和下文的 initramfs 检查。`MS` 必须来自同一次 MetaX 构建。依赖 UB 设备管理驱动的机器还需核对 `dkms status -k "$REL"`。参考环境另装有 `ubfm-drv-dkms/1.0.2`，在已登记该源码且需要它的主机上用 `sudo env LOCALVERSION= dkms install -m ubfm-drv-dkms -v 1.0.2 -k "$REL"` 补齐。

## 4. 编译并安装外置 URMA 模块

在 `urma_driver/urma` 子目录构建。使用目标内核的 UBASE 符号和 MetaX 的 P2P 符号，关闭本次构建不需要的 NVIDIA 桥。Makefile 在缺少 MetaX 依赖时可能只给告警，下面显式检查桥接模块。

```bash
make -C "$D/urma" -j"$JOBS" modules \
  KDIR="$K" METAX_KMOD="$MX" METAX_MODULE_SYMVERS="$MS" \
  UBASE_MODULE_SYMVERS= NV_P2P_HEADER_PATH=/nonexistent NV_MODULE_SYMVERS=

OUT="$D/urma/build"
DEST="$MOD/updates/gdr"
mods=(ubcore uburma ubagg ipourma udma udma_metax_p2p_bridge)
for m in "${mods[@]}"; do
  test -s "$OUT/$m.ko"
  test "$(modinfo -F vermagic "$OUT/$m.ko" | awk '{print $1}')" = "$REL"
done
for sym in ummu_sva_matt_map_phys_sg ummu_sva_matt_unmap_phys_sg; do
  nm -u "$OUT/udma.ko" | grep -w "$sym"
done
test ! -e "$DEST"
sudo install -d -m 0755 "$DEST"
for m in "${mods[@]}"; do
  sudo install -m 0644 "$OUT/$m.ko" "$DEST/$m.ko"
done
sudo depmod -a "$REL"
for m in "${mods[@]}"; do
  actual=$(modinfo -k "$REL" -n "$m")
  echo "$m $actual"
  test "$(readlink -f "$actual")" = "$(readlink -f "$DEST/$m.ko")"
done
```

执行模块签名强制策略的主机，须在复制前按本机策略对外置模块签名。若 `modinfo` 指向内核自带的同名模块，先检查 `depmod` 的搜索优先级，确认全部指向 `updates/gdr` 后再生成启动镜像。

## 5. 生成启动镜像并添加启动项

以下适用于使用 dracut 和 grubby 的 openEuler AArch64 主机。把模块加入 initramfs 后核对来源。启动参数沿用参考环境，`udma.gpu_vendor=metax` 对应本次只编译 MetaX 桥的方案。

```bash
cd "$K"
sudo install -m 0644 arch/arm64/boot/Image "$IMG"
sudo install -m 0644 System.map "/boot/System.map-$REL"
sudo install -m 0644 .config "/boot/config-$REL"
sudo dracut --force --hostonly \
  --add-drivers "metax ${mods[*]}" "$INIT" "$REL"
sudo lsinitrd "$INIT" | tee "$ROOT/initrd.list" >/dev/null
for m in "${mods[@]}"; do
  grep -F "updates/gdr/$m.ko" "$ROOT/initrd.list"
done
grep -F 'extra/metax.ko' "$ROOT/initrd.list"

args='udma.gpu_vendor=metax udma.dfx_switch=1 udma.jfc_arm_mode=2 metax.runpm_link=0'
sudo grubby --add-kernel="$IMG" --initrd="$INIT" --copy-default \
  --title="openEuler $REL" --args="$args"
sudo grubby --info="$IMG"
sudo grubby --default-kernel
echo "原启动项 $OLD"
```

核对根分区、控制台和启动参数，确保同名参数没有冲突。保留原启动项，在维护窗口从 GRUB 菜单选择新内核试启动。故障时从菜单选择原内核。若新内核已成为默认项，试启动前可用 `sudo grubby --set-default="$OLD"` 恢复原默认值。

## 6. 重启后验收

```bash
test "$(uname -r)" = 6.6.0-gdr-ai-innovation-v2 || { echo "请核对运行内核"; exit 1; }
uname -r
dkms status -k "$(uname -r)"
modinfo -n udma
modinfo -n udma_metax_p2p_bridge
sudo modprobe udma_metax_p2p_bridge
lsmod | grep -E '^(ummu_core|ubcore|uburma|udma|metax)'
cat /sys/module/udma/parameters/gpu_vendor
cat /sys/module/metax/parameters/runpm_link
mx-smi
systemctl is-active ubm ubse ubsmd
urma_admin show --all
```

应看到目标内核、`updates/gdr` 中的驱动、已加载的桥接模块、`metax` 和 `0`。用 `mx-smi` 检查 GPU，用 `urma_admin` 检查预期物理设备及 EID。若设备列表为空，核对 UB 链路、服务和本次启动日志。显存直连的最终验证还需在配套 UMDK 环境中完成双端 GPU 显存注册、跨端读写和数据校验。

验收通过后，可用 `sudo grubby --set-default="/boot/vmlinuz-$(uname -r)"` 将当前内核设为默认，并用 `sudo grubby --default-kernel` 复核。
