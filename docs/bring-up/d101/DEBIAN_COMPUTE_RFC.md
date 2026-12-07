# RFC: a native Debian compute-worker profile for Orchard

We've been using an Intel-modem iPhone 7 (D101, A10) as a small native ARM64 Linux machine. In November we brought it up on Debian 13.7 over USB/NFS, then moved the root filesystem onto internal NVMe. It now has a working native GCC 14.2 toolchain, ccache, Icecream and SSH management. This is a useful workload for old phones even without a desktop or GPU acceleration.

We'd like to bring that work into Orchard rather than maintain a separate boot and kernel stack.

## What we propose

Start with a headless Debian ARM64 distribution that consumes Orchard's existing kernel, loaders and static tools through the [distribution contract](https://github.com/OrchardLinux/orchard/blob/c02f8632d30f190a65857ce69ad1176191395c36/docs/distribution-contract.md). Let Orchard's build tooling supply those parts and record their provenance. Keep distribution packaging separate from board support and shared drivers.

For the first milestone, use the existing [NFS runtime](https://github.com/OrchardLinux/orchard/tree/c02f8632d30f190a65857ce69ad1176191395c36/boot/initramfs/nfs) to boot Debian without changing device storage. From there, work toward an ordinary Orchard installation and a reproducible compute-worker profile. A full RAM root is optional; we would retain the existing overlay safety checks and use a suitable archive/image path for Debian's merged-/usr layout.

We already have provisioning scripts and historical notes covering root preparation, module selection, clock synchronization, native compilation and worker setup. They also capture some useful problems: clock skew broke package-signature validation, compiler wrappers could recurse, and sustained wireless transfers occasionally stalled. We'll adapt the reusable parts to Orchard rather than copy our old launch scripts or private root images.

## First acceptance milestone

Use a small public compilation workload. Record the Debian package manifest, kernel and platform inputs, native compiler version and local result. Start with an uncached client job assigned to the intended phone. Match the job ID and compiler invocation in the scheduler and worker logs, check successful object return and link or run the result, and rule out local fallback or a cache hit. Include a negative control with the intended worker unavailable, recording any fallback separately. Record elapsed time, job counts, cache state, memory use and failures, with a matched local compiler run for comparison.

For sustained jobs, collect die temperature, CPU frequency, throttling, throughput and any resets over a bounded workload. Orchard's [new A10 thermal support](https://github.com/OrchardLinux/orchard/pull/646) starts throttling at 80 °C and has a 105 °C critical threshold; the reported five-minute test was on an iPad 7, not D101. Use the supported thermal policy and stop if safety conditions are not met; don't deliberately drive a phone to its shutdown threshold.

Our November D101 baseline recorded an active iceccd service and a 0.151 s local hello-world build. The proposed distributed job test is the next acceptance milestone.

## Where should this live?

Would the maintainers prefer a dedicated Debian distribution repository alongside minimal-linux and omarchy-a, or a smaller initial example? We'd be happy to follow the existing project layout and submit the profile and any shared-tooling changes separately.

The immediate ask is agreement on that direction. We can bring the historical D101 field report and individual regression cases into their own contributions without tying this RFC to a kernel change.
