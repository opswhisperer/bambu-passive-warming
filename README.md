<p align="center">
  <a href="https://cfxdesignlab.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cfx-logo-on-dark.svg"><img src="assets/cfx-logo-on-light.svg" alt="CFX Design Lab" width="120"></picture></a>
</p>

# Bambu Lab passive warming

<p align="center">
  A <a href="https://cfxdesignlab.com">CFX Design Lab</a> tool · more projects at <a href="https://clusterflux.io">clusterflux.io</a>
</p>

A Home Assistant blueprint that keeps a Bambu Lab printer's chamber warm and
steady **without the chamber heater**, built for printing in cold rooms. It keeps
in the heat the print bed already gives off by stepping the exhaust fan through a
few low speeds, so cold room air isn't constantly pulled through the chamber.

Set a target such as 32 °C from a dashboard slider. When the chamber is warmer
than the target the exhaust opens up a little; when it is cooler the exhaust
slows down and eventually stops, letting the bed warm the chamber. Set the slider
to 0 and the printer runs its fan exactly as it normally would.

## Why this exists

My printer, a Bambu Lab H2C, lives in a very cold room. Normally the print bed
warms the enclosed chamber a little, but in a cold room the ambient air wins,
especially on a cool-tack plate, where the bed runs at a low temperature and
gives off very little heat. On top of that, the printer's exhaust fan keeps
pulling warm air out and drawing cold room air in, so the chamber sits close to
room temperature for the whole print. That leads to warping, poor layer adhesion
and parts that pop off the plate.

The chamber heater doesn't help here. On the H2 series its lowest target is
40 °C, which is far too hot for PLA on a cool plate.

What does help is keeping the little heat the bed gives off inside the chamber.
The exhaust fan is the valve: slow it down or stop it and the chamber warms up;
speed it up and the heat leaves. Home Assistant already sees the chamber
temperature and, with Developer mode on, can set the fan speed. This blueprint
closes the loop, holding the chamber at a gentle target such as 30 °C with no
extra hardware.

## How it works

The blueprint runs whenever the chamber temperature changes, and also every
30 seconds as a backstop:

| Chamber temperature   | What it does                                        |
|-----------------------|-----------------------------------------------------|
| ≥ target + hysteresis | steps the fan **up** one speed: off → 10 → 20 → 30 % |
| ≤ target − hysteresis | steps the fan **down** one speed: 30 → 20 → 10 → off |
| in between            | holds                                               |

For example, with a 32 °C target and the default 1 °C hysteresis, the fan steps up at 33 °C or
above and down at 31 °C or below. It waits at least 60 seconds between changes,
so the chamber has time to respond and the fan doesn't flap.

It deliberately stays out of the way:

- **It only acts during a print.** Print status must be `running`, `prepare` or
  `pause` (configurable).
- **It never goes above your highest step (30 % by default).** If the chamber
  keeps climbing, the printer's built-in cooling takes over. Whenever the
  printer runs the fan faster than your highest step, the blueprint doesn't touch
  it, in either direction.
- **It never changes the air duct mode**, which can't be changed mid-print anyway.
- **At target 0 it does nothing at all.**
- If the temperature sensor or fan is unavailable, it does nothing.

## Requirements

- **Home Assistant** with the [ha-bambulab](https://github.com/greghesp/ha-bambulab)
  integration, or any integration that provides a chamber temperature sensor and a
  speed-controllable exhaust fan entity.
- **H2C owners: ha-bambulab 3.0.2 or later.** Older versions read some H2C fan
  speeds one step too high, so a fan set to 10 % shows as 20 %. The blueprint
  then keeps retrying 10 % and never turns the fan off
  ([#2544](https://github.com/greghesp/ha-bambulab/issues/2544), fixed in
  [#2555](https://github.com/greghesp/ha-bambulab/pull/2555)). After updating,
  restart Home Assistant so the new version loads.
- **A printer with a chamber temperature sensor.**
- **A controllable exhaust fan entity.** This is the part that catches people out.

### Developer mode

On current Bambu firmware the printer only accepts commands signed by Bambu's own
apps. Unless the printer accepts unsigned local commands, ha-bambulab only shows
a read-only "Chamber fan speed" sensor and **does not create the
`fan.*_chamber_fan` entity**. In that case the "MQTT encryption" diagnostic
sensor is on and "Developer LAN mode" is off.

To get the fan entity, enable **LAN-only mode** and then **Developer mode** in the
printer's network settings on its touchscreen, and reload the integration.
Developer mode turns off Bambu cloud features such as remote printing from Bambu
Handy. Decide whether that trade-off works for you.

### Model support

Passive warming only makes sense on an **enclosed** printer, and the blueprint
needs the printer to report a **chamber temperature**.

| Model | Enclosed | Chamber temperature in HA | Status |
|-------|----------|---------------------------|--------|
| H2C | yes | yes | **tested** |
| H2D, H2S | yes | yes | expected to work |
| X1, X1C, X1E | yes | yes | expected to work |
| P2S | yes | yes | expected to work |
| X2D, H3C, P3C | yes | yes | expected to work; pick the fan that vents the chamber to the outside |
| P1S | yes | no | not supported (no chamber sensor) |
| P1P | no (open frame) | no | not supported |
| A1, A1 mini | no (open frame) | no | not supported |

"Expected to work" is based on the entities ha-bambulab
[documents](https://docs.page/greghesp/ha-bambulab/entities) for each model.
Only the H2C has actually been tested.

If you run it on another model, please open an issue with what you found.

## Install

### 1. Import the blueprint

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fopswhisperer%2Fbambu-passive-warming%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fbambu_passive_warming.yaml)

Or go to **Settings → Automations & scenes → Blueprints → Import blueprint** and
paste:

```
https://github.com/opswhisperer/bambu-passive-warming/blob/main/blueprints/automation/bambu_passive_warming.yaml
```

### 2. Create the dashboard control (recommended)

Go to **Settings → Devices & services → Helpers → Create helper → Number**:

- Name: `Printer passive warming`
- Minimum `0`, maximum `40`, step `1`, display mode **slider**, unit `°C`

0 means off; anything else is the target. The YAML version is in
[`examples/helper.yaml`](examples/helper.yaml).

### 3. Create the automation

Go to **Settings → Automations & scenes → Create automation → Use blueprint →
Bambu Lab chamber passive warming** and pick:

| Input | ha-bambulab entity |
|-------|--------------------|
| Chamber temperature sensor | `sensor.<printer>_chamber_temperature` |
| Exhaust fan | `fan.<printer>_chamber_fan` |
| Print status sensor | `sensor.<printer>_print_status` |
| Target temperature helper | the Number helper from step 2 |

Entity IDs can carry an area prefix, such as `fan.workshop_h2d_<serial>_chamber_fan`.
Search for "chamber" in the pickers. See [`examples/automation.yaml`](examples/automation.yaml)
for the YAML version.

### 4. Add it to a dashboard

Add the helper as a tile with a slider. [`examples/dashboard-card.yaml`](examples/dashboard-card.yaml)
has a small card that also shows the chamber temperature and the fan.

## Settings

| Setting | Default | Notes |
|---------|---------|-------|
| Target chamber temperature | 35 °C | Used only when no helper is selected |
| Target temperature helper | none | Overrides the fixed target. 0 = off |
| Hysteresis | 1 °C | Fan steps up at target + 1, down at target − 1 |
| Fan speed steps | 10, 20, 30 % | The highest is the ceiling |
| Minimum time between changes | 60 s | Raise it if the chamber responds slowly |
| Active print states | running, prepare, pause | |
| Turn the fan off when the print ends | off | Leave off to let the printer run its own cooldown |

### Tuning tips

- **Chamber overshoots, then undershoots:** raise the minimum time between
  changes (90–120 s) or widen the hysteresis to 1.5–2 °C.
- **Chamber never reaches the target:** in a cold room, or with a low bed
  temperature (cool-tack plates), the bed may not give off enough heat for that
  target. The fan will already be off at that point, so close the door and lid,
  give it time early in the print, or try a lower target.
- **Chamber keeps rising at 30 %:** that's the printer's cooling taking over, by
  design. Add a higher step (40 or 50 %) if you want the blueprint to keep pulling
  heat out before the printer's own cooling does.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| No `fan.*_chamber_fan` entity, only a "Chamber fan speed" sensor | Developer mode is off (see [Developer mode](#developer-mode)) |
| H2C: fan bounces between 10 % and 20 % and never turns off | ha-bambulab older than 3.0.2 misreads the fan speed. Update it and restart Home Assistant |
| Nothing happens | Target is 0, no print is running, or the chamber is within the hysteresis band |
| Fan changes on its own | The printer's firmware also drives this fan. The blueprint re-checks every 30 s and steps from wherever the fan is |
| Want to see its decisions | Open the automation → **Traces**. Every run lists `temp`, `target`, `current`, `step_up` and `step_down` |

## Limitations

- This is a bang-bang controller with small steps, not a PID loop. It settles
  within about ±1–2 °C of the target, which is plenty for this job.
- Air duct mode, door and lid state, and bed temperature all affect how warm the
  chamber can get. The blueprint only controls the exhaust.
- Don't use it to *cool* a chamber for ABS, ASA or PC. Those want heat; use the
  printer's own chamber heater.

## License

[MIT](LICENSE)

---

<p align="center">
  <a href="https://cfxdesignlab.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cfx-logo-on-dark.svg"><img src="assets/cfx-logo-on-light.svg" alt="CFX Design Lab" width="56"></picture></a><br>
  Made by <a href="https://cfxdesignlab.com">CFX Design Lab</a> · <a href="https://clusterflux.io">clusterflux.io</a>
</p>
