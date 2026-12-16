# Queue q92x2 on Linux v7.4-rc7

Kernel `7.4.0-rc7-iceland-01074-g93305fe31ae8`: 1074 patches on `v7.4-rc7` (`0c2bc7e77f8a`), in 68 series. `scripts/prepare.sh` applies them in order and checks the tree hash after each series (`kernel.pin`); after the last series the tree is `d2043f34f01d`, the tree of the project's q92x2 kernel.

## The rebase from v7.4-rc4 to v7.4-rc7

Series 0001-0057 are q92n's series and 0058-0062 are the queues q92o to q92r, which were built on v7.4-rc4. All of them are regenerated from the replay of q92r's 1070 patches on the new base. The series names and file names are kept, and the numbers are kept with gaps. 1010 patches are kept and 60 are gone: they were merged upstream by v7.4-rc7 or replaced by their upstream version.

Some conflicts were resolved by hand: the FastRPC poll-mode wake (now in v7.4-rc7's notify loop), the A8xx generated registers, the A8xx battery current limiter (ours kept), the qrtr name service (v7.4-rc7's form), an arm_scmi null check and the drm/sched runtime accounting. Four patches carry a message adjusted in the port: `0002-iceland` 0388, `0004-q90b` 0013, `0012-q90k` 0014 and `0041-q91o` 0050.

| Series | Patches on v7.4-rc4 | On v7.4-rc7 |
|---|---|---|
| `0002-iceland` | 293 | 292 |
| `0004-q90b` | 22 | 21 |
| `0019-q90r` | 9 | 3 |
| `0028-q91` | 27 | 25 |
| `0031-q91d` | 18 | 12 |
| `0037-q91j` | 18 | 17 |
| `0041-q91o` | 117 | 108 |
| `0045-q92a` | 5 | 4 |
| `0053-q92j` | 7 | 4 |
| `0054-q92k` | 5 | 3 |
| `0055-q92l` | 57 | 45 |
| `0057-q92n` | 50 | 48 |
| `0058-q92o` | 22 | 13 |
| `0059-q92p` | 13 | 8 |
| `0060-q92pf` | 7 | 7 |
| `0061-q92q` | 16 | 16 |
| `0062-q92r` | 4 | 4 |

The other series are unchanged in their patch count.

### Patches gone in the rebase

| Series | Patch |
|---|---|
| `0002-iceland` | misc: fastrpc: initialise channel refcount before exposing the misc device |
| `0004-q90b` | pmdomain: qcom: rpmhpd: don't clamp gfx and gmxc before sync_state |
| `0019-q90r` | drm/msm/a6xx: Check BX dependency vote index |
| `0019-q90r` | drm/msm/a6xx: Fix GMU shutdown idle check |
| `0019-q90r` | drm/msm/a6xx: Fix stale boot up BW vote |
| `0019-q90r` | drm/msm/devfreq: Record idle_time at GPU idle onset |
| `0019-q90r` | drm/msm: Fix sched_prio inversion within a ring |
| `0019-q90r` | drm/msm/a6xx: Reset preemption records across suspend |
| `0028-q91` | drm/msm: Fix GMEM_BASE on a8xx |
| `0028-q91` | i2c: qcom-geni: fix double free of the DMA bounce buffer |
| `0031-q91d` | usb: typec: ucsi: Leave the mux to the altmode driver for alt mode partners |
| `0031-q91d` | drm/msm/gem: Fix VM_BIND range check |
| `0031-q91d` | drm/msm/gem: Disallow nr_bos for VM_BIND contexts |
| `0031-q91d` | drm/msm/gem: Decrement loop idx if handle lookup fails |
| `0031-q91d` | drm/msm/gem: Clear nr_ops in lookup_ops() failure path |
| `0031-q91d` | soundwire: qcom: disable the interrupt before gating the clock |
| `0037-q91j` | drm/msm: Fix a lock leak in msm_ioctl_gem_info_set_metadata() |
| `0041-q91o` | soc: qcom: rpmh-rsc: Update CMD_MSGID_LEN to 4 bytes for read request |
| `0041-q91o` | pmdomain: core: Wait for device link removals before dropping genpd->dev |
| `0041-q91o` | pinctrl: qcom: fix a use-after-free bug in system shutdown path |
| `0041-q91o` | Revert "phy: qcom: qmp-pcie: Skip PHY reset if already up" |
| `0041-q91o` | scsi: ufs: rpmb: Decouple device lifecycle from devres to avoid UAF |
| `0041-q91o` | dma-buf/dma-fence: Ensure correct ordering in dma_fence_timestamp() |
| `0041-q91o` | drm/sched: Fix memory ordering with dma_fence_overwrite_timestamp() |
| `0041-q91o` | dma-buf/dma-fence: Prevent misordering for error checks |
| `0041-q91o` | Bluetooth: hci_serdev: stop write_work before closing the port |
| `0045-q92a` | usb: typec: mux: initialize orientation switch array |
| `0053-q92j` | sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy() |
| `0053-q92j` | sched/topology: Don't claim sched_domain_shared twice on the same domain |
| `0053-q92j` | pinctrl: qcom: kaanapali: mark egpio as a GPIO pin function |
| `0054-q92k` | efi: efivars: Don't dereference NULL __efivars in efivar_lock() |
| `0054-q92k` | efivarfs: fix off-by-one in efivar_validate() variable name matching |
| `0055-q92l` | pmdomain: core: clear states after freeing them |
| `0055-q92l` | firmware: arm_scmi: Skip unused performance-domain devices |
| `0055-q92l` | firmware: arm_scmi: Free mailbox state on mapping failure |
| `0055-q92l` | firmware: arm_scmi: Unregister notifier on enable failure |
| `0055-q92l` | thermal: sysfs: take the zone lock in the tzp attribute handlers |
| `0055-q92l` | mm/vmscan: flush deferred writable TLB entries before unlocking the folio |
| `0055-q92l` | mm: mglru: splice all generations when reparenting a memcg |
| `0055-q92l` | mm: vmscan: allow writeout of swapcache folios without anon mappings |
| `0055-q92l` | workqueue: Skip redundant unbound updates during CPU bringup |
| `0055-q92l` | workqueue: Fix drain_workqueue() missing work items chained across pwqs |
| `0055-q92l` | workqueue: fix cancel_work_sync() on ordered workqueues |
| `0055-q92l` | drm/msm/adreno: Soften no-firmware message |
| `0057-q92n` | drm/msm/a8xx: Add missing preempt_record_size |
| `0057-q92n` | ASoC: qcom: audioreach: Use the exact PCM media-format payload size |
| `0058-q92o` | drm/msm: Check drm_sched_entity_init() return value |
| `0058-q92o` | xhci: Fix reporting incorrect supported speeds in roothub BOS descriptor |
| `0058-q92o` | xhci: Give back URB under lock in xhci_urb_dequeue() |
| `0058-q92o` | xhci: check for halted host before accessing virt devices in xhci_check_args() |
| `0058-q92o` | usb: xhci: Fix ep0 maxpacket update on enabled slots |
| `0058-q92o` | xhci: fix NULL pointer dereference of rhub_port in xhci_urb_enqueue() |
| `0058-q92o` | xhci: sideband: avoid use-after-free of stale virt device pointer |
| `0058-q92o` | xhci: fix use-after-free for errors mid TD on empty halted rings |
| `0058-q92o` | usb: core: hcd: Skip PHY rollback on failed autoresume |
| `0059-q92p` | power: supply: core: fix use-after-free of supplier names |
| `0059-q92p` | scsi: ufs: core: Disable exception work before removing hwmon |
| `0059-q92p` | power: supply: core: give each supply's epc_sem its own lockdep class |
| `0059-q92p` | clk: qcom: gcc-glymur: Use PWRSTS_RET_ON flag for USB GDSCs |
| `0059-q92p` | clk: qcom: gcc-glymur: use collapse-voting for PCIe GDSCs |

## The series after q92n

## 0058-q92o (13 patches)

q92o = q92n + `0058-q92o`. Built on v7.4-rc4 as kernel release `7.4.0-rc4-iceland-01030-gc0c6edddcfbf`; on v7.4-rc7 the tree after the series is `4d4661195c30`.

| # | Patch | Author |
|---|---|---|
| 0001 | ASoC: qcom: sc8280xp: wire up system sleep PM | TheMojoMan |
| 0002 | Input: nt36536: actually send the deep-sleep command on suspend | ours |
| 0003 | wifi: ath12k: report an aborted scan before cancel_hw_scan returns | Vladyslav Tymoshchuk |
| 0004 | wifi: ath12k: Unprepare MHI on power up failure | Vladimir Zapolskiy |
| 0005 | wifi: ath12k: allocate the TX completion status rings with kvmalloc() | ours |
| 0006 | drm/msm/dpu: fill the PCC from the CTM row by row | ours |
| 0007 | drm/msm/dpu: keep the sign of the CTM coefficients | ours |
| 0008 | drm/msm/dp: stop audio before the link goes idle | Zhongyuan Zhang |
| 0009 | arm64: dts: qcom: kaanapali-oneplus-iceland: ramoops at stock's pmsg zone, no ECC | ours |
| 0010 | drm/bridge: aux-bridge: let the bridge stay runtime suspended | taygoth |
| 0011 | power: supply: qcom_battmgr: OPLUS: PD 9 V as stock does, next to SuperVOOC | ours |
| 0012 | arm64: dts: qcom: kaanapali-oneplus-iceland, scsi: ufs: qcom: UFS idles at G2 as stock, scale_polling_ms | ours |
| 0013 | PM / devfreq: scmi-qcom-memlat: pass min_freq and max_freq on to CPUCP at run time | ours |

## 0059-q92p (8 patches)

q92p = q92o + `0059-q92p`. Built on v7.4-rc4 as kernel release `7.4.0-rc4-iceland-01043-g4810e9cb33be`; on v7.4-rc7 the tree after the series is `edc4b24ef3a2`.

| # | Patch | Author |
|---|---|---|
| 0001 | misc: fastrpc: drop our lifetime_fixes port, keep the parameter as a no-op | ours |
| 0002 | misc: fastrpc: fix NULL rpdev dereference when session alloc fails | Vinayak Katoch |
| 0003 | misc: fastrpc: fix init ordering race in rpmsg probe | Vinayak Katoch |
| 0004 | misc: fastrpc: drop the DSP-response reference on channel removal | Anandu Krishnan E |
| 0005 | misc: fastrpc: fix context leak and hang on signal-interrupted invoke | Anandu Krishnan E |
| 0006 | misc: fastrpc: make put_work scheduling lock-free | Vinayak Katoch |
| 0007 | drm/msm/dsi: fail the command transfer when the controller is not up | TheMojoMan |
| 0008 | FROMLIST: wifi: ath12k: prevent scan during firmware recovery | Jose Ignacio Tornos Martinez |

## 0060-q92pf (7 patches)

q92pf = q92p + `0060-q92pf`. Built on v7.4-rc4 as kernel release `7.4.0-rc4-iceland-01050-g76a6c40f4a29`; on v7.4-rc7 the tree after the series is `cb2b83d8faac`.

| # | Patch | Author |
|---|---|---|
| 0001 | misc: fastrpc: honour the DSP's DMA-handle reverse-RPC capability | ours |
| 0002 | dt-bindings: misc: qcom,fastrpc: add extended context bank properties | ours |
| 0003 | misc: fastrpc: handle multi-cell reg in context bank probe | ours |
| 0004 | misc: fastrpc: add extended context bank support | ours |
| 0005 | misc: fastrpc: add UAPI flags for extended IOVA mapping | ours |
| 0006 | arm64: dts: qcom: kaanapali-oneplus-iceland: add an extended FastRPC context bank variant | ours |
| 0007 | misc: fastrpc: log extended maps with dyndbg | ours |

## 0061-q92q (16 patches)

q92q = q92pf + `0061-q92q`. Built on v7.4-rc4 as kernel release `7.4.0-rc4-iceland-01066-g87d7538b573b`; on v7.4-rc7 the tree after the series is `626505f99d6d`.

| # | Patch | Author |
|---|---|---|
| 0001 | power: supply: qcom_battmgr: OPLUS: end an input suspend at every attach setup | ours |
| 0002 | FROMLIST: PCI: Lock upstream bridge for pci_try_reset_function() | Anthony Pighin (Nokia) |
| 0003 | PCI: qcom: Take the link down before a Root Port reset | ours |
| 0004 | power: sequencing: qcom-wcn: keep WLAN_EN low for 100 ms before raising it | ours |
| 0005 | wifi: ath12k: optional cold restart through a PCI function reset | ours |
| 0006 | mailbox: qcom-ipcc: arm the summary interrupt for a client's wakeup | ours |
| 0007 | drm/msm/adreno: initialize the GPU before reading the timestamp | JohnTheFarm3r |
| 0008 | usb: typec: ucsi: glink: Handle a restart of the remote before the work runs | Vladyslav Tymoshchuk |
| 0009 | BACKPORT: drm/msm: serialize cross-CRTC SSPP reassignment to fix underrun | Nabige Aala |
| 0010 | FROMLIST: phy: qcom: eusb2-repeater: reset the repeater and program host CM.Lx at init | Tapas Rana |
| 0011 | soundwire: qcom: disable runtime PM when the controller is removed | ours |
| 0012 | leds: flash: leds-qcom-flash: change a lit torch's level without a blink | ours |
| 0013 | drm/panel: nt36536: add a 36 Hz mode on the 144 Hz timing for the iceland panel | ours |
| 0014 | regulator: core: apply regulator-state-mem in s2idle | Luke Johnson |
| 0015 | regulator: qcom-rpmh: add suspend state support | Luke Johnson |
| 0016 | arm64: dts: qcom: kaanapali-oneplus-iceland: opt-in sleep-set test DTB, rail 1 | ours |

## 0062-q92r (4 patches)

q92r = q92q + `0062-q92r`. Built on v7.4-rc4 as kernel release `7.4.0-rc4-iceland-01070-g27dce3097317`; on v7.4-rc7 the tree after the series is `ccb32a8ca745`.

| # | Patch | Author |
|---|---|---|
| 0001 | wifi: ath12k: stop bus mastering before a cold restart frees MHI memory | ours |
| 0002 | soc: qcom: llcc: add an extra_slices test parameter | ours |
| 0003 | misc: fastrpc: debugfs per-user map totals | ours |
| 0004 | arm64: dts: qcom: kaanapali-oneplus-iceland: mark the extended FastRPC bank with iommu-ranges | ours |

## 0063-q92s (23 patches)

q92s = q92r + `0063-q92s`. Kernel release `7.4.0-rc7-iceland-01033-ge53370454c27`, tree `ab894f0d09a9`.

| # | Patch | Author |
|---|---|---|
| 0001 | wifi: ath12k: send no WMI command before the firmware is ready | Christopher Griffin |
| 0002 | wifi: ath12k: keep CRASH_FLUSH set until the CE rings are set up again | Christopher Griffin |
| 0003 | wifi: ath12k: do not request a channel survey while the hardware restarts | Christopher Griffin |
| 0004 | wifi: ath12k: check the firmware state again after waiting for a reset | Christopher Griffin |
| 0005 | wifi: ath12k: do not put a bank profile after a failed recovery | Christopher Griffin |
| 0006 | wifi: ath12k: do not reap the CE rings after a failed recovery | Christopher Griffin |
| 0007 | wifi: ath12k: set the country again after a firmware recovery | Christopher Griffin |
| 0008 | wifi: ath12k: clear is_reset before a reset ends | Julius Bairaktaris |
| 0009 | wifi: ath12k: do not skip the reset for a crash during a restart | Julius Bairaktaris |
| 0010 | wifi: ath12k: end a reset when the radios it restarted are back | Julius Bairaktaris |
| 0011 | wifi: ath12k: hold a freed REO queue buffer for a few seconds | Christopher Griffin |
| 0012 | usb: dwc3: qcom: Disarm wakeup IRQs on system suspend without wakeup | Faisal Hassan |
| 0013 | PCI: qcom: Skip ASPM enablement walk on resume | Krishna Chaitanya Chundru |
| 0014 | pmdomain: core: Propagate power-on errors during system resume | Cunhao Lu |
| 0015 | power: supply: qcom_battmgr: complete ack on callback payload errors | Alexandru Andrieș |
| 0016 | power: supply: qcom_battmgr: fix negative temperature values | Alexandru Andrieș |
| 0017 | dt-bindings: iommu: arm,smmu: Document interconnects property | Bibek Kumar Patro |
| 0018 | iommu/arm-smmu: Add interconnect bandwidth voting support | Bibek Kumar Patro |
| 0019 | arm64: dts: qcom: kaanapali: Add GEM_NOC interconnect for adreno SMMU | Bibek Kumar Patro |
| 0020 | drm/msm/adreno: sync preempt watchdog timer on teardown | Fan Wu |
| 0021 | drm/msm/a6xx: free all preempt buffers on teardown | Fan Wu |
| 0022 | Input: nt36536: tell the firmware when a charger is attached | ours |
| 0023 | Input: nt36536: drop a queued resume when the panel goes off | ours |

## 0064-q92t (3 patches)

q92t = q92s + `0064-q92t`. Kernel release `7.4.0-rc7-iceland-01036-g291d58878c07`, tree `a5f5a647fe89`.

| # | Patch | Author |
|---|---|---|
| 0001 | nvmem: qcom-spmi-sdam: size the device as its register space | ours |
| 0002 | hwmon: qcom-qpt: check the SDAM length against the register space | ours |
| 0003 | Input: nt36536: report the charger mode at info level | ours |

## 0065-q92u (2 patches)

q92u = q92t + `0065-q92u`. Kernel release `7.4.0-rc7-iceland-01038-g621efa774e94`, tree `b4305b54c814`.

| # | Patch | Author |
|---|---|---|
| 0001 | Revert "pmdomain: core: Propagate power-on errors during system resume" | ours |
| 0002 | wifi: ath12k: wait for the RDDM dump before a recovery power down | ours |

## 0066-q92v (3 patches)

q92v = q92u + `0066-q92v`. Kernel release `7.4.0-rc7-iceland-01041-gacfbc9f24662`, tree `831556a91532`.

| # | Patch | Author |
|---|---|---|
| 0001 | misc: fastrpc: map DMA handles by reverse RPC by default on Kaanapali | ours |
| 0002 | drm/msm/a6xx: read the A8XX always-on context counter at job start | ours |
| 0003 | drm/msm: add a module parameter for the initial hangcheck period | ours |

## 0067-q92w (6 patches)

q92w = q92v + `0067-q92w`. Kernel release `7.4.0-rc7-iceland-01047-g4c61e51d5829`, tree `342d6be68732`.

| # | Patch | Author |
|---|---|---|
| 0001 | Bluetooth: hci_qca: keep links across system sleep when the UART wakes the host | ours |
| 0002 | spi: geni-qcom: do not stop GPI DMA from the panic notifier | ours |
| 0003 | arm64: dts: qcom: kaanapali: vote a DDR floor with each CPU bwmon step | ours |
| 0004 | wifi: ath12k: recover from a PCIe link loss through the PCI error handlers | ours |
| 0005 | soc: qcom: pmic_glink: re-arm the altmode ack, retry first requests | ours |
| 0006 | wifi: ath12k: optionally leave the firmware off across a resume with Wi-Fi down | ours |

## 0068-q92x2 (27 patches)

q92x2 = q92w + `0068-q92x2`. Kernel release `7.4.0-rc7-iceland-01074-g93305fe31ae8`, tree `d2043f34f01d`.

| # | Patch | Author |
|---|---|---|
| 0001 | BACKPORT: soundwire: qcom: always set master port_params.num | Srinivas Kandagatla |
| 0002 | BACKPORT: soundwire: qcom: skip offset2 write when unset | Ravi Hothi |
| 0003 | FROMGIT: soundwire: qcom: Fix off-by-one error in port exhaustion check | Christopher Obbard |
| 0004 | BACKPORT: soundwire: qcom: Disable runtime PM and avoid clock underflow in qcom_swrm_remove() | Lee Jones |
| 0005 | BACKPORT: soundwire: qcom: Check clk_prepare_enable() return value | Lee Jones |
| 0006 | BACKPORT: soundwire: qcom: Serialise ctrl->intr_mask updates | Lee Jones |
| 0007 | BACKPORT: soundwire: qcom: Prevent stale broadcast IRQ from completing subsequent command | Lee Jones |
| 0008 | FROMLIST: pinctrl: qcom: lpass-lpi: Restore pin configuration after LPASS power collapse | Shawn Guo |
| 0009 | FROMLIST: soundwire: qcom: Reinitialize the controller after it lost its state | Shawn Guo |
| 0010 | ASoC: qcom: qdsp6: hold the card back until q6prm is up after a DSP restart | ours |
| 0011 | ASoC: qcom: sc8280xp: recreate the WCD headset jack on card rebind | ours |
| 0012 | FROMLIST: serial: qcom-geni: Select the sleep state before requesting the wakeup IRQ | Dmitry Baryshkov |
| 0013 | FROMLIST: Bluetooth: hci_qca: Break endless crash and recovery loop | Zijun Hu |
| 0014 | FROMGIT: Bluetooth: hci_qca: Wait for baudrate change event on WCN6750/6855/7850 | Cheng Jiang |
| 0015 | FROMLIST: pmdomain: qcom: rpmhpd: Don't clamp nsp before sync_state | Shawn Guo |
| 0016 | BACKPORT: usb: typec: ucsi: Fix deadlock between port unregistration and DP altmode work | Chia-Lin Kao (AceLan) |
| 0017 | FROMLIST: usb: typec: ucsi: recover from silent PPM completion in sync_control | Chia-Lin Kao (AceLan) |
| 0018 | FROMGIT: usb: dwc3: Sync xhci wakeup setting in pm_prepare() | Thinh Nguyen |
| 0019 | BACKPORT: usb: dwc3: Don't overwrite the user's system wakeup setting | Thinh Nguyen |
| 0020 | BACKPORT: drm/msm/a6xx: wake up a PDC left asleep by a previous GPU instance | Yuanjie Yang |
| 0021 | FROMLIST: drm/msm/dp: reset AUX controller on hardware DP_AUX_ERR_TOUT | Robert Ijtsma |
| 0022 | FROMGIT: iommu/arm-smmu: Zero the extended implementation structure | Gopikrishna Garmidi |
| 0023 | FROMGIT: scsi: ufs: core: Validate CQE_UCD_BA before completing CQE | Brian Kao |
| 0024 | UPSTREAM: mm/huge_memory: fix oops when splitting folio while migration frees it | David Hildenbrand (Arm) |
| 0025 | Revert "soc: qcom: ice: Keep runtime PM forbidden until user space allows it" | ours |
| 0026 | BACKPORT: Revert "soc: qcom: ice: Add runtime PM support" | Roopak Houji |
| 0027 | FROMGIT: Revert "ufs: ufs-qcom: Enable ICE before enabling crypto support" | Roopak Houji |

## Config

`scripts/build.sh` merges three new fragments after `q92e.config`: `q92o.config` (SELinux built in but not the default LSM, no EFI capsule loader, no EFI variable pstore backend), `q92q.config` (qcom_stats built in) and `q92s.config` (ACPI WMI off). `required.config` checks the DAC default and the LSM list without selinux. On v7.4-rc7 the result is `packaging/arch/linux-iceland/config-q92x2` (the toolchain lines aside).

## Optional device tree

`optional/headset/` applies unchanged on q92x2.

## Picks without their author's Signed-off-by

These picks carry no `Signed-off-by` of their author in the source:

- `0061-q92q` 0014 (Luke Johnson)
- `0061-q92q` 0015 (Luke Johnson)
