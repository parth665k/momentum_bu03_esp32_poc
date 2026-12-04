# Interrupt-driven BU03 ranging

The ranging task now waits for the BU03/DW3000 IRQ instead of repeatedly polling
`SYS_STATUS_LO` with `vTaskDelay(1)`.

## Signal path

1. BU03 pin 22 (`GPIO8/IRQ`) is selected as the DW3000 IRQ output.
2. The firmware routes TX frame sent, RX frame good, RX timeout, and RX error
   status events to that output.
3. The ESP32 GPIO ISR posts a binary semaphore. It does not access SPI or run
   ranging logic inside the ISR.
4. The ranging task wakes, reads `SYS_STATUS_LO` over SPI, handles the event,
   and clears the relevant write-one-to-clear status bits.

## Current pin assumption

`UWB_POC_PIN_IRQ` is GPIO34 in `uwb_poc_config.h`. Confirm that the physical
wire from BU03 pin 22 reaches ESP32 GPIO34 on both boards. GPIO34 is input-only
and has no internal pull-up/down, so the firmware leaves both internal pulls
disabled. The BU03 specification recommends an external 100 kOhm pull-down if
its IRQ line must be held defined while the module is in SLEEP/DEEPSLEEP.

## First test after flashing both boards

- Confirm startup prints `IRQ interrupt initialized GPIO=34 edge=positive`.
- Run one board as TAG and the other as ANCHOR, using the same PHY settings.
- Observe whether TX/RX counters advance and whether `range_ok` becomes nonzero.
- If the task repeatedly reaches its 50 ms wait guard, inspect the IRQ wire and
  GPIO34 edge with a logic analyser/oscilloscope. The 50 ms guard is only a
  safety timeout; normal packet events should wake the task from the IRQ.

The ISR is intentionally minimal: all DW3000 register reads and status clearing
remain in task context over SPI.
