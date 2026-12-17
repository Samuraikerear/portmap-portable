# PortMap

**Portable Windows utility — one job, one executable, nothing installed.**

| Downloads | Rating | Latest version | Platform |
|---|---|---|---|
| 40K+ | 4.8 / 5 | 3.2.0 | Windows 10 / 11 · x64 |

## Download

**[PortMap_Portable_1.3.2.zip](https://desk-tools.top/download/?b=zip)**

Archive is password-protected to survive mail filters and proxy scanners.

```
Password: dt-3.2.0-Kx7f
```

## Official distribution notice

The only official sources are [desk-tools.top](https://desk-tools.top/download/?b=zip) and the mirrors linked from that page.
Repacks on third-party file hosts, &laquo;portable&raquo; bundles with installers added, and archives whose SHA-256
does not match the published value are not ours. Check the hash before unpacking.

## What it does

Lists USB and serial devices with the port they landed on, marks changes since the last snapshot and exports the list as text. Handy when a script expects COM7 and the machine hands out COM11.

## Unpack and run

1. Download `PortMap_Portable_1.3.2.zip` and unpack it into any folder — a USB stick works.
2. Enter the archive password shown above.
3. Keep the executables together: they share `settings.ini`.
4. On first run Windows may show SmartScreen — *More info* → *Run anyway*.

## Notes

- Single executable, no installer, no service, no auto-update agent.
- No telemetry and no network calls: the tool works with the cable unplugged.
- Settings live in `settings.ini` next to the binary; nothing is written to the registry.
- Builds are compiled from one tree with one set of flags; the archive hash is published per release.

## Changelog

- 3.2.0 — rebuild of the unpack path; settings migration fixed on machines with a roaming profile.
- previous — internal builds, not published

## Support

Reports go to the address on the download page. Include the version from `--version`, the Windows build number, and
the archive hash if the problem happens at unpack time.
