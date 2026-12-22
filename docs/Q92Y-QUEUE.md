# Queue q92y on Linux v7.4 (test branch)

> **Test branch: this kernel has not run on the tablet yet.** The kernel in use is q92x2, branch [`iceland-7.4-rc7`](https://github.com/mzakamin-hub/iceland-linux/tree/iceland-7.4-rc7). The branch `ci/q92y` exists to build q92y on GitHub; it can be rewritten or removed at any time.

Kernel `7.4.0-iceland-01159-gf51243eb8ad8`: 1159 patches on `v7.4` (`87b69755cfd3`), in 69 series. `scripts/prepare.sh` applies them in order and checks the tree hash after each series (`kernel.pin`); after the last series the tree is `c4b544d6e3d3`.

## The rebase from v7.4-rc7 to v7.4

Series 0001-0068 are the series of q92x2. All of them are regenerated from the replay of its 1074 patches on the new base. The series names and file names are kept, and the numbers are kept with gaps. 1073 patches are kept and 1 is gone: merged upstream by v7.4.

One conflict was resolved by hand: `drivers/pinctrl/qcom/pinctrl-lpass-lpi.c` in `0068-q92x2` 0008. v7.4 and the patch each add a field at the same place of `struct lpi_pinctrl`; both are kept.

One patch file has other context lines than on v7.4-rc7, because v7.4 changed the lines around the patch:

| Series | Patch |
|---|---|
| `0068-q92x2` 0008 | FROMLIST: pinctrl: qcom: lpass-lpi: Restore pin configuration after LPASS power collapse |

### Patches gone in the rebase

| Series | Patch |
|---|---|
| `0068-q92x2` 0024 | UPSTREAM: mm/huge_memory: fix oops when splitting folio while migration frees it |

## 0069-q92y (86 patches)

q92y = q92x2 + `0069-q92y`: upstream, list and peer fixes and fixes of our own for the GPU, Wi-Fi, Bluetooth, USB role changes, the DSP links, I2C / SPI / UFS, touch and pen, camera, temperature control, video, sound and the audio DSP, and a round of kernel options. Kernel release `7.4.0-iceland-01159-gf51243eb8ad8`, tree `c4b544d6e3d3`.

The picks come from mainline after v7.4, linux-next (next-20261221), the stable branches, the mailing lists and other ports; each commit message names its source. Patches marked "ours" are new code of this project. Where they take up an idea of another port, the message names it.

| # | Patch | Author |
|---|---|---|
| 0001 | FROMGIT: wifi: ath12k: set a station's TX power limit on its vdev | Evgenii |
| 0002 | FROMGIT: wifi: ath12k: send a station's TX power limit on every connection | Doctor Logix |
| 0003 | FROMGIT: PCI: dwc: Skip suspend if the 'pci->suspended' flag is set | Manivannan Sadhasivam |
| 0004 | wifi: ath12k: do not wait at resume for a chip that did not power up | ours |
| 0005 | wifi: ath12k: count a pending frame before it is handed to the device | ours |
| 0006 | FROMGIT: Bluetooth: hci_event: Requeue failed name resolutions | Dickson Wu |
| 0007 | FROMGIT: Bluetooth: hci_event: Disconnect if the encryption key size is not valid | Luiz Augusto von Dentz |
| 0008 | FROMGIT: Bluetooth: hci_conn: Don't leak hci_conn when dequeuing its create command | Enjan Chou |
| 0009 | FROMGIT: Bluetooth: hci_event: keep unrelated replies from waking event waiters | Pavel Shpakovskiy |
| 0010 | FROMGIT: Bluetooth: hci_serdev: Unregister HCI before freeing the TX buffer | Michael McAllister |
| 0011 | BACKPORT: Bluetooth: hci_qca: Cancel memdump work items in qca_close() | Lee Jones |
| 0012 | FROMGIT: Bluetooth: hci_serdev: serialize receive callbacks with protocol teardown | Yaohan Li |
| 0013 | FROMGIT: Bluetooth: hci_serdev: initialize HCI state before publishing protocol readiness | Yaohan Li |
| 0014 | HID: uhid: publish an event before the new queue head | ours |
| 0015 | Revert "usb: dwc3: qcom: VBUS override deferral behind iceland.dwc3_vbus_defer" | ours |
| 0016 | Revert "usb: dwc3: qcom: Defer VBUS override update during system suspend" | ours |
| 0017 | BACKPORT: usb: dwc3: Notify the glue of role changes from the mode switch work | Vladyslav Tymoshchuk |
| 0018 | usb: dwc3: forget the lost xHCI state once it has been used | ours |
| 0019 | rpmsg: glink: fail blocked senders before waiting for the receive work | ours |
| 0020 | FROMLIST: rpmsg: glink: Hold back requested intents until the endpoint can receive | Vishnu Santhosh |
| 0021 | soc: qcom: pd-mapper: make room for the whole crash reason of a DSP service | ours |
| 0022 | FROMGIT: i2c: qcom-geni: Clear stale TX/RX buffer pointers after GPI cleanup | Aniket Randive |
| 0023 | FROMGIT: dmaengine: qcom: gpi: order ring memory against register access | Tyler Baker |
| 0024 | FROMGIT: scsi: ufs: qcom: defer probe before the device supplies are on | Tyler Baker |
| 0025 | BACKPORT: drm/msm: Hold runpm ref in set_sysprof() (msm_postclose part) | Rob Clark |
| 0026 | FROMGIT: drm/msm/a6xx: force off an uninitialized IFPC GMU | Tyler Baker |
| 0027 | drm/msm/a6xx: clear the perf counter vote's flag when the GMU is forced off | ours |
| 0028 | drm/msm/gem: skip the cache invalidation for buffers that are thrown away | ours |
| 0029 | BACKPORT: drm/msm: Add an helper to trigger recovery (A8xx part) | Anna Maniscalco |
| 0030 | drm/msm: start the hangcheck timers again after a recovery or a fault dump | ours |
| 0031 | FROMLIST: drm/msm/a6xx: clear initial bandwidth vote on GMU resume failure | Nicola Nicodemo |
| 0032 | BACKPORT: drm/msm/a8xx: Import generated headers (Kaanapali protection table) | Rob Clark |
| 0033 | FROMLIST: drm/msm/a6xx: Create preemption counter record | Connor Abbott |
| 0034 | FROMGIT: drm/msm/a6xx: Polish up the IFPC counter enable | Konrad Dybcio |
| 0035 | FROMLIST: drm/msm/a6xx: Expose GMU IFPC entry count in debugfs | Konrad Dybcio |
| 0036 | FROMGIT: fs/epoll: mark epoll_wait tasks TASK_FREEZABLE | Sadrul Chowdhury |
| 0037 | FROMGIT: fs/select: mark select and poll tasks TASK_FREEZABLE | Sadrul Chowdhury |
| 0038 | FROMGIT: arm64: clear_user: keep alignment padding out of the zeroing loop | Jirka Hladky |
| 0039 | FROMGIT: iommu/dma: Skip iova_to_phys() on unmap when unneeded | Joe Damato |
| 0040 | FROMGIT: file: depend on the reloaded pointer in __fget_files_rcu() | Christian Brauner |
| 0041 | FROMGIT: block: order the bi_status load after the waiter check in __blkdev_direct_IO() | Zhenwen Liang |
| 0042 | FROMGIT: binder: fix leaked fd fixups on TF_UPDATE_TXN supersede | Tomer Pomeranc |
| 0043 | FROMGIT: binder: fix is_failure flag for superseded transaction cleanup | Tomer Pomeranc |
| 0044 | FROMGIT: binderfs: fix UAF write in binder_add_device | Peiyang He |
| 0045 | FROMGIT: soc: qcom: icc-bwmon: order counter and interrupt rearming | Cryolitia PukNgae |
| 0046 | rtc: let the system sleep again when the time cannot be read | ours |
| 0047 | Input: nt36536: fetch the reports while a host command waits | ours |
| 0048 | Input: nt36536: refuse contact id 0 | ours |
| 0049 | Input: nt36536: drop reports with a wrong checksum | ours |
| 0050 | Input: nt36536: give a touch the time of its interrupt | ours |
| 0051 | Input: nt36536: attach the touchscreen to its controller | ours |
| 0052 | FROMLIST: media: qcom: camss: vfe: Fix out-of-bounds line lookup in buf_done | Wenmeng Liu |
| 0053 | FROMLIST: clk: qcom: camcc-kaanapali: Add MMNoC voting for camera titan top GDSC | Jagadeesh Kona |
| 0054 | FROMLIST: arm64: dts: qcom: kaanapali: Add MMNoC interconnects to camcc | Jagadeesh Kona |
| 0055 | FROMGIT: thermal: gov_step_wise: avoid cur_state underflow | André Draszik |
| 0056 | BACKPORT: iio: adc: qcom-vadc-common: Clamp Gen4 thermistor resistance | Simon W. Jackson |
| 0057 | thermal: qcom-spmi-temp-alarm: let the alarm decide the trips with an ADC, too | ours |
| 0058 | arm64: dts: qcom: kaanapali-oneplus-iceland: add the PMIC die temperature channels | ours |
| 0059 | arm64: dts: qcom: kaanapali-oneplus-iceland: real temperatures for six PMIC zones | ours |
| 0060 | arm64: dts: qcom: kaanapali-oneplus-iceland: stop polling the USB-C thermistor zones | ours |
| 0061 | arm64: configs: sm8850: finish a thermal switch-off that hangs | ours |
| 0062 | media: iris: signal end of stream after the last buffer, not before | ours |
| 0063 | BACKPORT: ASoC: codecs: wcd-common: ignore slave interrupts before the codec binds | Tyler Baker |
| 0064 | FROMGIT: ASoC: codecs: wcd939x-sdw: mask codec interrupts until the codec binds | Tyler Baker |
| 0065 | BACKPORT: ASoC: codecs: wcd939x: remove the interrupt chip when unbinding | Tyler Baker |
| 0066 | FROMGIT: ASoC: codecs: wcd939x: check component match allocation | Zhiqi Zhang |
| 0067 | FROMGIT: ASoC: codecs: wcd-mbhc: guard against NULL cfg in typec_report_(un)plug | Val Packett |
| 0068 | FROMGIT: ASoC: codecs: wcd-mbhc-v2: cancel button long-press work on deinit | Hyunjung Ko |
| 0069 | FROMLIST: ASoC: codecs: wcd-mbhc-v2: cancel mbhc_plug_detect_work outside mbhc->lock | Yangxi Xiang |
| 0070 | FROMGIT: ASoC: wcd-mbhc-v2: stop the detection work in wcd_mbhc_stop() | taygoth |
| 0071 | FROMLIST: ASoC: codecs: lpass-tx-macro: Enable SWR mic clocks on decimator power up | Demeter Barna |
| 0072 | FROMGIT: ASoC: codecs: lpass-rx-macro: Return early for non-HPH interpolators in HD2 control | Ian Rogers |
| 0073 | ASoC: codecs: lpass-tx-macro: switch off every decimator of a capture stream | ours |
| 0074 | FROMGIT: soc: qcom: apr: accept packets without payload | Riccardo Mereu |
| 0075 | FROMLIST: soc: qcom: apr: zero-initialize the response for packets without payload | Riccardo Mereu |
| 0076 | Revert "soc: qcom: apr: Register the GPR callback before probing" | ours |
| 0077 | FROMGIT: soc: qcom: apr: Install GPR callback before client probe | Lorenzo Golluscio |
| 0078 | FROMGIT: soc: qcom: apr: Flush RX workqueue on device removal | Lorenzo Golluscio |
| 0079 | BACKPORT: ASoC: codecs: wcd-common: bound interrupt status retries | Jizhou Tong |
| 0080 | FROMGIT: ASoC: hdmi-codec: Clear the parsed ELD on unplug | Lin Tzu Yang |
| 0081 | FROMGIT: ASoC: hdmi-codec: Hold the lock while the ELD is updated or read | Lin Tzu Yang |
| 0082 | FROMLIST: ASoC: hdmi-codec: restart a running stream when the sink is plugged again | Zhongyuan Zhang |
| 0083 | arm64: configs: sm8850: switch the QTEE driver off | ours |
| 0084 | arm64: configs: sm8850: firewall, VPN, accessory, disk and MIDI options | ours |
| 0085 | scripts: check a kernel configuration against a list of rules | ours |
| 0086 | wifi: ath12k: do not leave an old power limit on the radio | ours |

## Config

`scripts/build.sh` merges and checks one new fragment after `q92s.config`: `q92y.config`. It adds modules that programs or accessories ask for (firewall matches for Tailscale and ufw, IPsec / L2TP / OpenVPN, Apple trackpads, drawing tablets and game controllers, CD drives, HFS+, images packed with zstd, MIDI 2.0) and switches the QTEE driver off; each line has its reason in the file. The kernel tree has a rule list since this queue, `arch/arm64/configs/iceland.rules`; `scripts/build.sh` compares the configuration with it (`scripts/check-config-rules.py`) and stops when a rule marked "must" fails.

## The build on GitHub

`.github/workflows/kernel-package.yml` builds this branch on the x86-64 runner with Android clang r596125, build 15071444: the compiler of the q92x2 package, so that a difference in a test comes from the patches. The compiler comes from Google's repository at a fixed commit; its tree id, the sha256 sums of its programs and its version text are checked. The run fails when a module of the q92x2 kernel is missing (`.github/kernel-package/modules-q92x2.txt`). The artifact holds the output of `scripts/build.sh`, `System.map` and `Module.symvers` for 14 days.

The artifact is an unsigned test build. The pacman package is made, checked and signed on the maintainer's PC; the recipe in `packaging/arch/linux-iceland` still describes q92x2.

To build it yourself, use the README's Build section with this branch. The commit ids that `scripts/prepare.sh` makes are always the same, so the release is `7.4.0-iceland-01159-gf51243eb8ad8` in every build.
