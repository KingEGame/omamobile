<!-- SPDX-License-Identifier: MIT -->
# Pixel 7 (panther): marking slot B successful

Status (2026-12-29): plan only. Nothing here has run on a phone. Gate B0 is
in the package (omamobile-device-panther 0.1.24): `omamobile-bootctl` is
staged for its read-only `dump` and its dry run, and nothing calls it. The
script and the unit that would write `devinfo` are not in the package.

## Why

The bootloader gives slot B a few tries and takes one at every boot until
the slot is marked successful. The Pixel 7 package has never marked it, so a
Pixel 7 goes back to slot A after those boots unless someone runs
`fastboot --set-active=b` again ([NOTES](NOTES.md), 2026-10-27: 3, 2, 1, 0,
then current slot A). The Pixel 7 Pro and the Pixel 7a mark the slot with
`omamobile-bootctl`, one byte in `devinfo`, from `omamobile-boot-success`.

## What is known

- **Layout.** `devinfo` 0x30-0x33 is slot A and 0x34-0x37 is slot B: a retry
  count, then flags (bit 0 unbootable, bit 1 successful, bit 2 active, bit 3
  fastboot_ok). Read on both Pixel 7 units, and each reading agreed with
  `fastboot getvar` ([NOTES](NOTES.md), 2026-10-27 and 2026-11-03).
- **Versions.** The first unit's `devinfo` is 3.19, the second's 3.15.
  `omamobile-bootctl` writes only 3.15. Its `OMAMOBILE_DEVINFO_EXTRA_MINOR`
  build option adds one more minor.
- **3.19 elsewhere.** On a Pixel 7 Pro with a 3.19 bootloader, a build with
  that option marked slot B, and only bytes 0x30-0x37 changed
  ([#804](https://github.com/omamobile/omamobile/issues/804)). On a Pixel 7a
  with stock CP4A.261205.008.B2, a dry run on a copy planned `0x35: 04 -> 06`
  and nothing was written (the same issue, 2026-12-16).
  [#1011](https://github.com/omamobile/omamobile/pull/1011) (open) is the
  Pixel 7 Pro's change for it.
- **Missing for the Pixel 7** ([NOTES](NOTES.md), 2026-10-27): a `getvar` and
  a byte read of the same state with no boot in between, on a 3.19 unit.

## Gates

Each gate: commands, Expect, Stop, Rollback, risk. The owner of the phone
runs or approves each step. One change per boot.

### B0: the tool, with no caller (done in 0.1.24, not run on a phone)

`omamobile-bootctl` is the Pixel 7 Pro's source, byte for byte. `test/all`
checks that the shipped build reads a 3.19 `devinfo`, refuses to write it
with and without `--i-understand`, and that nothing staged calls the tool.

Side effect: with a bootctl source in the package, `bin/omamobile initramfs`
takes the Android clang path for panther, as it does for cheetah, and needs
`CLANG_DIR`. Not run for panther yet.

### B1: read `devinfo` next to fastboot (read-only)

1. From Linux on slot B, find the partition by `PARTNAME=devinfo` in
   `/sys/class/block/*/uevent`, check `ro` is 1, then
   `omamobile-bootctl dump <device>`.
2. `systemctl stop omamobile-modem` if it runs, then `reboot-to bootloader`
   (the owner's yes), and read `fastboot getvar current-slot`,
   `slot-successful:a`, `slot-successful:b`, `slot-retry-count:a`,
   `slot-retry-count:b`, `slot-unbootable:a`, `slot-unbootable:b`.

Expect: the dump and fastboot agree on every field; this is the reading
[NOTES](NOTES.md) lists as missing.
Stop: any field disagrees. Then the layout is not the one the tool writes,
and no later gate runs.
Rollback: none needed. Risk: none (reads; one reboot to fastboot).

### B2: a dry run on a copy (read-only)

1. Take a `tools/nv-backup` copy of `devinfo` (already in `NV_BACKUP_EXTRA`).
2. On the laptop, build the tool with `-DOMAMOBILE_DEVINFO_EXTRA_MINOR=<minor>`
   for a unit that is not 3.15, and run `mark-successful <copy> b` with no
   `--i-understand`.

Expect: one planned byte, `0x35`, with only bit 1 added; the copy unchanged
(`cmp`).
Stop: more than one byte, or any other offset.
Rollback: none needed. Risk: none (a file on the laptop).

### B3: mark slot B by hand, once (a write to `devinfo`)

Needs the maintainer's approval in the device issue, B1 and B2 passed on
this unit, and a fresh, checked `tools/nv-backup`.

1. On the phone, as the cheetah script does: `blockdev --setrw` on the
   `devinfo` disk and partition, `omamobile-bootctl mark-successful <device>
   b --i-understand`, then `blockdev --setro` on both, in a shell `trap`.
2. `omamobile-bootctl dump <device>`, then B1's step 2.

Expect: slot B successful in the dump and in fastboot; the tool's own
whole-partition check passes; against the backup only `0x35` differs.
Stop: the tool refuses or its check fails. Do not retry: post the output.
Rollback: `fastboot --set-active=a` (stock on slot A). `devinfo` is not
restored from a backup by us.
Risk: medium. `devinfo` holds the bootloader's own state, and a wrong write
is not recoverable by this project's tools.

### B4: the script and the unit, at boot

After B3 on both layouts in use, and the maintainer's decision on which
minors the shipped build accepts: add `omamobile-boot-success` and its unit
as on the Pixel 7 Pro, with a vendor wants link, and move the row in
[DEVICES](../../docs/DEVICES.md).

## Results

None yet.
