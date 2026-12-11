# N51 / S5L8960X: platform inventory and cross-boot repeatability, 2026-12-10

Physical Apple A7 iPhone 5s (N51), iPhone6,1, apple-4k (4096-byte pages).
Research by kn728570-2, Aegis Automated Solutions Consortium. This note
consolidates the physical observations recorded in the December 10 campaign
and relates them to Orchard's existing Linux platform implementation.

See [N51 device support](../devices/n51.md), the
[shared A7 device tree](https://github.com/OrchardLinux/linux/blob/6f022a996b9d5a4696cd5aa183085788641af508/arch/arm64/boot/dts/apple/s5l8960x.dtsi)
and the [N51 board device tree](https://github.com/OrchardLinux/linux/blob/6f022a996b9d5a4696cd5aa183085788641af508/arch/arm64/boot/dts/apple/s5l8960x-n51.dts).
The Linux sources below are pinned to `6f022a996b9d5a4696cd5aa183085788641af508`, the kernel
source in Orchard's upstream lock at 65a785b6.

## 1. Physical platform inventory

The census includes power management, CPU frequency control, interrupt
controller, watchdog and a separate pin-control campaign. Each entry below
records actual observations, the existing Linux implementation to which
they relate, and what remains to establish. The counts describe observed
32-bit words, not a count of unique documented registers. Counts from
overlapping campaigns are not added together.

| Subsystem | Physical evidence | Source relationship |
| --- | --- | --- |
| PMGR — power/clock management | Initial 192-word inventory completed without faults. Three 64-word windows contained 7, 32 and 32 nonzero words. The 640-word follow-up reproduced the base sample. Structured recurring patterns and a denser clock/domain array were observed. The reference census counted 228 nonzero of 36,864 PMGR words (0.61849%). | Shared DTS identifies `apple,s5l8960x-pmgr`, `apple,pmgr`, `syscon`, `simple-mfd`; [PMGR power-state driver](https://github.com/OrchardLinux/linux/blob/6f022a996b9d5a4696cd5aa183085788641af508/drivers/pmdomain/apple/pmgr-pwrstate.c). |
| CPU frequency control | Reference sample: 17 nonzero of 1,024 words (1.66016%). Supplemental deep samples included zero-valued observations. | `apple,s5l8960x-cluster-cpufreq`; [Apple SoC CPU DVFS driver](https://github.com/OrchardLinux/linux/blob/6f022a996b9d5a4696cd5aa183085788641af508/drivers/cpufreq/apple-soc-cpufreq.c) explicitly supports the A7 compatible. |
| AIC — interrupt controller | Reference inventory reported 9 nonzero in one sample and 64 nonzero of 1,024 in another. Supplemental inventory found structured interrupt-target, mask-bank and per-CPU state. The completed repeat campaign added five deep samples: three all-zero and two with one nonzero word each. One other region did not complete in the earlier campaign and is excluded. | `apple,s5l8960x-aic`, `apple,aic`; [Apple AIC driver](https://github.com/OrchardLinux/linux/blob/6f022a996b9d5a4696cd5aa183085788641af508/drivers/irqchip/irq-apple-aic.c). |
| WDT — watchdog | Reference sample: 3 nonzero of 1,024 words (0.29297%). Two counter-like words changed in both boot comparisons. Supplemental samples were all-zero. | `apple,s5l8960x-wdt`, `apple,wdt`; [Apple watchdog driver](https://github.com/OrchardLinux/linux/blob/6f022a996b9d5a4696cd5aa183085788641af508/drivers/watchdog/apple_wdt.c). |
| Pinctrl / GPIO | Separate 6,144-word combined AIC/pinctrl campaign completed with zero faults and passed its regression and durable-readback checks. Two pinctrl samples contained 140 and 0 nonzero words respectively. | [Apple pinctrl/GPIO driver](https://github.com/OrchardLinux/linux/blob/6f022a996b9d5a4696cd5aa183085788641af508/drivers/pinctrl/pinctrl-apple-gpio.c); board wiring is in the N51 DTS. Pinctrl is supplemental coverage, not assigned to the reference comparison population. |

A nonzero count is an observation of the state at acquisition; it is not
a measure of how much of the silicon is implemented. Zero-valued samples
are retained as observations rather than interpreted as absent hardware.
The PMGR census demonstrates recurring structure and high repeatability,
but the current report does not determine every field's semantics.
Source relationships are based on the pinned Linux source; matching a
subsystem name does not prove that each observed word is consumed by
the linked driver.

## 2. Campaign and custody history

| Campaign | Completed observations | Recorded faults within completed observations | Outcome | Evidence identifier (SHA-256 prefix) |
| --- | ---: | ---: | --- | --- |
| Carve6 | 192 | 0 | Initial PMGR inventory; regression and durable readback passed | 3bab5a91 |
| Carve7 | 640 | 0 | Expanded ten-window inventory; regression and durable readback passed | 67b4f56f |
| Carve8 | 2,368 | 0 | Deep inventory; regression and durable readback passed | d6645eaa |
| Carve9 | 41,984 | 0 | Complete reference dump; exact regression; journal recovered and resealed | abb5f62f |
| Carve10 | 6,144 | 0 | Supplemental AIC/pinctrl inventory; regression and durable readback passed | 3af981f8 |
| Carve11 | 43,264 | 0 | Partial checkpoint retained; later operation did not complete; overall FAIL | Retained checkpoint |
| Carve12 | 43,264 | 0 | COMPLETE; exact regression; durable readback passed; in-band comparison | f3365515 |

Several first attempts failed before acquisition due to a host USB race.
Carve9's acquisition itself completed, but the original journal exceeded
the configured recording budget. The retained journal was subsequently
recovered, resealed and checked by durable readback. Carve11's completed
observations were retained for offline comparison; its overall outcome
remains FAIL. The final carve12 campaign completed normally. Its
`CENSUS_DUMP.json` receipt has recorded SHA-256 prefix `45a96ca1`.
The identifiers above are prefixes, not full digest verification.

## 3. Cross-boot comparison by subsystem

Both comparisons use exactly the 41,984-word reference population.
The final acquisition includes 1,280 additional words, which have not
been included in the comparable population.

| Subsystem with recorded differences | Carve11 vs reference | Carve12 vs reference | Observed character |
| --- | ---: | ---: | --- |
| PMGR | 2 | 3 | Two status-like words; one additional domain-related word in the final comparison |
| AIC | 4 | 2 | Counter-like/event-related state; two earlier differences did not recur |
| WDT | 2 | 2 | Counter-like state |
| Total differing | 8 | 7 | Pairwise observations |
| Total identical | 41,976 | 41,977 | Exact equality within each comparison |
| Identical (%) | 99.980945 | 99.983327 | Denominator 41,984 |

No differences were reported for the other included observations in
either comparison. The earlier comparison was calculated offline from
the retained checkpoint; the later comparison was computed and recorded
during a completed run.

The AIC result is particularly instructive: some event-related state
matched in the last boot pair after differing in the earlier one.
Matching in a single comparison is therefore not sufficient to
classify a word as immutable. These measurements support repeatability
under the observed boot conditions, not a universal static-state model.

## 4. Relationship to the rest of the A7 Linux platform

The shared A7 DTS and Orchard's N51 feature record already describe the
following additional blocks. They are not new physical results of the
December 10 census.

| Area | Existing Orchard/Linux source evidence | Current qualification boundary |
| --- | --- | --- |
| GPU | `apple,s5l8960x-gpu` in the shared DTS; [A7 GPU bring-up](gpu/a7-g3.md) | N51 catalogue records the experimental driver path, but no N51 GPU desktop run. No GPU census result in this campaign. |
| MCA / audio | `apple,s5l8960x-mca`, `apple,s5l8960x-mca-tdm`; N51 catalogue records working speaker and microphone | Existing audio tests establish useful functionality. No new MCA census evidence here. |
| USB complex | Shared DTS describes the A7 USB complex, PHY, DWC2, EHCI and OHCI; N51 catalogue distinguishes serial, network and host support | New USB function or host-mode qualification is not established by the host connection or census. |
| Internal storage | `apple,s5l8960x-ans`; existing N51 catalogue records installation and boot from internal storage | This campaign does not establish a new installation or sustained storage workload. |
| WLAN | Existing N51 catalogue records BCM43342 HSIC WLAN connectivity | No new WLAN throughput or endurance result from this census. |

For future Orchard qualification, use existing driver interfaces and
board-level tests: sustained CPU workloads and frequency reporting,
interrupt-driven workload stability, GPIO input/output behavior through
Linux, and documented GPU, audio and USB functionality. Record software
identity, boot conditions, workload, duration and repeatability. Keep
device-specific wiring in board data and shared functionality in the
shared A7 implementation, as described in CONTRIBUTING.md.

## 5. Evidence boundary

This is a subsystem-level physical inventory and source cross-reference
compiled from the contributor's recorded campaign. The original
measurements and full evidence custody remain with the contributor; the
raw word-by-word dump has not been independently replayed for this
document. The report does not establish individual field definitions,
complete platform coverage or new Orchard feature statuses. It changes
no driver, device tree, firmware recipe or generated catalogue.

## 6. Raw records attached (2026-12-10)

The word-level dumps and their seals are attached under
n51-repeatability-20261210-evidence/ in this branch so the
comparisons above can be replayed without the contributor's
host. Router/broker journals (tens of MB per campaign) remain
with the contributor; their SHA-256 pins are in the seal files.

- carve6b-pmgr-dump.json — PMGR 192-word inventory — c5940fe04705545dc6825e849a12caa87e8f2512a38e0b997c7b56cf4d718bf4
- carve7b-pmgr-dump.json — PMGR 640-word inventory — 835221992a671482be03636d11787463d1423e353912b57927e9ab222bce8420
- carve9-pmgr-dump.json — complete PMGR census (41,984 words) — 83c04311f074680de49ffb70d83beaa8065ca7c9f8f4e021fc88eb5640d92e73
- carve10-aic-pinctrl-dump.json — AIC/pinctrl inventory (6,144 words) — 0f5b60343c6996ad2901c9597ad7e0255762bd97d26a27013b866ec6d53955e9
- carve12-census-dump.json — repeat census + baseline diff (43,264 words) — 45a96ca1a856081aa80b6d6621e71b73aff91a6d6e8e04c28419328f00b16bcf
- carve*-seal.json / carve*-run-status.json — per-campaign durable seals and run statuses (see files)

Dump JSON schema: windows maps hex base to an array of hex-string
32-bit words in address order; faults lists flat word indices
whose reads faulted (sentinel-tagged in the canonical hash);
nonzero_per_window counts non-fault nonzero words. Carve12's
record additionally carries diff_vs_carve9 (status, differing-word
count, and a capped address/value sample) computed against the
carve9 file above, whose canonical hash recomputes to abb5f62f
(prefix in section 2).

Section 5's boundary is accordingly narrowed: the raw dumps are
now in-tree and independently replayable from the files above;
full transport journals and boot receipts remain contributor-side.
