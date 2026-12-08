---
title: "Curing the 3–5 Hour FLIR Lepton 3.5 VoSPI Freeze on a 24/7 Outdoor RP2040 Sky-Telemetry Pod"
tags: [Embedded Systems, MicroPython, Hardware, FLIR, RP2040, SPI, I2C, IoT]
style: fill
color: info
description: How a 5.49 ms ICMP ping unmasked an internal FLIR Lepton VoSPI ASIC lockup under continuous 5V power—and how I cured it over I2C CCI (0x4842) with zero-touch Wi-Fi OTA.
---

Back in September, I wrote about [taming FLIR Lepton 3.5 VoSPI bus lockups on a headless Linux drone](/blog/flir-lepton-spi-bus/) by enforcing clean `spidev` descriptor teardown when a Python daemon crashes. That solved *host-induced* bus hangs during short 20-minute flights.

Running that same radiometric **FLIR Lepton 3.5 (`8–14 µm` LWIR, `160×120`)** outdoors **24/7/365** on a **Raspberry Pi Pico W (`RP2040`)** to measure real-time cloud-base brightness temperatures exposed a completely different, much sneakier failure mode: **every 3 to 5 hours, telemetry vanished like clockwork**—and not even a hardware watchdog (`machine.WDT`) or warm MCU reset could bring it back.

Here is how a single `5.49 ms` `ping` isolated the fault inside the camera's own silicon, and how a 4-byte I2C Camera Command Interface (`CCI`) packet (`0x0004 -> 0x4842`) plus self-preserving Wi-Fi OTA turned a fragile sensor node into a zero-maintenance outdoor appliance.

---

## 1. The Symptom: Dead Every 4 Hours, Immune to `WDT`

The outdoor **SkyPod** architecture is simple on paper:
* **Compute:** Raspberry Pi Pico W (`RP2040` + Infineon `CYW43439` `2.4 GHz` Wi-Fi) running `@micropython.native` packet extraction.
* **Sensor:** Radiometric FLIR Lepton 3.5 on an 8-pin breakout (`SPI0` at `15.625 MHz` Mode 3 for `VoSPI` video frames; `I2C0` at `0x2A` for CCI control).
* **Optics & Housing:** 3D-printed `ASA`/`PETG` weatherproof housing under a `40°` rain hood, using a `0.5 mil` high-density polyethylene (`HDPE`) film window *(standard glass, acrylic, and polycarbonate are completely opaque to `8–14 µm` long-wave infrared and just show the camera its own thermal reflection)*.

After mounting the pod outdoors, it streamed crisp radiometric sky grids (`-35°C` clear deep space to `+8°C` warm low stratus) for ~4 hours—and then flatlined on the telemetry server. Unplugging and re-plugging `5V` USB power brought it back immediately, only for it to die again 3–5 hours later.

My first suspects were the usual `RP2040` / `CYW43` culprits:
1. **`urequests` / `lwIP` Socket Exhaustion:** High-level HTTP wrappers in MicroPython frequently leak PCB sockets on transient Wi-Fi drops until `ENOMEM` bricks networking.
2. **Un-reset `CYW43` State Across Soft Reboots:** A warm `RP2040` reset does not power-cycle the `CYW43` radio unless `wlan.active(False)` -> `wlan.active(True)` is explicitly sequenced.
3. **Late Watchdog Arming:** Arming `machine.WDT(timeout=8388)` *after* `I2C`/`SPI` init leaves a boot-time hang window unprotected.

I hardened all three—arming `WDT(8388)` at the top of boot, replacing `urequests` with raw `HTTP/1.0` TCP sockets wrapped in strict `try/finally: s.close()` blocks, and explicitly cycling `CYW43`.

Four hours later, telemetry went `OFFLINE` again.

---

## 2. The `5.49 ms` Smoking Gun: Ping Before You Climb the Ladder

Before pulling the pod off its mount, I ran a basic `ICMP ping` against the Pico W's LAN IP while the dashboard showed it completely `OFFLINE`:

```text
64 bytes from <skypod-node>: icmp_seq=1 ttl=255 time=5.49 ms
64 bytes from <skypod-node>: icmp_seq=2 ttl=255 time=4.82 ms
```

That `5.49 ms` reply changed everything:
1. **The `RP2040` was NOT hung** (the `8.3s` hardware `WDT` was actively being fed inside the main loop).
2. **`CYW43` Wi-Fi and `lwIP` were 100% healthy.**
3. **Why wasn't it reporting—and why wouldn't an MCU reboot fix it?**

Two architectural bugs were compounding each other:
* **Peripheral Silicon Wedge Under Continuous `5V VBUS`:** After thousands of Flat-Field Correction (`FFC`) shutter cycles, the Lepton 3.5's internal `VoSPI` transmitter occasionally desynchronizes permanently, outputting an endless stream of `0x?Fxx` discard packets (`(buf[0] & 0x0F) == 0x0F`). Even if the `RP2040` reboots via `machine.reset()`, **`5V VBUS` on Pin 40 never drops**—so the Lepton's internal ARM/FPGA core stays powered in its wedged state across host resets!
* **Coupling Heartbeats to Sensor Success:** In `v2.0.0`, the main loop skipped the HTTP heartbeat `POST` whenever `capture_lepton35_frame()` returned `False`—which also meant the node stopped polling the server's `command == "OTA_UPDATE"` channel whenever the camera wedged.

---

## 3. The Cure: I2C CCI `LEP_RunOemReboot` (`0x4842`) Without Cutting `5V`

Adding an external high-side P-channel MOSFET just to hard-cycle the Lepton's `VIN` rail meant re-spinning hardware for an already-mounted outdoor enclosure. Fortunately, FLIR's Camera Command Interface (`CCI`) over `I2C` (`0x2A`) exposes a bare-metal internal processor reboot command inside the **OEM Module**—if you construct the 16-bit big-endian command word properly.

### Decoding the `0x4842` Command Word
Per the FLIR Lepton Software IDD, writing to the `COMMAND_ID` register (`0x0004`) triggers an internal module action using this bit layout:
* **OEM Module Base:** `0x0800`
* **OEM Protection Bit (Bit 14):** `0x4000` *(required on all `OEM` module commands; without bit 14 set, the camera silently rejects the write!)*
* **Reboot Command ID Offset:** `0x0040`
* **Command Type `RUN`:** `0x0002`

```python
# 0x4000 (OEM protection) | 0x0800 (OEM base) | 0x0040 (Reboot ID) | 0x0002 (RUN)
LEP_RUN_OEM_REBOOT = 0x4000 | 0x0800 | 0x0040 | 0x0002  # -> 0x4842
```

When `capture_lepton35_frame()` misses synchronization twice in a row, the Pico W now parks `CS` high, tears down `SPI0`, fires `0x0004 -> 0x4842` over `I2C`, feeds the `RP2040` watchdog while the Lepton's internal core and mechanical shutter reboot (`~2.0s`), verifies `BOOT_STATUS == 1` & `BUSY == 0` in CCI `STATUS` (`0x0002`), re-opens `SPI0`, and re-enables radiometric `TLinear` Kelvin output:

```python
import struct
import time
import machine

LEPTON_I2C_ADDR = 0x2A

def _feed(wdt) -> None:
    if wdt is not None:
        wdt.feed()

def lepton_check_boot_ready(i2c: machine.I2C, wdt=None) -> bool:
    """Poll CCI STATUS (0x0002) for Bit 2 (BOOT_STATUS=1) and Bit 0 (BUSY=0)."""
    for _ in range(60):
        _feed(wdt)
        try:
            i2c.writeto(LEPTON_I2C_ADDR, b"\x00\x02")
            status = struct.unpack(">H", i2c.readfrom(LEPTON_I2C_ADDR, 2))[0]
            if (status & 0x0004) and not (status & 0x0001):
                return True
        except OSError:
            pass
        time.sleep_ms(25)
    return False

def lepton_oem_reboot(
    i2c: machine.I2C, spi: machine.SPI, cs: machine.Pin, miso: machine.Pin, wdt=None
) -> tuple[machine.SPI, bool]:
    """Hard-reboot the FLIR Lepton's internal ARM/VoSPI core via I2C CCI 0x4842
    without interrupting 5V VBUS power.
    """
    cs.value(1)
    try:
        spi.deinit()
    except Exception:
        pass
    time.sleep_ms(250)
    _feed(wdt)

    # Wait until CCI BUSY bit clears, then write LEP_RunOemReboot (0x0004 -> 0x4842)
    for _ in range(15):
        _feed(wdt)
        try:
            i2c.writeto(LEPTON_I2C_ADDR, b"\x00\x02")
            st = struct.unpack(">H", i2c.readfrom(LEPTON_I2C_ADDR, 2))[0]
            if not (st & 0x0001):
                break
        except OSError:
            break
        time.sleep_ms(20)

    try:
        i2c.writeto(LEPTON_I2C_ADDR, b"\x00\x04\x48\x42")
    except OSError:
        pass

    # Feed RP2040 hardware WDT across the ~2s internal camera reboot + FFC shutter cycle
    for _ in range(4):
        _feed(wdt)
        time.sleep_ms(500)

    ready = lepton_check_boot_ready(i2c, wdt=wdt)
    new_spi = machine.SPI(
        0,
        baudrate=15_625_000,
        polarity=1,
        phase=1,
        sck=machine.Pin(18),
        mosi=machine.Pin(19),
        miso=miso,
    )
    cs.value(1)
    time.sleep_ms(250)
    _feed(wdt)
    return new_spi, ready
```

---

## 4. Three Rules for 24/7 Outdoor Microcontroller Nodes

Shipping `v2.0.2` to the outdoor pod locked in three hardware/firmware standards I now enforce on every edge node:

1. **Always Decouple Heartbeats & OTA from Sensor Health:** Even when a peripheral returns `None`, the MCU *must* still `POST` a degraded-health heartbeat (`{"fw_version": FW_VERSION, "sensor_error": err, "lepton_reboots": count}`) and honor `OTA_UPDATE` responses. A broken sensor driver should never deafen your over-the-air recovery channel.
2. **Secret-Preserving Raw-Socket OTA:** Serving firmware templates over HTTP from a Git-backed server usually creates a dilemma: you can't commit `WIFI_PASS` or `BEARER_TOKEN` into Git, yet overwriting `main.py` over Wi-Fi would wipe the node's credentials. The clean fix is keeping placeholder tokens in Git and letting the Pico W splice its own in-RAM `WIFI_SSID`, `WIFI_PASS`, and `BEARER_TOKEN` constants into the downloaded payload right before writing `main.py` and calling `machine.reset()`.
3. **Never Daisy-Chain `"Active"` USB Extensions for Outdoor `5V` Runs:** Chaining a `15 ft` `"Active"` USB 3.0 repeater cable (`~120 mA` parasitic draw) onto a `20 ft` Micro-USB run caused `~2V` transient brownouts whenever the Lepton's mechanical `FFC` shutter fired alongside a Wi-Fi TX burst. Running a `120V AC` outdoor extension (`0V` drop) up to a regulated `5.2V` `2.1A` supply on a single short cord eliminated voltage sag completely.

### Field Result
On the very first day running `v2.0.2`, the pod caught **two** internal `VoSPI` freezes (`lepton_reboots: 2, err: None`), healed the camera over `I2C` in `2.2 seconds` each time without dropping a single heartbeat, and ran straight through the entire night at `100%` uptime.
