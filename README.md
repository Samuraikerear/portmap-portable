# taskbar-meter-mini

Tray readout for the three numbers that matter when a machine starts to crawl.

## What it does

- Shows CPU %, RAM used/total and busiest disk queue in a 24×10 px tray glyph plus tooltip.
- Samples every 2 s through `GetSystemTimes` and `GlobalMemoryStatusEx` — no WMI, no service.
- Warning colours configurable in `%APPDATA%\taskbar-meter\config.ini`.
- `--log csv` appends samples to a file for later charting.

## Usage

1. Run `taskbar-meter.exe`, the glyph appears next to the clock.
2. Hover for the full numbers, click for a 60-sample sparkline window.
3. Set thresholds in the ini; defaults are 70 % / 80 % / queue 2.

## Notes

- 640 KB, .NET 8 self-contained, x64.
- Reads counters only, never touches page file or drives directly.
- Tested on Windows 10 21H2 and 11 23H2.

## License

MIT
