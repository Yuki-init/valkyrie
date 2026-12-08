# Valkyrie

Valkyrie is a Vulkan driver for the Arm Mali Valhall v9 job-manager GPUs
(Mali-G57, Mali-G68, Mali-G77) on the upstream `panfrost` kernel driver. It is
Mesa's PanVK with v9 support added, built and shipped as its own driver. It is
a fork of Mesa and keeps Mesa's licence (MIT, see `docs/license.rst`).

It installs next to a distribution's Mesa and does not replace any of its
files. OpenGL and OpenGL ES stay with the distribution's Mesa (panfrost).

| | Mesa | Valkyrie |
|---|---|---|
| Library | `libvulkan_panfrost.so` | `libvulkan_valkyrie.so` |
| ICD manifest | `panfrost_icd.<arch>.json` | `valkyrie_icd.<arch>.json` |
| `driverName` | `panvk` | `Valkyrie` |
| `deviceName` | `Mali-G77 MC9` | `Mali-G77 MC9 (Valkyrie)` |
| `driverID` | `VK_DRIVER_ID_MESA_PANVK` | `VK_DRIVER_ID_MESA_PANVK` |
| GPUs | v6, v7, v10 and later | v9 only |

Valkyrie refuses every GPU that is not v9, and Mesa's PanVK has no v9 support,
so on one system each GPU is driven by exactly one of the two.

## Building

Only the Vulkan driver is built. On a native build with LLVM, Clang, libclc
and SPIRV-LLVM-Translator installed:

    meson setup build --prefix=/usr --buildtype=release \
        -Dvulkan-drivers=panfrost -Dgallium-drivers= -Dopengl=false \
        -Degl=disabled -Dgles1=disabled -Dgles2=disabled -Dglx=disabled \
        -Dgbm=disabled -Dplatforms=wayland,x11 \
        -Dllvm=enabled -Dmesa-clc=enabled -Dprecomp-compiler=enabled
    ninja -C build

When cross-compiling, build `mesa_clc`, `vtn_bindgen2` and `panfrost_compile`
for the build machine first (a host Mesa with `-Dmesa-clc=enabled
-Dprecomp-compiler=enabled -Dinstall-mesa-clc=true -Dtools=panfrost`), put
them in `PATH`, and configure the target with `-Dllvm=disabled
-Dmesa-clc=system -Dprecomp-compiler=system`. The driver does not link LLVM.

Install only `build/src/panfrost/vulkan/libvulkan_valkyrie.so` into the library
directory and `valkyrie_icd.<arch>.json` into `/usr/share/vulkan/icd.d/`.
`ninja install` also installs `drirc.d/00-mesa-defaults.conf` and
`00-panvk-defaults.conf`, which belong to the distribution's Mesa.

## Choosing the driver

With the manifest in `icd.d`, the Vulkan loader finds Valkyrie on its own. To
use only Valkyrie, or to try a copy that is not installed:

    VK_DRIVER_FILES=/usr/share/vulkan/icd.d/valkyrie_icd.aarch64.json vkcube

To hide it without uninstalling it (Vulkan loader 1.3.234 or later):

    VK_LOADER_DRIVERS_DISABLE='*valkyrie*' vkcube

## Environment

Valkyrie reads PanVK's variables (`PANVK_DEBUG`, see
`docs/drivers/panfrost.rst`) and Mesa's common ones (`MESA_*`) with their usual
meanings. Since the two
drivers never drive the same GPU, a variable set for one does not change how
the other treats its GPU. Driconf entries for `panvk` apply to Valkyrie too.
