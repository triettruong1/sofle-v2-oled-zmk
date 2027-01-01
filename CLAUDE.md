# sofle-v2-oled-zmk

ZMK user config for a Sofle v2 (split, two nice!nano v2 controllers, 128x32 SSD1306
OLED per half, EC11 encoders).

## ZMK is pinned to v0.3.0 — the pin and the board name are coupled

`config/west.yml` pins `revision: v0.3.0` and `.github/workflows/build.yml` pins the
reusable workflow to `@v0.3.0`. Both must move together, and **the board name in
`build.yaml` depends on which ZMK you are on**:

| ZMK          | `build.yaml` board | Why |
|--------------|--------------------|-----|
| `v0.3.0`     | `nice_nano_v2`     | Pre-Zephyr-4.1 board naming |
| `main`       | `nice_nano//zmk`   | Zephyr 4.1 merged the board and added a `zmk` variant |

On `main`, Zephyr 4.1 replaced the separate `nice_nano` / `nice_nano_v2` boards with one
revisioned `nice_nano` that ZMK extends with a `zmk` variant (`app/boards/nicekeyboards/
nice_nano/board.yml`). `nice_nano//zmk` is shorthand for `nice_nano@2.0.0//zmk`; plain
`nice_nano` builds the bare Zephyr board, which drops the shield's
`nice_nano_nrf52840_zmk.overlay` and fails with `"A zmk,underglow chosen node must be
declared"`. See https://zmk.dev/blog/2025/12/09/zephyr-4-1#zmk-board-variant

Pinning ZMK without also pinning the workflow fails: the `@main` workflow's compat check
runs `west boards --format "{qualifiers}"`, which v0.3.0-era west does not support and
dies with `KeyError: 'qualifiers'`. The firmware itself compiles fine — only that step
breaks.

## Debugging notes

**USB logging** is a snippet, not a bare Kconfig. `CONFIG_ZMK_USB_LOGGING=y` alone aborts
the build (y-selects `UART_CONSOLE` / `UART_INTERRUPT_DRIVEN` with unmet deps). Use
`snippet: zmk-usb-logging` on the relevant `build.yaml` entries instead — it supplies the
CDC-ACM UART node and wires `zephyr,console`. Caveat: CDC attaches only after USB
enumeration, so **boot-time driver logs are already lost** by the time a console can
connect. It cannot capture display init.

**Settings survive reflashing.** Ext-power state persists to NVS
(`ext_power_generic.c`, `settings_save_one("ext_power/state/EXT_POWER", ...)`), in a
partition the UF2 never touches — the app image spans `0x26000`–`0x81B00`, the storage
partition sits near the top of flash. Only the `settings_reset` firmware
(`CONFIG_ZMK_SETTINGS_RESET_ON_START=y`) clears it, and doing so also wipes BLE pairings.

**`&ext_power EP_TOG`** sits at `config/sofle.keymap:146`, on the adjust layer (hold
LOWER + RAISE), mapped to the left half's second-row leftmost key. It gates the 3.3V rail
feeding the OLED and underglow, so a stray press blanks the displays until pressed again.

## Known issue: OLEDs dark on both halves (unresolved as of 2027-01-01)

Keyboard types and pairs normally; neither display lights. Ruled out with evidence:

- Build config — board, revision, devicetree (`ssd1306@3c` on `pro_micro_i2c`,
  `zephyr,display = &oled`), driver and Kconfig verified on both `main` and `v0.3.0`
- Persisted ext-power state — cleared via `settings_reset`
- ZMK `main` regression — `v0.3.0` predates it, behaves identically
- Theme/panel inversion mismatch (`CONFIG_ZMK_DISPLAY_INVERT`) — no change
- Firmware health — boot log shows USB HID configured, BLE ready, no panic
- Module pinout/orientation — continuity confirms module `SDA`→`P0.17`, `SCK`→`P0.20`,
  matching the DT psels; `CS` correctly left empty
- Power delivery — 3.3V measured at the module's VCC/GND pads
- Traces and shorts — continuity clean in both directions

Remaining candidates: the panels themselves failed (both are same-batch modules that went
through a white-blocks phase before going dark, then sat unused ~11 months), or an I2C
address mismatch if a module was ever swapped for a `0x3D` variant — the back of the
module marks this as `0x78` (= `0x3C`, correct) or `0x7A` (= `0x3D`). Cheapest decisive
test is dropping a known-good 128x32 SSD1306 into a socket.
