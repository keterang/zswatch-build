# Firmware

I have not documented flashing my board yet. This page collects the upstream steps for when I do. All of it is **Source**, from [zswatch.dev](https://zswatch.dev/docs/development/compiling).

> [!IMPORTANT]
> Identify the board revision first. Upstream has separate targets, and my board shows no revision number.

| Hardware | Board target |
|---|---|
| Current ZSWatch | `zswatch@1/nrf5340/cpuapp` |
| WatchDK development kit | `watchdk@1/nrf5340/cpuapp` |
| Legacy v5 | `zswatch_legacy@5/nrf5340/cpuapp` |
| Legacy v4 | `zswatch_legacy@4/nrf5340/cpuapp` |
| Simulator | `native_sim/native/64` |

## Toolchain

1. Install nRF Util, nRF Command Line Tools and SEGGER J-Link.
2. In VS Code, install the nRF Connect extension pack and toolchain v3.3.0 (match the `sdk-nrf` revision in `app/west.yml`).
3. Clone with submodules:

```text
git clone https://github.com/ZSWatch/ZSWatch.git --recursive
```

4. In an nRF Connect terminal, from inside the clone:

```text
west init -l app
west update
pip install -r zephyr/scripts/requirements.txt
pip install --no-build-isolation -r app/scripts/requirements.txt
```

`--no-build-isolation` is the Windows form of the last command.

## Build

Upstream's example for current hardware, debug build with UART logging:

```text
west build --build-dir app/build_dbg_zswatch app --board zswatch@1/nrf5340/cpuapp -- -DEXTRA_CONF_FILE="boards/debug.conf;boards/log_on_uart.conf" -DEXTRA_DTC_OVERLAY_FILE="boards/log_on_uart.overlay"
```

Change `--board` to the target that matches. Other options differ between targets, so check the upstream page.

## Flash

With a debugger on the dock row (SWDIO, SWDCLK, GND, Reset):

```text
west flash --build-dir app/build_dbg_zswatch
```

## Companion apps

- **iOS:** ZSWatch Companion App on the App Store.
- **Android:** the companion app is experimental and invite-only; upstream suggests GadgetBridge.
