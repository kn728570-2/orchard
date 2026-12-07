# Agent guide: from Orchard RAM boot to a Debian compute worker

This guide is for a developer or AI agent bringing up an Intel-modem iPhone 7 (D101, A10) as a native ARM64 Debian worker. It also provides a starting workflow for other boards; consult their own device descriptors instead of copying D101's hardware settings.

Read Orchard's [AGENTS.md](https://github.com/OrchardLinux/orchard/blob/main/AGENTS.md) and [CONTRIBUTING.md](https://github.com/OrchardLinux/orchard/blob/main/CONTRIBUTING.md) first. Their rules govern all Orchard work. This guide supplements them; it does not replace them. Review the [D101 field report](../d101-debian.md) when using this guide beside that report. The historical campaign ran Debian over USB NFS and then internal NVMe. The current Orchard Debian distribution is a proposed integration, not an existing tested release. The procedure below is a plan using supported Orchard interfaces; it is not a claim that the entire sequence has been run on current upstream.

## 1. Establish the task and protect the working system

- Identify the board, intended root (RAM, NFS or installed), exact desired test and scope of permission. Read the device's current descriptor and open work. Reserve the device with its operator; do not touch a running worker just because it is connected.
- Read the existing logs, source and prior acceptance before changing anything. Keep the known-good artifacts and their hashes. Work in a separate checkout/branch and keep device-specific host settings uncommitted.
- Obtain permission for each physical boot, and separate explicit permission for installation, storage writes, reboot or shutdown. One attempt per approval. No automatic retry loops, no force restart, and no touching another attached device.
- Use a trusted host and isolated USB/test network. Keep keys, root images, device identifiers, firmware, calibration and live device-tree dumps private. Never disable authentication, storage protections or thermal limits to make a test pass.
- Record exact Orchard/tools/kernel/loader revisions, board, toolchain, kernel release, DTB, module and image hashes, host and guest clocks, package inputs and available resources.

## 2. Prepare the host and check current tools

Follow the upstream [installation and development instructions](https://github.com/OrchardLinux/orchard#start) for the Orchard CLI. Inspect the installer or obtain the approved release; do not install software on someone else's host without permission.

In the chosen Orchard checkout:

```sh
git status --short
git rev-parse HEAD
orchard doctor
df -h .
```

Resolve reported prerequisites using the documented `orchard setup` options. Before a build, make sure the host has at least the upstream free-space minimum (currently 10 GB, including the actual cache/build volume). Do not delete shared caches, firmware or someone else's output. Use the checkout's own launcher, not whichever nightly happens to be on PATH.

For the examples below, set ORCHARD to the absolute path of that checkout; select the actual board (d101 here). BUILD_LIMIT is an operator-selected, finite timeout appropriate to the build, in seconds. Use the host's supported timeout mechanism (GNU timeout in the examples). Check each exit status before continuing.

```sh
timeout -k 5 "$BUILD_LIMIT" "$ORCHARD/bin/orchard" build \
  "$ORCHARD/examples/minimal-boot" --device d101
```

Read the build receipt and, if needed, `orchard build --explain`. Keep the exact artifact identities. A cached build is fine when all required inputs and hashes match. Never rebuild by directly invoking a producer or hand-assembling a payload in place of the normal build command.

## 3. Qualify the RAM baseline

After the operator confirms that the intended device is in DFU and authorizes one attempt, boot the verified minimal payload:

```sh
timeout -k 5 "$BOOT_LIMIT" "$ORCHARD/bin/orchard" run \
  "$ORCHARD/examples/minimal-boot" --no-build
```

Use an interactive terminal and check the selected device at the confirmation prompt. BOOT_LIMIT is a finite operator-selected boot/capture budget. The run command may finish uploading before Linux is ready. Read the serial console and kernel log and establish authenticated access using the [device protocol](https://github.com/OrchardLinux/orchard/blob/main/docs/device-protocol.md). Do not accept an unexpected SSH key; validate it through the appropriate trusted serial or out-of-band channel.

On the device, record board-compatible identity, `uname -m`, `uname -r`, kernel boot identity and the RAM root. Use commands available in that payload's actual BusyBox. Keep the rescue channel available. For a separate authorized RAM attempt, Orchard's [hardware-check example](https://github.com/OrchardLinux/orchard/tree/main/examples/hardware-check) can observe storage, PCIe, power and networking. Begin with read-only checks; keep internal storage unmounted. Configure any network test inputs locally and only run the checks authorized for the session.

**Pass:** the expected physical board runs the expected kernel and a working rescue shell. A successful upload alone is not a pass. Stop here if the baseline fails.

## 4. Prepare a private native Debian root

Use a separate native ARM64 Debian root with a pinned package/image manifest. Debian 13.7 was our historical baseline; choose and record the actual supported Debian release and architecture for the new work. Use an approved root-image or bootstrap procedure that preserves numeric owners, permissions, symlinks and the merged-/usr layout. A foreign-architecture bootstrap requires its own supported execution environment; do not confuse it with physical acceptance.

Install systemd, authenticated SSH and the minimal networking/toolchain packages into the disposable root. Preserve the existing host trust configuration. Set up the root's own host keys and approved client public key. Keep /dev, /proc, /sys and /run as real directories. Include the kernel's exact module tree under /usr/lib/modules/<release>; inspect embedded module releases, dependencies and required gadget/NFS support. A directory named for the new release can still contain old modules.

Keep this root separate from other boards' writable roots. Do not copy a live worker's credentials, private keys or network settings. Do not weaken the CLI's symlink restrictions to fit an entire Debian root into a RAM overlay. For the long-term distribution, follow the [distribution contract](https://github.com/OrchardLinux/orchard/blob/main/docs/distribution-contract.md): the distribution accepts Orchard's finished platform inputs via --inputs, keeps its packaging separate and is built by orchard build. No standalone Debian distribution builder is supplied by this guide.

## 5. Stage the NFS RAM handoff

Read the current [NFS runtime instructions](https://github.com/OrchardLinux/orchard/tree/main/boot/initramfs/nfs). The experimental Orchard path uses NFSv4.0 over TCP; the older D101 campaign used NFSv3. Do not transplant its old launcher or mount script.

Confirm the chosen kernel supports the USB controller/PHY, configfs, ECM or NCM, ACM and the matching NFS client. Use the pinned static AArch64 BusyBox. Create the exact /etc/orchard/nfs-root.json schema documented by the runtime, with a fresh private root UUID, profile d101, architecture aarch64, exact kernel release and SHA-256 digests of the root image and receipt. Keep it root-owned. The runtime checks those exact receipt bytes, the board, release and systemd ELF header; the writable export itself still requires a trusted host.

Prepare a dedicated NFSv4 export on the host. Select an isolated subnet, unused TCP port and export path; preserve numeric ownership and verify root ownership of the receipt and systemd over NFS. Scope access to the intended USB link and avoid interfering with other interfaces. Record the real host interface by physical USB identity, not a temporary name.

For the reviewed Orchard revision, the NFS README documents a staging entry point. The following is a template, not an unattended script. Set ROOT, BUSYBOX, KERNEL_DIR, NFS_PAYLOAD (a fresh directory), SERVER, ADDRESS (guest address/prefix), EXPORT and PORT to the validated private inputs. STAGE_LIMIT is an operator-selected finite timeout. Check the current README and CLI if they have changed. This staging step creates the RAM project; the build and boot still use Orchard's normal launcher.

```sh
timeout -k 5 "$STAGE_LIMIT" "$ORCHARD/bin/orchard" python -m orchard.image.nfs \
  --receipt "$ROOT/etc/orchard/nfs-root.json" \
  --busybox "$BUSYBOX" --kernel-dir "$KERNEL_DIR" \
  --output "$NFS_PAYLOAD" --server "$SERVER" --address "$ADDRESS" \
  --export "$EXPORT" --port "$PORT" --function ecm --handoff manual

timeout -k 5 "$BUILD_LIMIT" "$ORCHARD/bin/orchard" build \
  "$NFS_PAYLOAD" --device d101 --busybox "$BUSYBOX" --kernel-dir "$KERNEL_DIR"
```

Use the matching loader/boot inputs prescribed by the current README when explicit overrides are necessary. If NFS is built into the kernel, the staging command can omit its module-tree argument as documented. Save the staging output/receipt and actual build manifest privately. ECM is the default; use NCM only when the host and board path are qualified. If the current build contract disallows or lacks the staging interface, stop and resolve that integration rather than bypass it.

## 6. Boot and complete the handoff

With a new single-attempt authorization, boot the verified NFS payload using the same bounded run command as step 3, substituting NFS_PAYLOAD. Confirm the intended physical USB device and its boot/profile/root identities.

Keep manual handoff until the host export and link are ready. Watch for an interface rename between discovery and address assignment; re-resolve the actual interface by stable physical identity and confirm address and route. Do not globally disable NetworkManager or alter unrelated adapters.

The experimental ACM rescue grants root access to the connected host. Use only a trusted host; do not expose it to an untrusted network. Confirm the serial port belongs to the selected unit. After the operator has approved the transition and the host has verified the export, request the documented handoff from that rescue shell:

```sh
touch /run/orchard/nfs-handoff
```

PID 1 performs the hard NFSv4 mount, validates the root, moves the required mount trees and switches into systemd. Leave the existing recovery logic in control; do not run a second switch_root from a child shell. The 60 s initial mount timeout is not a guarantee against blocked I/O. The manual request can wait indefinitely until the operator acts. Stop on mount or identity failure. Preserve logs and use the rescue path rather than retrying a failed transition blindly.

On the authenticated Debian SSH session, run the following read-only checks with short timeouts and record output and exit status:

```sh
timeout -k 5 10 uname -m
timeout -k 5 10 uname -r
timeout -k 5 10 cat /etc/os-release
timeout -k 5 10 ps -p 1 -o comm=
timeout -k 5 10 findmnt -n -o SOURCE,FSTYPE /
timeout -k 5 20 systemctl --failed --no-pager
timeout -k 5 20 systemd-analyze
```

Check the expected Debian identity, aarch64, systemd as PID 1, the intended NFS root and working authenticated management. Track failed units against the planned workload, not just the presence of an SSH prompt. The experimental NFS runtime is not the standard installed-device recovery protocol; do not assume automatic Orchard USB SSH discovery works. Use the validated key and connection configured for this root.

**Pass:** native Debian is running from the intended exported root, systemd is in control, access is authenticated and the required services are ready. A RAM rescue prompt or chroot is not sufficient.

## 7. Qualify the board's network, power and storage

Proceed one layer at a time without disturbing a working root:

- Wi-Fi: verify the board-specific firmware recipe, driver, scan, association, addressing, route, DNS and authenticated SSH. Do not publish the network credentials or hardware addresses. Keep the USB NFS link alive until an independent root is accepted.
- Power: read the available battery/charger and thermal sensors. Record status, units and observation window. Orchard's A10 thermal support added throttling from 80 °C and a 105 °C critical threshold in PR #646; the reported load test was on J171. D101 and J72b need their own qualification. Never deliberately approach the critical threshold; use an operator-approved conservative stop limit.
- Storage: inspect the live device tree, controller binding and namespace with read-only tools. If the HMB is populated at boot, use the observed live handoff rather than inventing a fallback. Check that the intended storage is read-only and unmounted for the hardware-check storage test. No format, partition change or raw write is part of this step.

## 8. Optional installed Debian root — separate authorization

The historical D101 local-root conversion reformatted the main data filesystem after backup. Do not repeat that procedure as a generic installer. No supported Debian distribution release is supplied here.

First produce a distribution that satisfies Orchard's contract and can boot its recovery. Review the current [installation protocol](https://github.com/OrchardLinux/orchard/blob/main/docs/install-protocol.md) and the distribution's actual install instructions. Obtain explicit approval for the precise storage plan, backup and restore procedure. Confirm the correct device, fresh layout inspection, backup integrity, sufficient space and intended partitions. Preserve unrelated storage and boot metadata.

Use the supported `orchard install` workflow only after these gates pass, and `orchard launch` for an already installed system on a separately approved boot. Do not execute a placeholder install or flash command. If a connection drops during a storage operation, the outcome is unknown; stop, preserve the receipt and inspect the fresh layout through the supported tool before asking the operator about recovery.

After installation, repeat step 6's Debian acceptance checks. Verify that / is the intended local filesystem and that the USB link is no longer required for the running root. Test management and a local workload before considering the node ready. The cold boot can still need a host. No forced poweroff or unplug test without separate approval.

## 9. Qualify native and distributed compilation

On the accepted Debian root, verify time synchronization before package work and preserve package-signature checks. Record native GCC target/version, job limits from actual RAM and CPUs, storage space, cache state and process/listener status. Keep a stable scheduler on the trusted network; Icecream is not an authentication boundary.

For a local smoke test, use a new private work directory, a small known C source and the actual compiler (not a cache or distributed wrapper):

```sh
timeout -k 5 10 /usr/bin/gcc -dumpmachine
timeout -k 5 10 /usr/bin/gcc --version
printf 'int main(void) { return 0; }\n' > hello.c
timeout -k 5 30 /usr/bin/gcc -O2 -o hello hello.c
timeout -k 5 10 ./hello
```

Run only in a fresh authorized directory and verify the ELF architecture and exit status. Record actual elapsed time with a qualified clock.

For the distributed test, start with an uncached client job and an explicit intended worker. Check the native daemon process, listener and scheduler registration; an active/exited unit is insufficient. Verify installed Icecream options before configuring wrappers or environment. Preserve the compiler environment identity. Match client, scheduler and worker job IDs, verify the worker actually executed the compiler and returned the object, then link or run the result. Exclude cache hits and local fallback; test the failure/control case with the intended test worker unavailable without disabling an occupied worker. Compare a matched local run. For sustained work, record frequency, temperature, throttling, memory, jobs and object returns, throughput, errors and any reset. Stop within the approved load/thermal budget.

**Pass:** local compilation and execution are accepted separately from remote worker execution. Record each result. No farm capacity claim follows from service startup alone.

## 10. Handle failures and record the result

Use these historical D101 checks before changing drivers:

| Symptom | Check first |
|---|---|
| Silent USB serial | Is the producer on physical UART while the capture listens to ACM? Is the capture window valid? |
| Gadget vanishes during setup | Re-resolve physical identity; check rename, carrier and host address. |
| NFS helper fails | Check the actual protocol, matching module/dependency closure and root ownership. For older NFSv3 work, check mount.nfs and libtirpc/NSS databases. |
| systemd SIGBUS or root I/O stalls | Check root transport and hard-mount semantics; never keep a soft verification mount as a running root. |
| Mount appears to succeed | Check exit status and mount postconditions. |
| Handoff stalls | Check PID 1, required mount moves, rescue lifetime and retirement of diagnostic processes before helpers disappear. |
| Modules refused | Check embedded vermagic, matching release/config and actual module dependencies. |
| Storage missing | Check live HMB handoff, PCIe enumeration and NVMe binding separately. |
| Compiler service active, no object returned | Check real process/listener, assignment, worker execution, wrapper recursion, cache/fallback and compiler environment. |

If a new candidate fails, retain the first failing evidence and its artifact hashes. Do not overwrite the accepted payload. Identify the failing boundary, make a scoped change, add a regression case and ask for the next authorized attempt. Restore the known-good artifact/configuration only through the appropriate reviewed host/recovery procedure. Release the device reservation and clean up only your own temporary resources.

Use the five Bring-up Timing Qualification (BTQ) obligations when recording evidence: Coverage, Retention, Feasibility, Lifetime and Qualification. Check producer/channel/clock/window, trace completeness and loss, observer cost, dependency survival and the actual workload/model. Missing or incomplete observations may leave a question open; they are not automatic hardware failures.

For every test record: run ID/date, source and artifact hashes, board/profile, approved action, exact command, exit status, timeouts, clock/window, input/workload, output and retained logs, expected/actual behavior, first failure, remaining unknowns and cleanup. Mark each planned gate PASS, FAIL, SKIP or UNRESOLVED with the reason. Keep private raw evidence separate from sanitized public excerpts.

## 11. Prepare the contribution

Follow upstream repo boundaries: Orchard for device data/build/runtime and bring-up docs, tools for the host CLI, linux/m1n1 for their respective sources, and the agreed separate distribution repository for Debian. One topic per PR. Do not replace upstream's root AGENTS.md. Use the normal test command from the exact checkout:

```sh
PYTHONPATH=$PWD/src python3 -m unittest discover -s tests
```

Apply an appropriate finite timeout and record the actual result. For a physical result, record the exact tested revision and image. For historical documentation, identify its historical revision and ask maintainers about fresh device testing. Do not mark an upstream feature working until physically accepted. Preserve source attribution, license and the actual author's sign-off where required; disclose AI assistance per Orchard's instructions. Do not modify the changelog without approval. Review the clean public diff for private data and obtain approval before pushing/submitting.

Useful upstream references: [RAM development](https://github.com/OrchardLinux/orchard/blob/main/docs/ram-development.md), [NFS runtime](https://github.com/OrchardLinux/orchard/tree/main/boot/initramfs/nfs), [distribution contract](https://github.com/OrchardLinux/orchard/blob/main/docs/distribution-contract.md), [device protocol](https://github.com/OrchardLinux/orchard/blob/main/docs/device-protocol.md), [install protocol](https://github.com/OrchardLinux/orchard/blob/main/docs/install-protocol.md), [A10 thermal update](https://github.com/OrchardLinux/orchard/pull/646). Reviewed source checkpoint: c02f8632d30f190a65857ce69ad1176191395c36. Re-read current instructions before use.
