# Queues q92e to q92n (series 0049-0057)

The queue on Linux `v7.4-rc4` after q92d. Each queue adds one series on top of the previous one; `kernel.pin` holds
the tree hash after each series, and `scripts/prepare.sh` checks them. Every patch keeps its author; the author of
each patch is listed below by name. `ours` marks the project's own patches.

The queue name q92i belongs to a test build that is not published: q92j is q92h plus seven of its eight picks.

## 0049-q92e (6 patches)

q92e = q92d + `0049-q92e`. Kernel release `7.4.0-rc4-iceland-00833-g9045ca65b252`, tree `274f1c62467e`.

| # | Patch | Author |
|---|---|---|
| 0001 | Revert "power: supply: qcom_battmgr: OPLUS: stock-like 9 V request behind a switch" | ours |
| 0002 | Revert "power: supply: qcom_battmgr: OPLUS: keep PD 9 V at stock cool-down level 4, 9 V ladder" | ours |
| 0003 | Revert "power: supply: qcom_battmgr: OPLUS PD 9 V up to 20 W, 5 V at 4.5 V and in cool-down" | ours |
| 0004 | power: supply: qcom_battmgr: OPLUS: no PD voltage request on the OnePlus Pad 4 | ours |
| 0005 | arm64: dts: qcom: kaanapali-oneplus-iceland: enable the charge pump buses | millia ampora |
| 0006 | power: supply: iceland-supervooc: load with qcom_battmgr and run automatic sessions | ours |

## 0050-q92f (1 patches)

q92f = q92e + `0050-q92f`. Kernel release `7.4.0-rc4-iceland-00834-gb016792b1df0`, tree `c53e7b89a5da`.

| # | Patch | Author |
|---|---|---|
| 0001 | power: supply: iceland-supervooc: start the automatic stage for a brick plugged in at boot | ours |

## 0051-q92g (1 patches)

q92g = q92f + `0051-q92g`. Kernel release `7.4.0-rc4-iceland-00835-g7021a7e9a239`, tree `d1761a94b0e3`.

| # | Patch | Author |
|---|---|---|
| 0001 | power: supply: iceland-supervooc: OnePlus-style session safety: host watchdog, charging-mode profile | ours |

## 0052-q92h (6 patches)

q92h = q92g + `0052-q92h`. Kernel release `7.4.0-rc4-iceland-00841-ge64c81cb1043`, tree `ec45507d6f9a`.

| # | Patch | Author |
|---|---|---|
| 0001 | FROMLIST: rpmsg: glink: Don't reuse a channel that is still closing | Vishnu Santhosh |
| 0002 | remoteproc: qcom: pas: Request stop before tearing down GLINK and SMD | Jure Rebernik |
| 0003 | drm/msm/dsi: Fix TX buffer pin leak on command transfers | Vladimir Zapolskiy |
| 0004 | i2c: qcom-geni: Allow minor deviation in clock rate for clock map selection | Varadarajan Narayanan |
| 0005 | drm/msm/dp: Skip IRQ_HPD handling when PHY is off | naidu nama |
| 0006 | media: qcom: camss: Don't reject sensor links faster than 4x the CSIPHY timer | David Heidelberg |

## 0053-q92j (7 patches)

q92j = q92h + `0053-q92j`. Kernel release `7.4.0-rc4-iceland-00848-gf4a7ee296e29`, tree `ae58f139eee9`.

| # | Patch | Author |
|---|---|---|
| 0001 | Input: pm8941-pwrkey - report wakeup events | Michael Auer |
| 0002 | sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy() | Lad Prabhakar |
| 0003 | sched/topology: Don't claim sched_domain_shared twice on the same domain | Breno Leitao |
| 0004 | PM / devfreq: Fall back to previous_freq when get_cur_freq() fails | Bean Huo |
| 0005 | cpuidle: Do not reinstall the idle handler while paused | Wondertan |
| 0006 | pinctrl: qcom: kaanapali: mark egpio as a GPIO pin function | Bartosz Golaszewski |
| 0007 | PCI: qcom: kaanapali: optional pcie_sm PWR_CTRL override across suspend | ours |

## 0054-q92k (5 patches)

q92k = q92j + `0054-q92k`. Kernel release `7.4.0-rc4-iceland-00853-g7b225a54556f`, tree `0878e2fef260`.

| # | Patch | Author |
|---|---|---|
| 0001 | efi: efivars: Don't dereference NULL __efivars in efivar_lock() | Ard Biesheuvel |
| 0002 | efivarfs: fix off-by-one in efivar_validate() variable name matching | zhangchujun |
| 0003 | soundwire: qcom: Prevent pconfig buffer overflow in qcom_swrm_stream_alloc_ports() | Lee Jones |
| 0004 | remoteproc: core: Fix integer overflow in rproc_check_carveout_da() | Lee Jones |
| 0005 | remoteproc: elf_loader: Fix overflow in rproc_elf_load_segments() | Lee Jones |

## 0055-q92l (57 patches)

q92l = q92k + `0055-q92l`. Kernel release `7.4.0-rc4-iceland-00910-g29918b7e32bd`, tree `afc5a76d1053`.

| # | Patch | Author |
|---|---|---|
| 0001 | interconnect: qcom: bcm-voter: Clear the ALC vote left by the bootloader | Michael Auer |
| 0002 | interconnect: qcom: bcm-voter: clear the ALC vote only behind a switch | ours |
| 0003 | interconnect: qcom: Don't read back BCMs without an RPMh address | Venkat Yadlapati |
| 0004 | interconnect: qcom: Propagate BCM vote commit errors | getfeus |
| 0005 | regulator: core: flush deferred disables before suspend | Jiale Yao |
| 0006 | regulator: core: Flush delayed disable_work before releasing supply in regulator_unregister() | Lee Jones |
| 0007 | rcu/nocb: Keep lazy timer intact on second lazy callback | Chris Wiseman |
| 0008 | workqueue: Skip non-freezable workqueues in freeze and thaw | Samuel Wu |
| 0009 | PM: runtime: Add memory barrier before reading last_busy | Rafael J. Wysocki |
| 0010 | PM: runtime: Avoid suspends without respecting autosuspend delay | Rafael J. Wysocki |
| 0011 | PM: runtime: Update last_busy in all rpm_idle() paths | Rafael J. Wysocki |
| 0012 | cpuidle: Respect latency constraints when accounting below misses | Christian Loehle |
| 0013 | cpuidle: Skip miss accounting for timer broadcast fallbacks | Christian Loehle |
| 0014 | PM: suspend: Clear events_check_enabled on early error | Samuel Wu |
| 0015 | cpuidle: Fix UAF of removed CPU PM domains | Loic Poulain |
| 0016 | PM: clk: Report clock enable failures from pm_clk_resume() | Abel Vesa |
| 0017 | pmdomain: core: Add tracepoints for domain state changes | Abel Vesa |
| 0018 | pmdomain: Make genpd_get_from_provider() always return on first match | Geert Uytterhoeven |
| 0019 | pmdomain: core: clear states after freeing them | Anfernee Cao |
| 0020 | firmware: arm_scmi: Skip unused performance-domain devices | Sudeep Holla |
| 0021 | firmware: arm_scmi: Free mailbox state on mapping failure | Sudeep Holla |
| 0022 | firmware: arm_scmi: Unregister notifier on enable failure | Sudeep Holla |
| 0023 | firmware: arm: scmi: Don't mark OPPs as turbo without a sustained frequency | Dale Whinham |
| 0024 | thermal: sysfs: take the zone lock in the tzp attribute handlers | Yu Zhang |
| 0025 | soc: qcom: aoss: fix cooling device use-after-free on teardown | Anup Vishwakarma |
| 0026 | soc: qcom: aoss: bound the cooling devices to the binding | Anup Vishwakarma |
| 0027 | remoteproc: qcom: q6v5: Put QMP handle on interconnect failure | Gopikrishna Garmidi |
| 0028 | power: supply: qcom_battmgr: treat a start threshold of 0 as none | Brandon Williams |
| 0029 | usb: dwc3: qcom: Restore DP/DM wake IRQ trigger types on unbind | Felipe Infante de Castro |
| 0030 | mm/vmscan: flush deferred writable TLB entries before unlocking the folio | David Hildenbrand (Arm) |
| 0031 | mm: mglru: splice all generations when reparenting a memcg | Shakeel Butt |
| 0032 | mm: vmscan: allow writeout of swapcache folios without anon mappings | Nhat Pham |
| 0033 | workqueue: Skip redundant unbound updates during CPU bringup | Saurabh Sengar |
| 0034 | workqueue: Fix drain_workqueue() missing work items chained across pwqs | Tejun Heo |
| 0035 | workqueue: fix cancel_work_sync() on ordered workqueues | Alice Ryhl |
| 0036 | Revert "drm/bridge: aux-hpd: Report the last HPD state when HPD is enabled" | ours |
| 0037 | drm/bridge: aux-hpd-bridge: replay last HPD status on hpd_enable | Yongxing Mou |
| 0038 | drm/msm/dp: clear AUX_TRANS_CTRL on reset and enable HPD_REFTIMER | Robert Ijtsma |
| 0039 | usb: typec: displayport: correct DP sink plug/receptacle pin parsing | Jignesh Patel |
| 0040 | drm/msm/gem: Deal with partial mmap's in fault path | Rob Clark |
| 0041 | drm/msm: Cleanup if pages_to_sg() fails | Rob Clark |
| 0042 | drm/msm/adreno: Improve AHB error messages | Rob Clark |
| 0043 | drm/msm/adreno: Register GPU debugfs only on the primary minor | Konrad Dybcio |
| 0044 | drm/msm/snapshot: Do not keep an error pointer as the atomic state | Anton Protopopov |
| 0045 | drm/msm: Use div64_u64() for the retired-submit GPU clock | EMCP333 |
| 0046 | drm/msm/adreno: Soften no-firmware message | Rob Clark |
| 0047 | soc: qcom: pmic_glink_altmode: Report HPD low when leaving DP alt mode | Joonhoe Kim |
| 0048 | drm/msm: Hold runpm ref in set_sysprof() | Rob Clark |
| 0049 | drm/msm: Report no GPU time for a submit killed by hangcheck | Fabricio Akio |
| 0050 | drm/msm/a8xx: optional msm-next A840 workaround values (msm.a8xx_eco_msmnext) | ours |
| 0051 | Input: nt36536: turn the controller's pen scanning on after every firmware download | John Stockdale |
| 0052 | Input: nt36536: broker the OPP pen handshake between the controller and userspace | John Stockdale |
| 0053 | Input: nt36536: take the pen's pressure and buttons from userspace | John Stockdale |
| 0054 | Input: nt36536: give the touch and pen devices an identity and the pen its parent | John Stockdale |
| 0055 | Input: nt36536: hold the pen in proximity across the controller's blink before contact | John Stockdale |
| 0056 | Input: nt36536: injected pen buttons follow the tool's proximity | John Stockdale |
| 0057 | Input: nt36536: report the pen in the finger's frame | ours |

## 0056-q92m (48 patches)

q92m = q92l + `0056-q92m`. Kernel release `7.4.0-rc4-iceland-00958-g673a9c28d20f`, tree `a5e10db58705`.

| # | Patch | Author |
|---|---|---|
| 0001 | drm/msm/a8xx: survive A840's GMU failing its first calibration | Doctor Logix |
| 0002 | drm/msm/a6xx: read the GMU's errors from its debug queue | Doctor Logix |
| 0003 | clk: qcom: gpucc-kaanapali: keep the central broadcast and sleep clocks on | Doctor Logix |
| 0004 | drm/msm/a6xx: drop the host's bus vote once the GMU votes bandwidth | Doctor Logix |
| 0005 | drm/msm/adreno: Fix invalid drvdata typecast in adreno_remove() | Akhil P Oommen |
| 0006 | drm/msm/dpu: run the vblank disable before detaching the encoder | Doctor Logix |
| 0007 | drm/msm/dpu: COLOR_ENCODING and COLOR_RANGE plane properties | Doctor Logix |
| 0008 | drm/msm/dsi: phy: 7nm: program slave PLL_SYSTEM_MUXES on bonded PHY | DANIIL |
| 0009 | arm64: dts: qcom: kaanapali: stop the local timer in the deep CPU idle states | Doctor Logix |
| 0010 | interconnect, llcc: qcom: kaanapali: match stock BCM and ISLAND1 sleep votes | Doctor Logix |
| 0011 | scsi: ufs: qcom: set runtime autosuspend delay to 500 ms | Doctor Logix |
| 0012 | clk: qcom: clk-rpmh: send initial sleep vote for active-only clocks | Travis Geisinger |
| 0013 | arm64: dts: qcom: kaanapali-oneplus-iceland: disable the unused static TPDMs | ours |
| 0014 | drm/msm/gpu: aim the GPU at 75-80% busy and cap its rises | Doctor Logix |
| 0015 | drm/msm/gpu: limit the first active downstep to one OPP | Doctor Logix |
| 0016 | drm/msm/gpu: try the OPP below when the GPU stays calm | Doctor Logix |
| 0017 | drm/msm/a8xx: turn on BCL, CLX and the IFF/PCLX limits on A840 | Doctor Logix |
| 0018 | drm/msm/a8xx: set every unused field of the GX dependency vote | Doctor Logix |
| 0019 | drm/msm/adreno/a6xx: Mark cxpd device_link as stateless | Akhil P Oommen |
| 0020 | Bluetooth: hci_qca: runtime-suspend wakeup-capable GENI UART during IBS sleep | Doctor Logix |
| 0021 | serial: qcom-geni: runtime-resume non-console ports around system suspend/resume | Doctor Logix |
| 0022 | scsi: ufs: qcom: power down UFS on Kaanapali during system suspend | Doctor Logix |
| 0023 | usb: dwc3: qcom: reset the controller after a host session | Doctor Logix |
| 0024 | phy: qcom: qmp-combo: keep the USB user count across DisplayPort | Doctor Logix |
| 0025 | drm/msm/dpu: keep command-mode vblank accounting across short flip gaps | Doctor Logix |
| 0026 | drm/msm/dsi: fire DCS reads on the link they belong to | DANIIL |
| 0027 | Input: nt36536: broker the OPP stylus handshake | Doctor Logix |
| 0028 | power: supply: qcom_battmgr: take what a Kaanapali PD source offers at 9 V | Doctor Logix |
| 0029 | drm/msm/dp: drop the dp_max_lanes debug parameter | ours |
| 0030 | drm/msm/dpu: drop the GLITCHFIX bandwidth floor and clock margin switches | ours |
| 0031 | drm/msm/dsi: drop the opt-in bonded slave PLL save / restore | ours |
| 0032 | PM / devfreq: scmi-qcom-memlat: drop the stock_gating option | ours |
| 0033 | iommu/io-pgtable-arm: drop the contiguous hint and its switch | ours |
| 0034 | usb: dwc3: qcom: drop the rpm_icc_avg_kbps / rpm_icc_peak_kbps votes | ours |
| 0035 | PCI: qcom: drop the PARF halt switch and the FROMLIST it gated | ours |
| 0036 | drm/msm/a8xx: drop msm.a8xx_legacy_protect | ours |
| 0037 | drm/msm/a8xx: drop msm.a8xx_kgsl_eco, msm-next's table supersedes it | ours |
| 0038 | drm/msm/a8xx: msm.a8xx_eco_msmnext on by default | ours |
| 0039 | drm/msm/a8xx: msm.a8xx_preempt_init_reset on by default | ours |
| 0040 | drm/msm/a8xx: msm.a8xx_irq_fence_wait on by default | ours |
| 0041 | drm/msm/dpu: msm.dpu_idle_rr_qos_release on by default | ours |
| 0042 | drm/msm/dpu: iceland: flush the shared dual-DSI video CTL once by default | ours |
| 0043 | PCI: qcom: run the shutdown() action unconditionally, as upstream | ours |
| 0044 | drm/msm/dsi/phy: drop msm.dsi_phy_muxes_first, the write is upstream | ours |
| 0045 | misc: fastrpc: fastrpc.lifetime_fixes on by default | ours |
| 0046 | interconnect: qcom: bcm-voter: clear_alc on by default | ours |
| 0047 | PCI: qcom: kaanapali: pcie_sm override on by default | ours |
| 0048 | ASoC: qcom: sc8280xp: sdw_resume_restart on by default | ours |

## 0057-q92n (50 patches)

q92n = q92m + `0057-q92n`. Kernel release `7.4.0-rc4-iceland-01008-g8132efa41eb1`, tree `556aefa42852`.

| # | Patch | Author |
|---|---|---|
| 0001 | power: supply: iceland-supervooc: tests follow the 85 % end | ours |
| 0002 | power: supply: iceland-supervooc: stock's battery and case temperature caps | ours |
| 0003 | power: supply: iceland-supervooc: start window 16.0 .. 44.0 C | ours |
| 0004 | drm/msm/a8xx: Add missing preempt_record_size | Rob Clark |
| 0005 | arm64: dts: qcom: kaanapali: Mark the DCC TPDM as failed | Joonhoe Kim |
| 0006 | usb: typec: ucsi: Retry if notification enable timesout | Mark Pearson |
| 0007 | drm/msm/dpu: reject undersized gamma LUT blobs | Xu Qianhui |
| 0008 | drm/msm/dp: skip the link teardown after a failed enable | Burke Cates |
| 0009 | drm/msm/dp: skip sink requests while the mainlink clocks are off | Yongxing Mou |
| 0010 | ASoC: qcom: audioreach: Use the exact PCM media-format payload size | Lorenzo Golluscio |
| 0011 | drm/msm/dsi: skip dsi_wait4video_eng_busy() when BLOCK_DMA_WITHIN_FRAME is set | Vladimir Bely |
| 0012 | drm/msm/dsi: count DCS commands and their waits per link in debugfs | ours |
| 0013 | drm/connector: report out-of-band IRQ_HPD events | Dmitry Baryshkov |
| 0014 | drm/connector: pass down IRQ_HPD to the drivers | Dmitry Baryshkov |
| 0015 | drm/bridge: pass down IRQ_HPD to the drivers | Dmitry Baryshkov |
| 0016 | drm/bridge: pass extra events to the HPD callback | Dmitry Baryshkov |
| 0017 | drm/bridge: aux-hpd: let drivers pass IRQ_HPD events | Dmitry Baryshkov |
| 0018 | drm/msm/dp: handle the IRQ_HPD events reported by USB-C | Dmitry Baryshkov |
| 0019 | soc: qcom: pmic-glink-altmode: pass down HPD_IRQ events | Dmitry Baryshkov |
| 0020 | usb: typec: ucsi: huawei-gaokun: pass down HPD_IRQ events | Dmitry Baryshkov |
| 0021 | drm/msm/dp: add support to send ACT packets for MST | Abhinav Kumar |
| 0022 | drm/msm/dp: add support to enable MST in mainlink control | Abhinav Kumar |
| 0023 | drm/msm/dp: no need to update tu calculation for mst | Abhinav Kumar |
| 0024 | drm/msm/dp: always program MST_FIFO_CONSTANT_FILL for MST use cases | Abhinav Kumar |
| 0025 | drm/msm/dp: add support for sending VCPF packets in DP controller | Abhinav Kumar |
| 0026 | drm/msm/dp: add support for MST channel slot allocation | Abhinav Kumar |
| 0027 | drm/msm/dp: replace power_on with active_stream_mask | Abhinav Kumar |
| 0028 | drm/msm/dp: factor out _helper variants of bridge ops accepting a panel | Abhinav Kumar |
| 0029 | drm/msm/dp: add link_ready to manage link-level operations | Yongxing Mou |
| 0030 | drm/msm/dp: add msm_dp_display_get_panel() to initialize DP panel | Abhinav Kumar |
| 0031 | drm/msm/dp: introduce dp_mst_drm module | Yongxing Mou |
| 0032 | drm/msm/dp: add MST connector creation and topology callbacks | Yongxing Mou |
| 0033 | drm/msm/dpu: pass msm_display_info to dpu_encoder_get_intf() | Yongxing Mou |
| 0034 | drm/msm/dpu: use stream_id to select MST interfaces | Yongxing Mou |
| 0035 | drm/msm/dpu: add per-stream MST encoders | Yongxing Mou |
| 0036 | drm/msm/dp: move link capabilities to dp_link | Yongxing Mou |
| 0037 | drm/msm/dp: add atomic stream handling for MST | Yongxing Mou |
| 0038 | drm/bridge_connector: suppress hotplug for IRQ_HPD without status changes | Yongxing Mou |
| 0039 | drm/bridge_connector: avoid detect-based HPD notifications for DisplayPort | Yongxing Mou |
| 0040 | drm/msm/dp: add HPD callback for dp MST | Abhinav Kumar |
| 0041 | drm/msm/dp: wire MST helpers into atomic check and commit paths | Yongxing Mou |
| 0042 | drm/msm/dp: mark the SST bridge disconnected when mst is active | Abhinav Kumar |
| 0043 | drm/msm/dp: enable MST on capable sinks | Abhinav Kumar |
| 0044 | drm/msm/dp: mark the SST bridge disconnected when an MST-capable sink is present | Abhinav Kumar |
| 0045 | drm/msm/dp: wake threaded handler for HPD IRQs | Yongxing Mou |
| 0046 | drm/msm/dp: ignore IRQ HPD latched together with an unplug | Yongxing Mou |
| 0047 | drm/msm/dp: select MST stream bpp during atomic check | Yongxing Mou |
| 0048 | drm/msm/dp: suspend and resume the MST topology across system sleep | Joonhoe Kim |
| 0049 | drm/msm/dpu: with colour management, use one LM up to the mixer width | Joonhoe Kim |
| 0050 | drm/msm/dp: add an msm.dp_mst switch for MST | ours |
