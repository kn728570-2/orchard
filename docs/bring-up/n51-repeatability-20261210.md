# N51: cross-boot observation repeatability, 2026-12-10

Physical Apple A7 iPhone 5s (N51). Research by kn728570-2, Aegis Automated
Solutions Consortium. This is complementary hardware research, not an
Orchard installation or driver qualification run. See the existing
[N51 device support record](../devices/n51.md).

## Results

Two boot comparisons against the same reference population:

| Observations compared | Changed | Identical | Identical (%) |
| ---: | ---: | ---: | ---: |
| 41,984 | 8 | 41,976 | 99.980945 |
| 41,984 | 7 | 41,977 | 99.983327 |

The second comparison was recorded during a completed campaign of 43,264
observations, with no recorded faults in the included population. The
additional 1,280 observations are not part of the cross-boot comparison.
The earlier comparison used a retained checkpoint from an incomplete
campaign; it was calculated offline. The completed campaign recorded
its comparison in-band and passed the research regression and durable
readback checks. These are operator-reported results, not an independent
replay of the original measurements.

Some differences from the earlier comparison did not recur in the
second. Equality across a pair of boots is not evidence of permanent
invariance, and the included population does not establish complete
platform coverage. The counts do not establish a statistical failure
probability or functional driver correctness.

## Relevance to Orchard

The device catalogue distinguishes working, anticipated and unavailable
features. Cross-boot repeatability can complement the existing
functional checks, without changing the catalogue's status claims.
For ordinary Linux driver and workload qualification, retain the board
identity, exact software revision, test conditions, observed result,
and limitations alongside each measurement. Retain incomplete attempts
as well as successful ones.

N51 already has documented WLAN, charging and battery reporting. Further
contributions can build on the standard Linux driver interfaces and
sustained workload tests, in consultation with the maintainers.

## Scope and provenance

The original research records and full evidence custody are retained by
the contributor. This note reports aggregate observations; it does not
publish raw dumps or describe hardware access procedures. No new kernel,
driver, firmware recipe, device descriptor, or installer change is
proposed. No new Orchard boot or feature test is claimed by this note.
