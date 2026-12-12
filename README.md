# Bosch Serie 4 dryer on ESPHome (D-Bus)

🇮🇹 [Versione italiana](README.it.md)

How to read the status of a **Bosch Serie 4 WTW85478II/11** heat-pump dryer (type WDT67, 7 kg) straight from its internal bus (**D-Bus**), with no cloud and no Home Connect, using an ESP32 board and **ESPHome**. The data is then used by a Raspberry Pi that manages the energy use of my home.

This repository collects what I learned: the ESPHome configuration and the **table of D-Bus messages** decoded on this model. I hope it helps anyone who wants to do something similar.

## Thanks

This work exists only thanks to two projects:

- **[Bouni](https://github.com/Bouni)** and his **[BSH-Board](https://github.com/Bouni/BSH-Board)**: a ready-made ESP32-C6 board with a RAST connector that plugs into the D-Bus with no soldering. Thank you, Bouni!
- **[hn/bsh-home-appliances](https://github.com/hn/bsh-home-appliances)**: the reverse engineering of the B/S/H D-Bus protocol and the `bshdbus` ESPHome component used here.

## Hardware

| Part | Detail |
| --- | --- |
| Dryer | Bosch Serie 4 WTW85478II/11, type WDT67, 7 kg |
| Board | Bouni's BSH-Board (ESP32-C6), on the D-Bus connector of the control board |
| Power | from the D-Bus: with the program knob on **Off**, the ESP is off too |
| Socket | a Shelly to measure watts and cut power after the cycle |

⚠️ You are working inside a 230 V mains appliance: always unplug it before opening. Do it at your own risk.

## Software

- `esphome/asciugatrice.yaml`: the full configuration. Passwords and keys live in `secrets.yaml`, which is not published; see `esphome/secrets.example.yaml`.
- D-Bus at **9600 baud**: RX on GPIO4, TX on GPIO5, activity LED on GPIO7.
- For every message received, the ESPHome log prints `dest`, `cmd` and the bytes: the easiest way to discover new codes.
- Entity names and values are in Italian; the tables below give the English meaning.

## Decoded D-Bus messages

Found by comparing the ESPHome log with what the dryer was doing (programs, door, pauses, delayed start, faults triggered on purpose). The values are those observed on **this model**: other models may differ.

### `dest 0x21`, `cmd 0x1000`: state (byte 0) and door (byte 1)

| Byte 0 | State |
| --- | --- |
| 2 | After end of cycle |
| 20 | Off |
| 22 | Running |
| 23 | End of cycle |
| 46 | Start accepted |

Byte 1: **3** = door open, **6** = door closed.

Two values are **not real states** and are ignored by the configuration (verified in the logs on 11/12/2026):

- **12**: sent about 30 seconds after any other value, in every state, even while the dryer is running;
- **41**: sent only when the door is opened or closed, together with the door byte.

- **48**: sent after a **power cut** (also a very short one) and at power-on: the program is lost and restarts from the beginning (verified on 12/12/2026 by unplugging the dryer during a cycle).

Other values seen but not yet understood: 15 and 32.

### `dest 0x11`, `cmd 0x1001`: start/run (byte 0)

| Value | Meaning |
| --- | --- |
| 1 | Running |
| 3 | Ready to start |
| 4 | Panel standby: sent 5 minutes after the last activity, **even with no cycle**. It is not the end of the cycle. |
| 35 | Started |
| 36 | Start accepted (also during delayed start) |
| 37 | Off |
| 46 | Sent one second before 4 (meaning to be confirmed) |

### `dest 0x21`, `cmd 0x1002`: remaining time

Bytes 0 and 1 = seconds (high, low). Divide by 60 for minutes. During delayed start it shows the **program duration**, not the end time. Before the "cupboard dry reached" phase it is only an estimate.

### `dest 0x21`, `cmd 0x1003`: phase (byte 0)

| Value | Phase |
| --- | --- |
| 5 | Finished |
| 7 | End of anti-crease |
| 9 | Heat exchanger rinsed |
| 10 | Start |
| 11 | Drying |
| 12 | Iron dry reached |
| 13 | Cupboard dry reached |
| 14 | Sent in the same second as "Finished" (meaning to be confirmed) |

### `dest 0x21`, `cmd 0x1007`: fault (byte 1)

| Value | Fault |
| --- | --- |
| 0 | None |
| 1 | Fluff filter / heat exchanger to clean |
| 3 | Water container full |

The fault arrives **a few seconds after** the "Finished" phase: wait about ten seconds before deciding whether the cycle ended well.

### `dest 0x11`, `cmd 0x1006`: program (byte 0) and options

| Value | Program |
| --- | --- |
| 1 | Cottons extra dry |
| 2 | Cottons cupboard dry |
| 3 | Cottons iron dry |
| 4 | Sport/Fitness |
| 5 | Towels |
| 6 | Mix |
| 10 | Wool finish |
| 11 | Quick 40 min |
| 12 | Shirts |
| 13 | Synthetics iron dry |
| 14 | Synthetics cupboard dry |
| 15 | Synthetics extra dry |
| 17 | Down/duvets |
| 18 | Timed warm |
| 19 | Timed cold |

Options in the same message: **byte 1** = anti-crease duration in minutes; **byte 3** × 100 = spin speed set; **(byte 4 − 6) / 2** = drying level.

These results match those found by another user on a similar Constructa dryer (EPT58131 board): [hn/bsh-home-appliances discussion #148](https://github.com/hn/bsh-home-appliances/discussions/148).

## Lessons learned (useful for automation)

- **Delayed start**: the dryer stays in "Start accepted" even for hours. If an automation cuts the power then, the program stops: read the state from the ESP before switching off.
- **End of cycle**: read it from the Phase (5 or 7), not from start/run value 4, which is only the panel going to standby.
- **Anti-crease** ("Less ironing"): after "Finished" the drum keeps turning at intervals, with start/run still "Running", for up to 150 minutes. The bus does not report it directly.
- **Pause vs power cut**: opening the door during a cycle and a short power cut both bring start/run back to 3 "Ready to start". After a power cut the status also sends **48** and the remaining time goes back to the full program: the cycle starts again from scratch. With the door the program is kept.
- **Start and resume** send the same sequence on `0x11/0x1001`: 35 (`23 00`) → 36 (`24 00`) → 1 (`01 00`) "Running". Sending a start command from the ESP has not been tested yet.
- **Re-drying**: sometimes after the anti-crease phase it goes back to "Drying" (laundry still damp). One cycle lasted 8 hours: the likely cause is a dirty heat-exchanger filter.
- **Door opened** during a cycle: the cycle must be restarted by hand.
- On reconnection the ESP sends all values at once: to tell what happened first you need a small time margin (2 seconds).

## How I use it

A Raspberry Pi 4 connects to the ESP through the native ESPHome API (Python library `aioesphomeapi`) and:

- never switches the dryer off during a delayed start or a pause;
- sends a Telegram message when the anti-crease phase starts and when the cycle ends, with duration, kWh and cost, or "finished with faults" and the action to take (clean the filter, empty the container);
- cuts the power through the Shelly 5 minutes after a fault-free end;
- with a fault it leaves the dryer on, so the display shows the alarm.

## License

[MIT](LICENSE) for the files in this repository. The ESPHome component and the board belong to their authors, under their own licenses.
