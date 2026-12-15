# About this fork

Fork of [Samsung-Loki/Thor](https://github.com/Samsung-Loki/Thor) (TheAirBlow's Thor flash
utility), whose last upstream commit is from 2025-06-07 (the repository has since been archived and its issues are locked). This fork carries fixes found while
flashing a full Android 17 firmware onto a Galaxy S23 Ultra (SM-S918B) from Linux. It is
maintained on a best-effort basis.

## Fixes

1. `flashTar` matches `*.img.lz4` tar entries to the PIT's `*.img` file names. Before, nothing
   matched and the selection prompt was empty (upstream issue #27).
2. `flashTar` announces the **decompressed** size in `SetTotalBytes` (read from the LZ4 frame
   header). Before, it announced the compressed `.lz4` sizes but sent the decompressed bytes.
3. The sent-bytes counter in `FlashPartition` is 64-bit; the `int` wrapped past 2 GiB on `super.img`.
4. Flash sequences are 5 MiB instead of 30 MiB; 30 MiB hit `Cannot allocate memory (12)` on Linux.

## The 1% finding

`SetTotalBytes` (Odin 0x64/0x02) announces the session total. The SM-S918B bootloader resets its
USB link once it has received about 1% more than announced (host: `Failed to bulk read: Protocol
error (71)`; kernel: USB disconnect, then `device descriptor read/64, error -71`).

| Flasher | Announced | Link cut |
|---|---|---|
| Thor (unfixed) | 11.01 GB | +107..113 MB, while sending SUPER |
| Thor (unfixed) | 55.9 MB | sequence 11 of 47, vm-bootsys |
| odin4 (same defect) | 19.10 GB | +161..192 MB |

With fixes 1-4, all 45 partitions flashed with zero errors.

## Reproduce / verify

- Dump the PIT with `dumpPit`.
- For each `*.img.lz4` in the tar, read the LZ4 frame header (magic `04 22 4D 18`, flag byte with
  the content-size bit 0x08, 8-byte content size at offset 6) and sum compressed (tar entry
  length) versus decompressed (content size). The two sums differ; only the second is what is sent.
- Simulate by announcing the compressed sum and sending the decompressed bytes: the link drops at
  about announced + 1%.

## Build

```
dotnet publish TheAirBlow.Thor.Shell/TheAirBlow.Thor.Shell.csproj -c Release -r linux-x64 --self-contained true -p:PublishAot=false -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o out
```

## Linux usage notes

- Unload `cdc_acm` and stop ModemManager before connecting.
- Raise `/sys/module/usbcore/parameters/usbfs_memory_mb` for large flashes.
- Run under `systemd-run --user --scope -p MemoryHigh=2G` and drop caches before big flashes.
- Every failed Odin session must be restarted from Download mode.

## Tested

Galaxy S23 Ultra (SM-S918B), Android 17 firmware, Linux x64. Other devices are untested.

## License and credit

MPL-2.0, unchanged. All credit for Thor goes to TheAirBlow and Samsung-Loki; this fork only adds
the fixes above.
