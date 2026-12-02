# Orchid Clock checks

The host test covers all 86,400 seconds of a day, including noon and midnight.
At each native flower scale, the integer nectar endpoint agrees with the
source equation within half a pixel. Geometry checks compare all 72 marks
with coordinates captured from the supplied canvas functions. They verify
distinct centers inside every display, compiled tables, and reproducible
artwork. An independent path evaluation checks the nectar mask pixel by pixel,
including the split where the center column covers part of the throat.

The reports and screenshots directly in this directory cover version 1.0.1,
which has no digital caption. All six native emulators installed the same
1.0.1 PBW. The captures show changing seconds and natural noon and midnight
rollovers. Each target logged four frames over approximately 4.2 seconds.
Capture checks compare each requested pose with the latest native frame log.

Logged render times ranged from 1 to 32 milliseconds, with at least 61,388
bytes of free heap. `correction.json` records visual inspection of five poses
on every target at native size. The flower silhouette, hour and minute marks,
and nectar remain in their original positions on round, rectangular, color,
and monochrome screens.

`independent-build.json` records a build from the historical 1.0.1 source
archive, with six native code and resource payload comparisons. The archive
and PBW are not tracked here. Historical archive metadata remains in
`../release/orchid-clock-1.0.1-documentation-refresh.json`.

[1.0.2/](1.0.2/) contains separate reports and screenshots for version 1.0.2,
which adds the optional bottom digital clock. Those captures cover all six
platforms, both clock settings, persistence after restart, changing seconds,
and natural noon and midnight rollovers. Its `validation.json` records render
times of 2 to 32 milliseconds and at least 60,368 bytes of free heap. There
is no independent source-archive build report for 1.0.2 here.

These reports describe the PBWs identified by their recorded hashes. They
do not validate later source changes, including removal of the unused setting.

Emulator captures show the native renderer. They do not measure battery use
or establish whether the minute spots are readable on a physical watch.
