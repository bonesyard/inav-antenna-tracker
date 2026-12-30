# INAV On-board Antenna Tracker

A small directional antenna **on the aircraft** that keeps pointing at the pilot by itself.
Two servos (PAN + TILT) are driven directly by the flight controller running a modified INAV.
Nothing on the ground: no tracker station, no telemetry link, no extra GPS, no extra board.

▶️ **Video:** https://youtu.be/iQBtBDhjlOk

> ⚠️ **Unofficial and experimental.** This is a modified INAV 9.1.0, not an official INAV release.
> It has only been tested on the hardware listed below. Use it at your own risk.

---

## How it works

- At the **first arm** with a valid GPS position, the flight controller stores that point as *home* (where you are). Arm where you will be standing.
- Home is kept until the next power cycle (an accidental disarm/re-arm in flight does not move it).
- The controller computes the direction from the aircraft to home and turns it into PAN and TILT angles, **compensating roll, pitch and yaw**, so the antenna keeps pointing at you however the aircraft is oriented.
- Close to home (less than `antenna_tracker_min_distance`, 1.5 m by default) the servos stay centred to avoid jitter.
- If the position estimate is lost, the servos go back to centre.
- PAN covers a full 360° turn and does **not** rotate endlessly: when it crosses its seam it comes back the other way, so cables never wind up. Use `antenna_tracker_pan_offset` to put that seam in a direction you rarely need (for example straight ahead).

Designed for long-range cruising, not for freestyle.

## Requirements

- **INAV 9.1.0** built from this branch (see *Firmware* below).
- A flight controller with **GPS**. A compass is not required on my build (see *Notes*).
- **Two free outputs usable as servos**, in a different timer group than the motors (check the Outputs tab).
- A **separate BEC or enough current margin** for the servos. A brown-out in flight resets the FC.
- **PAN mechanism:** the full servo travel must equal **one full antenna turn (360°)**. On my build a standard servo drives the antenna through a 2:1 gear.
- **TILT mechanism:** the full servo travel is mapped between `antenna_tracker_tilt_min` and `antenna_tracker_tilt_max`.

## Firmware

| | |
|---|---|
| Source code | [`bonesyard/inav`, branch `antenna-tracker-9.1.0`](https://github.com/bonesyard/inav/tree/antenna-tracker-9.1.0) |
| Ready-made hex | [Releases](https://github.com/bonesyard/inav-antenna-tracker/releases) — currently **MATEKH743** only |
| Base | Official INAV 9.1.0 (tag `9.1.0`) |
| License | GPL-3.0, same as INAV |

The tracker code is not tied to any board. For another flight controller, build it yourself:

```bash
git clone --branch antenna-tracker-9.1.0 https://github.com/bonesyard/inav.git
cd inav
mkdir build && cd build
cmake ..
make YOUR_TARGET          # e.g. make SPEEDYBEEF405V4
# the hex is written to build/inav_9.1.0_YOUR_TARGET.hex
```

Your INAV 9.0.x / 9.1.x `diff all` can be pasted after flashing.

## Setup

1. **Back up** your configuration (`diff all` in the CLI) and flash the hex.
2. **Servo mixer** (CLI). Input `61` = PAN, input `62` = TILT. Example with servos 0 and 1:
   ```
   smix 0 0 61 100 0 -1
   smix 1 1 62 100 0 -1
   ```
3. **Servo travel:** set min/max/centre for each servo (Outputs tab, or the `servo` command) so the mechanism uses its full range without hitting the end stops.
4. **Bench test** without propellers:
   ```
   set antenna_tracker_test_mode = ON
   save
   ```
   The antenna now points at a virtual home on the horizon, in the direction the aircraft takes as North (roughly straight ahead at power-up if you have no compass). Tilt and rotate the aircraft by hand and check that the antenna holds its direction. Fix the direction with `pan_reverse` / `tilt_reverse` and the alignment with `pan_offset` / `tilt_offset`.
5. **Turn test mode off before flying:**
   ```
   set antenna_tracker_test_mode = OFF
   save
   ```

## CLI settings

| Setting | Default | Range | What it does |
|---|---|---|---|
| `antenna_tracker_enabled` | ON | ON/OFF | Master switch. OFF keeps both servos centred. |
| `antenna_tracker_pan_offset` | 0 | -360…360 ° | PAN alignment and position of the 360° seam. |
| `antenna_tracker_tilt_offset` | 0 | -180…180 ° | TILT alignment. |
| `antenna_tracker_pan_reverse` | OFF | ON/OFF | Reverse PAN direction. |
| `antenna_tracker_tilt_reverse` | OFF | ON/OFF | Reverse TILT direction. |
| `antenna_tracker_min_distance` | 150 | 0…10000 cm | Below this distance to home the servos stay centred. |
| `antenna_tracker_tilt_min` | -10 | -90…90 ° | Lower TILT limit (mapped to one end of the servo). |
| `antenna_tracker_tilt_max` | 90 | -90…180 ° | Upper TILT limit (mapped to the other end). |
| `antenna_tracker_test_mode` | OFF | ON/OFF | Bench test: ignores GPS and arming. **Never fly with it ON.** |
| `antenna_tracker_servos_osd` | ON | ON/OFF | Show the PAN and TILT angles on the OSD (top left). |

## OSD

Two OSD elements, **ANT PAN** and **ANT TILT**, show the angles sent to the servos. They are on by default in the top-left corner and can be hidden with `set antenna_tracker_servos_osd = OFF`.

## Tested on

- iFlight Helion 10 O4 Pro (10" quad)
- Matek H743, INAV 9.1.0
- iFlight BLITZ M10 GPS, **no compass**
- TrueRC X-Air (RHCP) on DJI O4 Pro
- Servos: EMAX ES08MD II (PAN) and EMAX ES9251 II (TILT), powered at 6 V

Other flight controllers: the code compiles for all INAV 9.1.0 targets, but only the Matek H743 has been flown.

## 3D-printed parts

`stl/` contains the parts I use on the Helion 10, ready to print. `step/` contains the same parts as STEP files, if you want to modify them. Treat them as an example and adapt them to your frame.

| File | Part |
|---|---|
| `servo-holder` | Servo mount |
| `44teeth` | 44-tooth gear |
| `22teeth` | 22-tooth gear (2:1 PAN reduction with the 44-tooth gear) |
| `holder` | TILT holder |
| `backantenna` | Antenna back mount |

- STL/STEP license: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (free to use and modify with credit, no commercial use). The firmware stays GPL-3.0.

## Notes

- **Compass:** my build flies without one. Without a compass, INAV estimates heading from the GPS while moving, so pointing is most accurate once the aircraft is flying.
- **Polarisation:** the X-Air is RHCP, so the goggle antennas must be RHCP too.
- **Ground + air:** a directional antenna on the aircraft can be combined with one on the ground.

## Legal and safety

A directional antenna increases the radiated power (EIRP) in its main direction. In many countries, including the EU, the 5.8 GHz limits are low and a directional antenna can take you over them. Flying beyond visual line of sight also has its own rules. **Check the regulations where you fly. You are responsible for your aircraft and your transmissions.**

This software is provided without any warranty (see GPL-3.0).

## Credits

- The [INAV](https://github.com/iNavFlight/inav) project and its developers. This is only a small addition on top of their work.
- [TrueRC](https://truerc.ca) for the X-Air antenna and its published gain data.

Not affiliated with INAV or TrueRC.
