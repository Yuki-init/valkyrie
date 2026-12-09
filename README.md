# Valkyrie

Valkyrie is a Vulkan driver for Arm Mali Valhall v9 job-manager GPUs (Mali-G57,
Mali-G68, Mali-G77) running on the upstream `panfrost` kernel driver. It is a
fork of [Mesa](https://mesa3d.org)'s PanVK driver with v9 support added, built
and shipped as its own driver, next to a distribution's Mesa.

It was started to give the Retroid Pocket 4 Pro (MediaTek Dimensity 1100,
Mali-G77 MC9) a working Vulkan driver for emulation on mainline Linux, and that
handheld is where it is tested.

## How it is made

Valkyrie is built with AI. The code, debugging, test runs and documentation are
done by Claude and other frontier models; a person sets the direction, is in
the loop on every decision, and tests each build on the handheld in their
hands. We care about results, and we are simply open about how the work gets
done.

Valkyrie stands on the work of the Mesa and Panfrost/PanVK developers: their
driver, compiler and Vulkan runtime are what made it possible.

## Relationship to Mesa

- Valkyrie is an unofficial fork. It is not part of Mesa, freedesktop.org or
  Collabora, and it is not endorsed by them or by Arm.
- **Do not report Valkyrie bugs to Mesa.** Use this repository's issue tracker.
  A bug that also happens with upstream Mesa PanVK belongs upstream; a bug
  that only happens here is ours.
- The history is Mesa's own git history with our commits on top, and it is
  rebased onto Mesa main from time to time. Our changes live mostly in
  `src/panfrost/vulkan/` and a few shared Panfrost files.
- Any change offered upstream goes through Mesa's normal process and rules.
- Mesa's original README is kept as [`README-mesa.rst`](README-mesa.rst).

## Status

- Mali-G77 (Valhall v9, JM) only. Valkyrie refuses every GPU that is not v9,
  and Mesa's PanVK has no v9 support, so each GPU on a system is driven by
  exactly one of the two.
- Exposes Vulkan 1.3. Vulkan 1.4 is blocked on multiview. GPU timestamps
  also needed a kernel fix on this SoC; it is in the rp4pro kernel
  (skiretic/rp4pro-linux 4be532176) and not yet in a released image.
- dEQP-VK (the Vulkan CTS), whole suite, on the Mali-G77 (build 3d2be7f9d95):
  754,244 pass, 0 crashes, 0 timeouts, 0 GPU faults. One failure:
  device_mandatory_features, because multiview is not supported yet. One
  expected failure: conformance_version, because Valkyrie reports conformance
  version 0.0.0.0 (it is not conformant, see below). One test is skipped: a
  vertex shader with a do-while loop inside a dynamic loop hangs the GPU job,
  a compiler issue shared with upstream Mesa.
- **Not a conformant Vulkan implementation.** It has not been submitted to
  Khronos for conformance and prints a warning saying so. Use it for testing
  and for hobby use, at your own risk.

## Building and using it

See [`VALKYRIE.md`](VALKYRIE.md) for how it differs from Mesa (library name,
ICD manifest, driver name), how to build only the Vulkan driver, natively or
cross-compiled, and how to select or hide it with `VK_DRIVER_FILES` and
`VK_LOADER_DRIVERS_DISABLE`.

## Licence

Valkyrie keeps Mesa's licensing: mostly MIT, with the other licences listed in
[`docs/license.rst`](docs/license.rst) and [`licenses/`](licenses/). All
upstream copyright notices are kept. Our own changes are under the same terms
as the files they change.

## Trademarks

Vulkan is a registered trademark of The Khronos Group Inc. Arm and Mali are
trademarks of Arm Limited. Valkyrie is not affiliated with, or endorsed by,
Khronos, Arm, MediaTek, Retroid or Anthropic.
