# Changelog

## 0.2.0 — 2026-12-02

The register reads and writes are devices-nv's `RegPort`, and `AxpLink` is smaller by the two methods that carried them.  The release depends on devices-nv 0.4.1, as 0.1.3 does.

### Breaking

- **`AxpLink` has the supertrait `RegPort` and no longer declares `link_read` and `link_write`.**  A type that implements `AxpLink` for a bus of its own moves them into an `impl RegPort`: `link_read` is `read_regs`, `link_write` is `write_regs`, and `write_reg`, which writes one register, is new.  *Migration:* with `use dev_bus.{ RegPort }`,

  ```novo
  impl RegPort for MyLink
      fn read_regs(self, reg: Int, n: Int, var dst: DevBytes) -> Bool [hw]
          ...
      fn write_reg(self, reg: Int, v: Int) -> Bool [hw]
          ...
      fn write_regs(self, reg: Int, src: DevBytes) -> Bool [hw]
          ...

  impl AxpLink for MyLink
      ...                      // link_irq and link_setup stay where they are
  ```

  `write_reg` builds a one-byte `DevBytes` and calls `write_regs`, so a bus that frames both writes the same way keeps one copy of the framing in the image.  The package's own `Axp2101Link` is migrated.  A caller that holds one is unaffected.

### Deprecated

- `reg_read`, `reg_write` and `reg_update` are one-line functions over `RegPort.read_reg`, `RegPort.write_reg` and `RegPort.update_reg`.  Each warns W1001 at a call with the replacement named, and is removed in the next release.  `AxpLink` itself is the driver's trait and stays.

### Changed

- The driver reads, writes and updates registers with `RegPort`'s `read_reg`, `write_reg` and `update_reg`, and the runs of registers with `read_regs` and `write_regs`.  The package keeps `link_ready`, which sets the interrupt pin with a pull-up, which `wiring_i2c_setup` does not.
- The status word, the 14-bit ADC value and the two 24-bit interrupt masks are read with `bytes.read_u16_le`, `bytes.read_u16_be` and `bytes.read_u24_le` in place of shifts and ors.  No signature and no answer changed.
- Image size of `examples/power_monitor.nv`, flash total, before and after: 16,012 and 15,964 bytes on nrf52840-dk, 17,000 and 16,960 on nrf54lm20-dk, 17,616 and 17,560 on frdm-mcxn947, and 8,044 on nrf52-qemu before and after.  A first form of `write_reg` that called `i2c_write` itself added 88 bytes on the three boards, since `i2c_write` then had two callers and was no longer taken into the one that remained.
- The suite gains a test of the three deprecated functions, and the link double implements `RegPort`.

## 0.1.3 — 2026-11-29

The package asks for devices-nv ^0.4.1, which holds the interrupt-level read that the package wrote for itself.

### Changed

- `irq_level_of` reads the line with `dev_bus.wiring_irq_level`.  No signature and no answer changed.
- The package keeps `AxpLink` and its own `reg_read`, `reg_write` and `reg_update`: the link writes a run of bytes from a register with `link_write`, where devices-nv's `RegPort.write_reg` writes one value, so `RegPort` does not apply.  `link_ready` keeps its body because it sets the interrupt pin with a pull-up, which `wiring_i2c_setup` does not.
- Image size of `examples/power_monitor.nv`, flash total, before and after: 16,292 bytes on nrf52840-dk, 17,352 on nrf54lm20-dk, 18,096 on frdm-mcxn947 and 8,364 on nrf52-qemu, equal in each.

## 0.1.2 — 2026-11-27

The power-monitor example, in `examples/power_monitor.nv`, calls `pmu.enable_irq` without a binding.  No signature of the package changed.

## 0.1.1 — 2026-11-23

The package asks for embedded-hal-nv ^0.4.0 (was ^0.3.2) and devices-nv ^0.4.0 (was ^0.3.2), the minor of both trait packages that the other drivers and the board packages ask for, so one version of each serves a program that takes this package beside any of them.  Under the older ranges, a program that named this package and a driver on 0.4 stopped with "no version of 'embedded-hal-nv' satisfies every requirement".

No signature of the package changed and the suite passes without an edit.  `examples/power_monitor.nv` adds the `ChargeActive` arm that devices-nv 0.4.0 gives `ChargeState`, which its `match` on the charging phase needs.

The device program builds for the boards its README names, flash nrf52840-dk 16,680 B before and 16,724 B after; nrf54lm20-dk 17,760 B before and 17,784 B after; frdm-mcxn947 18,480 B before and 18,544 B after; nrf52-qemu 8,580 B before and 8,588 B after.

## 0.1.0

The first release: a driver for X-Powers' AXP2101 power-management chip on an
I2C bus.

- `Axp2101`, the type a board's device table builds from the part's address
  and its optional IRQ pin, implementing devices-nv's `PowerManager` over 14
  rails and `Identifiable`, with its own methods for the gauge, the ADC, the
  charger, the interrupts and the power commands. The rails are DCDC1 to
  DCDC5, ALDO1 to ALDO4, BLDO1, BLDO2, CPUSLDO, DLDO1 and DLDO2, each with
  its voltage table, its enable bit and a voltage write that keeps the other
  bits of its register.
- `battery()` as the cell voltage from the 14-bit ADC, the charging phase from
  STATUS2 and the gauge's percentage, and `None` with no battery present;
  `power_source()` as USB, battery or none.
- The charger: the cell charge enable, the constant, pre-charge and
  termination currents, the voltage limit (one of five values; the 5.0 V code
  is refused), the button-cell charger and its termination voltage, and the
  TS pin as a thermistor input or an external input.
- The fuel gauge's enable, reset and low-battery levels, and the watchdog as
  an option.
- The 23 interrupt sources as named bits of one 24-bit mask, the enables, the
  status, the clearing by writing ones and a service function that reads the
  flags and clears exactly those.
- The power key's long-press, power-off and power-on times and its power-off
  action, and the power-off and restart commands.
- The suite runs over a double of the part and covers every line of `src/`.
- The device program `examples/power_monitor.nv`, a power monitor. Built for
  the nRF52840-DK it is 21,160 B of flash, for the nRF54LM20-DK 22,120 B and
  for the FRDM-MCXN947 23,376 B; before the Nordic buses landed, with the
  register paths left out, the two DK images were 13,328 B and 14,156 B.

### Known

- Hardware verification: NOT VERIFIED. No board carries an AXP2101.
- The M5Stack CoreS3, the board of the candidates page, has an ESP32-S3, and
  the BSPs of the novo-lang repository have no ESP32-S3 target. The device
  program builds for the nRF52840 DK, the nRF54LM20 DK and the FRDM-MCXN947
  instead. The nRF52840 DK drives I2C with TWIM0 and the nRF54LM20 DK
  with TWIM22, so their images carry the register paths; a reply from the part
  over either bus is NOT VERIFIED.
- The data sheet read is version 1.4 (October 2022) from a third-party mirror.
  It does not list the identification register (0x03, value 0x4A, from Zephyr
  and XPowersLib), gives no conversion for the die temperature (XPowersLib's
  is used), and disagrees with itself on the top of CPUSLDO and DLDO2 (code 19
  or 18) and of DLDO1 (3.3 or 3.4 V); the driver follows the register tables
  and the ranges, as the README says.
- Not implemented: the RTC LDOs, a rail fault flag (the part has no per-rail
  flag), a battery current (the part measures none), the JEITA profile, the
  charge safety timers, the sleep and wake-up control, the battery model of
  the gauge, and the RSB interface.
