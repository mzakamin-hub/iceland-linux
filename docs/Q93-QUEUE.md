# Queue q93 on Linux v7.4 (test branch)

> **Test branch: this kernel has not run on the tablet yet.** The kernel in use is q92x2, branch [`iceland-7.4-rc7`](https://github.com/mzakamin-hub/iceland-linux/tree/iceland-7.4-rc7). The branch `ci/q93` exists to build q93 on GitHub; it can be rewritten or removed at any time.

Kernel `7.4.0-iceland-01273-gb497ca5f3e7e`: 1273 patches on `v7.4` (`87b69755cfd3`), in 69 series. `scripts/prepare.sh` applies them in order and checks the tree hash after each series (`kernel.pin`); after the last series the tree is `01516ea38696`.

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

## 0069-q93 (200 patches)

q93 = q92x2 + `0069-q93`: upstream, list and peer fixes and fixes of our own for the GPU, Wi-Fi, Bluetooth, USB role changes, the DSP links, I2C / SPI / UFS, touch and pen, camera, temperature control, video, sound and the audio DSP, and a round of kernel options. New since q92y: refresh rate changes without a modeset (switch), sound of a chosen monitor on a DisplayPort MST dock, DisplayPort when a plug is turned round, the battery connector's temperature in fast charging, the thermistors behind the shell estimate, the vendor's USB tuning in host mode, Wi-Fi addresses, and dithering to 8 bits (switch). New since q92z: errors, leaks and resolution changes of the video decoder, the SoundWire bus after a restart of the audio DSP, Wi-Fi recovery after repeated firmware crashes, checks of the DSP interface, DisplayPort, USB, DSP start errors and the display clock in sleep. Kernel release `7.4.0-iceland-01273-gb497ca5f3e7e`, tree `01516ea38696`.

Patches 0001 to 0086 are those of the test branch `ci/q92y`; 0087 to 0130 came with `ci/q92z`; 0131 to 0200 are new. The picks come from mainline after v7.4, linux-next, the stable branches, the mailing lists and other ports; each commit message names its source. Patches marked "ours" are new code of this project. Where they take up an idea of another port, the message names it.

Some of the new parts are built in, but off until they have been tried on the tablet:

| Module | Parameter | What it switches on |
|---|---|---|
| `msm` | `dpu_porch_inplace` | refresh rate changes without a modeset |
| `msm` | `dp_mst_audio` | sound of one chosen monitor on a DisplayPort MST dock |
| `msm` | `dpu_dither_8bpc` | dithering from 10 to 8 bits on the way to the panel |
| `msm` | `dpu_safe_lut_wide` | the vendor's safe level for wide screens |
| `wcd939x_usbss` | `stock_init` | the vendor kernel's start values of the USB-C audio switch |

On from the start: `host_tuning` of `phy_qcom_eusb2_repeater` (the vendor's USB 2 tuning in host mode) and `bat_conn_max_c` of `iceland_supervooc` (a fast charge ends when the battery connector reaches 70 C).

What is new in q93 has no switch. It has been compiled, but has not run on the tablet yet. Most of the Wi-Fi recovery patches have had no review upstream; the notes in the commit messages say which.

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
| 0087 | dt-bindings: thermal: weighted-thermal-sensor: take temperature channels as inputs | ours |
| 0088 | thermal: weighted: read the temperature channels, not the zones | ours |
| 0089 | arm64: dts: qcom: kaanapali-oneplus-iceland: feed the shell estimate from the thermistors | ours |
| 0090 | iio: adc: qcom-spmi-adc5-gen3: leave out only the channel that is wrong | ours |
| 0091 | arm64: dts: qcom: kaanapali-oneplus-iceland: add the thermistor at the battery connector | ours |
| 0092 | power: supply: iceland-supervooc: watch the battery connector in a fast charge | ours |
| 0093 | wifi: ath12k: give each interface of the WCN7860 an address of its own | ours |
| 0094 | Input: nt36536: end the link to the panel before its memory goes away | ours |
| 0095 | Input: nt36536: release the interrupt GPIO once | ours |
| 0096 | Input: nt36536: drop the pen's battery byte | ours |
| 0097 | arm64: dts: qcom: kaanapali-oneplus-iceland: drop the unfitted white flash LED | John Stockdale |
| 0098 | phy: qcom: qmp-combo: keep a Type-C mode that arrives while the PHY is off | ours |
| 0099 | FROMLIST: phy: qcom: qmp-combo: Defer orientation changes while DP is powered on | Abel Vesa |
| 0100 | phy: qcom: qmp-combo: tell the DP driver when its lanes no longer fit the plug | ours |
| 0101 | drm/msm/dp: start a link anew when the plug came back turned round | ours |
| 0102 | drm/msm/dp: take an idle MST link down when the dock is unplugged | ours |
| 0103 | usb: typec: mux: wcd939x-usbss: start values of the vendor kernel, behind a switch | ours |
| 0104 | dt-bindings: phy: qcom,snps-eusb2-repeater: add tuning for host mode | ours |
| 0105 | phy: qualcomm: eusb2-repeater: tune host mode separately | ours |
| 0106 | arm64: dts: qcom: kaanapali-oneplus-iceland: stock's USB 2 repeater tuning for host mode | ours |
| 0107 | drm/msm/dpu: reach the write window at the start of a frame | ours |
| 0108 | drm/msm: switch a video mode DSI panel's refresh rate without a modeset | Doctor Logix |
| 0109 | drm/msm/dpu: dither the output to an 8 bit panel (switch, off) | ours |
| 0110 | drm/msm/dpu: the vendor's safe level for wide screens (switch, off) | ours |
| 0111 | FROMGIT: ASoC: hdmi-codec: add an operation getting the DisplayPort MST stream | Xilin Wu |
| 0112 | ASoC: hdmi-codec: prepare the PCM again when the audio changed its MST stream | ours |
| 0113 | FROMGIT: ASoC: qcom: q6apm-lpass-dais: address the DisplayPort MST stream | Xilin Wu |
| 0114 | FROMGIT: drm/display: hdmi-audio: report the DisplayPort MST stream of the audio | Xilin Wu |
| 0115 | BACKPORT: drm/msm/dp: send the audio with an MST stream | Xilin Wu |
| 0116 | drm/msm/dp: stop MST audio while its stream still runs | ours |
| 0117 | drm/msm/dp: keep the PCM callbacks apart from an ending MST stream | ours |
| 0118 | BACKPORT: ASoC: hdmi-codec: select the DisplayPort MST port receiving the audio | Xilin Wu |
| 0119 | FROMGIT: drm/display: hdmi-audio: select the DisplayPort MST port of the audio | Xilin Wu |
| 0120 | BACKPORT: drm/msm/dp: send the audio to the selected MST port | Xilin Wu |
| 0121 | drm/msm/dp: hand the audio over before its MST stream is disabled | ours |
| 0122 | drm/msm/dpu: wake up in time for the write window | ours |
| 0123 | drm/msm/dp: keep a replug apart from the link that goes down | ours |
| 0124 | ASoC: qcom: q6apm-lpass-dais: stop a DisplayPort port before the codec closes | ours |
| 0125 | wifi: ath12k: skip the links without a radio when a scan fails | Vladyslav Tymoshchuk |
| 0126 | wifi: ath12k: find the peer of group frames received in power save | Doctor Logix |
| 0127 | scsi: ufs: core: Mark the clocks on when gating backs out | Doctor Logix |
| 0128 | Bluetooth: hci_qca: do not recover from our own recovery | Doctor Logix |
| 0129 | Input: nt36536: load the firmware again when it hangs before ReK | Doctor Logix |
| 0130 | drm/msm: signal hw_done before sending the flip event | Victor Fuentes |
| 0131 | FROMLIST: media: iris: Tear the core down when the firmware does not become ready | Gourav Kumar |
| 0132 | media: iris: reinit core_init_done before each core init | ours |
| 0133 | FROMLIST: media: iris: Fix leak of the formats in the iris_open error handling | Gourav Kumar |
| 0134 | FROMLIST: media: iris: Fix NULL dereference in the decoder instance init | Gourav Kumar |
| 0135 | FROMLIST: media: iris: Return the real error when the m2m setup in iris_open fails | Gourav Kumar |
| 0136 | FROMGIT: media: qcom: iris: release OPP constraints on VPU power-on failure | Hungyu Lin |
| 0137 | FROMLIST: media: iris: set drvdata before registering the video device | Yuanfu Xie |
| 0138 | FROMLIST: media: iris: check remaining buffer bounds before reading HFI packet size | Juntao Hu |
| 0139 | Revert "media: v4l2-mem2mem: wait for job-finish scheduling before freeing a context" | ours |
| 0140 | FROMLIST: media: v4l2-mem2mem: fix job_work and m2m_ctx teardown use-after-free | Bin Luo |
| 0141 | media: iris: restore the configuration path vote after power off | ours |
| 0142 | FROMLIST: media: iris: don't free the m2m context while the session is still live | Dmitry Baryshkov |
| 0143 | FROMLIST: media: iris: don't send commands for sessions lost in a firmware crash | Dmitry Baryshkov |
| 0144 | FROMLIST: media: iris: restart firmware that stops answering session commands | Dmitry Baryshkov |
| 0145 | FROMLIST: media: iris: refuse decoder and encoder commands after a session error | Dmitry Baryshkov |
| 0146 | FROMLIST: media: iris: fail the queues on content the decoder can't handle | Dmitry Baryshkov |
| 0147 | FROMLIST: media: iris: don't complete buffers queued before streaming starts | Dmitry Baryshkov |
| 0148 | FROMLIST: media: iris: defer Gen1 decoder capture set-up until the first sequence change | Dmitry Baryshkov |
| 0149 | FROMLIST: media: iris: defer Gen2 decoder capture set-up until the first sequence change | Dmitry Baryshkov |
| 0150 | FROMLIST: media: iris: keep returned Gen2 DPBs until the next keyframe | Dmitry Baryshkov |
| 0151 | FROMLIST: media: iris: don't return a LAST buffer while the capture queue starts | Dmitry Baryshkov |
| 0152 | FROMLIST: media: iris: hold back a Gen2 resolution change until the old sequence ends | Dmitry Baryshkov |
| 0153 | media: iris: Skip interconnect updates when no input is pending | Cryolitia PukNgae |
| 0154 | media: iris: hold a runtime PM reference while scaling | ours |
| 0155 | FROMLIST: media: iris: don't reprogram codec power collapse on resume | Dmitry Baryshkov |
| 0156 | FROMLIST: media: qcom: iris: Drop PD_FLAG_DEV_LINK_ON from OPP power domains | Lorenzo Golluscio |
| 0157 | FROMGIT: soundwire: bus: Hold bus_lock when looking up slave devices | Lee Jones |
| 0158 | FROMLIST: soundwire: qcom: wait for the link to stop before gating the clock | Luke Macken |
| 0159 | FROMLIST: soundwire: qcom: Take the interrupt trigger type from DT | Vladyslav Tymoshchuk |
| 0160 | FROMLIST: soundwire: qcom: dispose IRQ mappings on controller unbind | Ajay Kumar Nandam |
| 0161 | FROMLIST: soundwire: qcom: populate wr_fifo_depth before enabling interrupts | Robert Ijtsma |
| 0162 | FROMLIST: soundwire: qcom: use the current PM macros | Gopi Chandra Sekhar Reddy Kanala |
| 0163 | FROMLIST: soundwire: qcom: unmask a wake IRQ masked during system sleep | Gopi Chandra Sekhar Reddy Kanala |
| 0164 | FROMLIST: soundwire: qcom: force runtime suspend across system sleep | Gopi Chandra Sekhar Reddy Kanala |
| 0165 | FROMLIST: soundwire: qcom: Reprogram the controller when the link fails to resume | Ajay Kumar Nandam |
| 0166 | FROMLIST: soundwire: qcom: Reprogram the controller when the command FIFO is stuck | Ajay Kumar Nandam |
| 0167 | FROMLIST: soundwire: qcom: Reclaim the command FIFO entry a bus clash leaves behind | Ajay Kumar Nandam |
| 0168 | FROMLIST: soundwire: qcom: exit clock-stop after link reinitialisation on resume | Ajay Kumar Nandam |
| 0169 | soundwire: qcom: restart the hardware enumeration when it fails | ours |
| 0170 | soundwire: qcom: acknowledge interrupts before handling them | ours |
| 0171 | Revert "misc: fastrpc: fix use-after-free of fastrpc_user in dma_buf release" | ours |
| 0172 | FROMLIST: misc: fastrpc: fix use-after-free of fastrpc_user in dma-buf ops | Shawn Guo |
| 0173 | FROMLIST: misc: fastrpc: pin the module while a device file is open | Bartosz Golaszewski |
| 0174 | FROMLIST: misc: fastrpc: Do not let userspace request a privileged process | Alexandru Marc Serdeliuc |
| 0175 | FROMLIST: misc: fastrpc: reject zero-size and PAGE_ALIGN-overflow buffer allocations | Juntao Hu |
| 0176 | FROMLIST: misc: fastrpc: prevent 64-bit overflow in fastrpc_get_payload_size() | Juntao Hu |
| 0177 | FROMLIST: misc: fastrpc: exclude mapped buffers from inline overlap calculation | Juntao Hu |
| 0178 | FROMLIST: misc: fastrpc: validate VMA and bounds for mapped invoke args | Juntao Hu |
| 0179 | FROMLIST: drm/msm/dp: don't forward PLL_UNLOCK_DET to the AUX interrupt handler | Yongxing Mou |
| 0180 | FROMLIST: drm/msm/dp: Skip external DP detection when PHY is off | naidu nama |
| 0181 | drm/msm/dp: configure voltage swing and pre-emphasis for all active lanes | Gianfranco Mariotti |
| 0182 | usb: dwc3: wait for the port to leave RxDetect before xHCI reset | Xu Yang |
| 0183 | remoteproc: qcom: Clear glink->node on allocation failure | Lee Jones |
| 0184 | remoteproc: qcom: Skip unregistering uninitialised SSR subdevice | Lee Jones |
| 0185 | wifi: ath12k: Clear spawn state on power-up failure | Aaradhana Sahu |
| 0186 | Revert "drm/msm/dsi/phy: release the iface clock while suspended" | ours |
| 0187 | FROMGIT: drm/msm/dsi: fix AHB clock staying enabled across suspend | Arpit Saini |
| 0188 | ASoC: codecs: lpass-macro: suspend the macros when the card goes away | ours |
| 0189 | soundwire: qcom: suspend the controller when the card goes away | ours |
| 0190 | ASoC: codecs: wcd939x: suspend the codec when the card goes away | ours |
| 0191 | ASoC: codecs: wcd939x: don't lose the card on a transient bus error | ours |
| 0192 | BACKPORT: wifi: ath12k: clear group registration state on failure | P Praneesh |
| 0193 | ICELAND: wifi: ath12k: skip radios that are gone when freeing the DP pdevs | ours |
| 0194 | BACKPORT: wifi: ath12k: protect DP peer key cache with RCU | Aishwarya R |
| 0195 | BACKPORT: wifi: ath12k: Balance PCI CE IRQs when cancelling interrupt work | Cryolitia PukNgae |
| 0196 | BACKPORT: wifi: ath12k: do not skip the reset for a crash during a restart (v2) | Julius Bairaktaris |
| 0197 | BACKPORT: wifi: ath12k: end a reset when the radios it restarted are back (v2) | Julius Bairaktaris |
| 0198 | FROMLIST: wifi: ath12k: remove a station even when one of its links fails | Julius Bairaktaris |
| 0199 | BACKPORT: wifi: ath12k: stop MHI on power down before INIT_DONE | Emir Beganovic |
| 0200 | BACKPORT: bus: mhi: host: destroy remaining child devices before freeing channels | Emir Beganovic |

## Config

`scripts/build.sh` merges and checks one new fragment after `q92s.config`: `q93.config`. It adds modules that programs or accessories ask for (firewall matches for Tailscale and ufw, IPsec / L2TP / OpenVPN, Apple trackpads, drawing tablets and game controllers, CD drives, HFS+, images packed with zstd, MIDI 2.0) and switches the QTEE driver off; each line has its reason in the file. The kernel tree has a rule list since this queue, `arch/arm64/configs/iceland.rules`; `scripts/build.sh` compares the configuration with it (`scripts/check-config-rules.py`) and stops when a rule marked "must" fails.

## The build on GitHub

`.github/workflows/kernel-package.yml` builds this branch on the x86-64 runner with Android clang r596125, build 15071444: the compiler of the q92x2 package, so that a difference in a test comes from the patches. The compiler comes from Google's repository at a fixed commit; its tree id, the sha256 sums of its programs and its version text are checked. The run fails when a module of the q92x2 kernel is missing (`.github/kernel-package/modules-q92x2.txt`). The artifact holds the output of `scripts/build.sh`, `System.map` and `Module.symvers` for 14 days.

The artifact is an unsigned test build. The pacman package is made, checked and signed on the maintainer's PC; the recipe in `packaging/arch/linux-iceland` still describes q92x2.

To build it yourself, use the README's Build section with this branch. The commit ids that `scripts/prepare.sh` makes are always the same, so the release is `7.4.0-iceland-01273-gb497ca5f3e7e` in every build.

## Picks without their author's Signed-off-by

These picks carry no `Signed-off-by` of their author in the source:

- `0069-q93` 0126 (Doctor Logix)
- `0069-q93` 0128 (Doctor Logix)
- `0069-q93` 0129 (Doctor Logix)
- `0069-q93` 0130 (Victor Fuentes)
