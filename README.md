# slimctl

A collection of ADB-based debloat scripts for Android devices — no root required.

Each script targets a specific device (or family of devices) and uninstalls a curated list of OEM/carrier/Google bloatware for the current user using `pm uninstall --user 0`. This disables the package for your user profile without touching the system partition, and without requiring root.

## Available scripts

| Script | Device |
|---|---|
| `debloat_s22.sh` | Samsung Galaxy S22 |

More devices will be added over time. Contributions for other devices are welcome — see [Contributing](#contributing).

## Requirements

- [ADB](https://developer.android.com/tools/adb) installed on your computer
- USB debugging enabled on the device (Settings → Developer Options → USB debugging)
- Device connected via USB or over Wi-Fi (`adb connect`)

## Installation

```bash
git clone https://github.com/yourname/slimctl.git
cd slimctl
chmod +x debloat_s22.sh
```

## Usage

Connect your device and confirm ADB sees it:

```bash
adb devices
```

Run the script matching your device:

```bash
./debloat_s22.sh
```

Each script loops through its package list, attempts `adb shell pm uninstall --user 0 <package>`, and prints ✓ or ✗ per package. Failures are expected — not every package exists on every build, and that's fine.

Reboot your phone once it finishes.

## Restoring a package

If removing something breaks a feature you wanted, reinstall it for your user with:

```bash
adb shell cmd package install-existing --user 0 <package.name>
```

A full factory reset will also restore everything.

## Safety Notes

- Every script only disables packages **for the current user** (`--user 0`). No script here touches the system partition or requires root.
- Package lists are device-specific — don't run a script meant for one device on a different one; package names and what's safe to remove vary by OEM and Android version.
- Some listed packages are tied to features you may actually want (hotword detection, ad personalization controls, etc.) — read a script's package list before running it, don't just execute blindly.
- Removing the wrong system package can break functionality. If unsure what something does, look it up first, or comment it out of the script's `PACKAGES` array.

## Contributing

Have a debloat list for another device? Open a PR:

1. Add a new `debloat_<device>.sh` following the same structure as the existing scripts (hardcoded `PACKAGES` array, loop over `pm uninstall --user 0`)
2. Group packages by category with comments (analytics, bloat, carrier, etc.) like the existing scripts do
3. Add a row to the [Available scripts](#available-scripts) table above

## Disclaimer

Provided as-is with no warranty. You're responsible for reviewing what gets removed from your own device. Not responsible for broken functionality, bootloops, or voided warranties.

## License

MIT
