<p align="center">
  <img src="https://raw.githubusercontent.com/laboratoryyingong/splashme-home-assistant/main/images/logo-light.png" alt="SplashMe" width="320">
</p>

<h1 align="center">SplashMe Pool Systems</h1>

<p align="center"><strong>Smart. Simple. Connected.</strong></p>

<p align="center">
  <a href="https://github.com/laboratoryyingong/splashme-home-assistant/releases"><img src="https://img.shields.io/github/v/release/laboratoryyingong/splashme-home-assistant?include_prereleases&label=release" alt="Latest release"></a>
  <a href="https://hacs.xyz"><img src="https://img.shields.io/badge/HACS-default-41BDF5" alt="HACS default repository"></a>
  <a href="https://www.splashmepool.com.au/"><img src="https://img.shields.io/badge/splashmepool.com.au-002b66" alt="SplashMe website"></a>
</p>

Control your SplashMe pool controller from Home Assistant over your local
network. Sign in once with your SplashMe account; after that every reading and
every command goes directly between Home Assistant and the controller, with no
cloud round trip.

## About SplashMe

[SplashMe](https://www.splashmepool.com.au/) is an Australian-owned, locally
manufactured pool automation system. The Automation Controller runs
filtration, dosing, heating, lighting, cleaners and water features from one
place; the Sensor & Dosing Module keeps water chemistry and temperature in
check; the Power Xpander and Poolside Switch add more equipment and a control
point by the pool. It installs alongside existing equipment, works with the
major pool equipment brands and receives over-the-air updates.

This integration brings the same controller into Home Assistant, so the pool
can take part in your automations and dashboards next to the rest of your
home.

> **Early access.** This integration is in active testing and changes often.
> Local control needs a controller firmware that is rolled out on request:
> email **support@splashmepool.com.au** with your controller's device ID
> (shown in the SplashMe app) and we will upgrade it for you. Please report
> anything that does not work through the
> [issue tracker](https://github.com/laboratoryyingong/splashme-home-assistant/issues).

## What you get

- **Water chemistry**: pH, ORP, water and ambient temperature, pressure,
  doses today, drum volumes and chemical remaining, desired pH / ORP setpoints.
- **Pump**: on/off, speed, mode, start-up status (starting, priming), flow
  rate, brand, and a **Pump Run Timer** setting: with it set, a manual start
  (from the app, Home Assistant or a button) runs for that long and then hands
  the pump back to its schedule. **Prime Timeout Remaining** is the time the
  pump still has to build prime pressure before the dry-run protection stops
  it (it counts down from the controller's prime time, 4 minutes by default,
  and drops to 0 the moment flow is confirmed), not the length of the priming
  itself, which usually takes well under a minute.
- **Held readings**: pH, ORP and water temperature are only valid with flow,
  so they keep the last good value while the pump is off; each carries a
  `last_reading` attribute with the time it was taken.
- **Heating**: a thermostat for the pool and one for the spa (**Pool
  Heating**, **Spa Heating**) when something can heat them. Heat / off picks
  whether that heater (or solar, when that is all it has) may be used, and a
  heater shared by the pool and spa is switched by both thermostats together.
  The controller heats only while the filter pump runs and the water is below
  the target. The controller has one water probe, so each thermostat shows the
  last reading taken while its own water was circulating.
- **Auxiliary outputs** (lights and other relays).
- **Schedules**: one switch per schedule on the controller, plus
  `splashme.create_schedule`, `splashme.update_schedule` and
  `splashme.delete_schedule` services. A pump schedule with *Linked Devices*
  in the app (ozone, UV, ioniser, cleaner) is stored as one record per device
  with the same times; the pump schedule's switch names them (*Schedule 2
  Main Pump + Ozone*), lists them in `linked_devices`, toggles them with it,
  and the dashboard shows only the pump schedule, as the app does.
- **SplashMe dashboard**: a ready-made sidebar panel with tank, heater and
  chemistry cards, generated for each controller from the equipment it has,
  and a Trends tab with the history graphs.
- Diagnostics download for support.

## Requirements

- Home Assistant 2025.2 or newer.
- A SplashMe account with at least one paired controller.
- Controller firmware **2.5.46 or newer** (see the early access note above).
- The controller and Home Assistant on the same local network. The controller
  announces itself with mDNS; it must be reachable on TCP port 8080.

## Installation

### HACS (recommended)

SplashMe is in the HACS default store, so no custom repository is needed.

1. In HACS search for **SplashMe** and install it.
2. Restart Home Assistant.

Updates arrive through HACS like any other integration. When we publish a new
release, HACS shows an update; install it and restart Home Assistant.

### Manual

Copy `custom_components/splashme` into the `custom_components` folder of your
Home Assistant configuration directory and restart Home Assistant.

## Setup

1. Go to **Settings → Devices & services → Add integration** and pick
   **SplashMe**.
2. You are sent to the SplashMe sign-in page. Sign in with the same account
   you use in the SplashMe app.
3. The integration scans the local network for every controller paired to
   your account and adds the ones it finds. Controllers it cannot find are
   listed; make sure they are powered and on the same network, then choose
   **Scan again**, or finish and they are added the next time they are seen.

Signing in is needed once. The SplashMe cloud is only used during setup to
confirm which controllers belong to you; afterwards the integration talks to
the controller directly.

Each controller gets a ready-made **Pool** dashboard in the sidebar. On the
controller's entry, **Configure** lets you turn it off or choose what it
shows and to whom:

- **Full dashboard for everyone** (default): dosing drums, chemistry,
  schedules, filtration, heating, every output, and a Trends tab.
- **Basic dashboard for everyone**: just the pump, heating, lights, the other
  outputs (jets, blower, ...) and the water temperature.
- **Basic for users, full for administrators**: a basic **Pool** for the
  household and a full **Pool Admin** that only administrators see.
- **Full dashboard for administrators only**: useful for wall tablets and
  guest accounts.

A dashboard only hides controls. Home Assistant has no per-user permissions
on entities, so any signed-in user can still use them from scripts,
automations or the developer tools.

If the SplashMe app stays the way you control the pool, turn on
**Read-only (observe only)** under **Configure**. Home Assistant then only
reads the controller: there are no switches, settings, lights, thermostats or
schedule services for it, and nothing is ever written to it. The entities that
control the controller stay listed as unavailable while it is on, so their
names and areas come back when you turn it off.

## Apple Home and Google Home

The integration does not talk to Apple Home or Google Home itself; use Home
Assistant's **HomeKit Bridge** or **Google Assistant** integration and pick
the SplashMe entities to expose. A small set works best for a household:

| Include | Shows up as |
|---|---|
| The pump's switch (**Filter Pump**, or the name you gave that output) | Switch |
| **Pool Heating**, **Spa Heating** | Thermostat: heat / off, target, water temperature |
| **Solar Heater**, when the pool also has a heater | Switch |
| `light.*` entities | Light |
| Switches of outputs you use by hand: jets, blower, waterfall, ... | Switch |
| **Water Temperature** | Temperature sensor |

Leave out the dosing switches, schedule switches, the settings numbers and
the buttons: they are maintenance settings or one-shot commands, not
accessories. The dashboard options above do not affect what the bridge sees;
it has its own include list.

## Community packages

Things other owners have built on top of the integration's entities. They are
not part of the integration and we do not support them, but they may save
you an afternoon.

- **Estimated free chlorine from ORP**
  ([#14](https://github.com/laboratoryyingong/splashme-home-assistant/issues/14)):
  a Home Assistant package that turns the ORP reading into a free chlorine
  figure in ppm, corrected by the results you get back from the pool shop,
  plus the grams of chlorine the cell made today. It reads SplashMe entities
  only and writes nothing to the controller. The figure is an estimate, not
  a measurement: ORP probes drift and the ORP to chlorine relationship varies
  from pool to pool, so keep testing the water.

## Troubleshooting

**After signing in, the browser lands on a page that cannot be reached
(for example `localhost:8123/auth/external/callback?...`).**
The sign-in page hands you back to Home Assistant through
my.home-assistant.io, which uses the Home Assistant address saved in your
browser. Open <https://my.home-assistant.io/>, set the Home Assistant URL to
the address you normally use (such as `http://homeassistant.local:8123` or
your Home Assistant's IP address with port 8123), save, then add the
integration again. To rescue the current attempt instead, edit the address
in the browser bar: replace the host with your Home Assistant address and
keep everything after `/auth/external/callback` unchanged.

**Every card on the Pool dashboard says "Custom element doesn't exist:
splashme-…-card" (or "Configuration error") right after installing or
upgrading.**
The dashboard uses the integration's own cards, and a browser page or app that
was already open does not have them yet. Reload the page (or close and reopen
the Home Assistant app) and the dashboard loads normally. The cards are
loaded with the page rather than listed under Settings → Dashboards →
Resources, so their absence there is expected.

**The scan finds 0 of N paired devices.**
The controller must be powered on, on the same network as Home Assistant,
and running firmware 2.5.46 or newer. Multicast DNS must be able to cross
between Home Assistant and the controller, so a Wi-Fi guest network or VLAN
in between will block discovery. Choose **Scan again** once fixed, or finish:
the controller is added automatically the next time it is seen.

**"Your SplashMe account is not paired with this device".**
Only controllers paired to the account you signed in with can be added.
Sign in with the account that owns the controller in the SplashMe app.

**pH, ORP and water temperature don't change while the pump is off.**
This is expected. Without water flow the probes sit in still water, so these
sensors keep the last reading taken while the pump was running, and update
again once it has been running for about 2 minutes (**Chemistry Stable** turns
on). Flow rate and pressure stay live, so they show the pump is off. Right
after installing, the held sensors read "unknown" until the pump has run once.

**Acid Remaining or Chlorine Remaining is wrong, or does not go down after a dose.**
The controller only counts a dose down from a valid drum volume. A drum volume
entered with an old version of the SplashMe app can be stored in the wrong
unit (it then reads as something like 0.014 L). Set **Acid Drum Volume** to the
drum size, then set **Acid Remaining** (**Settings → Devices & services →
SplashMe →** your controller, under Configuration) to what is actually left.
**Reset Acid Volume** sets it back to a full drum. Chlorine works the same way.

**The dashboard has no heater dial.**
The target temperature dial appears when the heater's output is set up as
Pool Heater, Spa Heater or Solar in the SplashMe app: the controller then runs
it to the target temperature. A heater on a general auxiliary output is only
switched on and off. Give that output a name containing "heat" (such as "Heat
Pump"), in the SplashMe app or by renaming its switch in Home Assistant, and
the dashboard shows its switch under Heating.

**The Pool dashboard doesn't pick up changes.**
Once you edit the Pool dashboard, the integration leaves it alone, so new
equipment and dashboard improvements no longer appear. Press **Reset Pool
Dashboard** (**Settings → Devices & services → SplashMe →** your controller,
under Configuration) to go back to the generated layout; your edits are lost.

## Getting help

- Something not working: open an
  [issue](https://github.com/laboratoryyingong/splashme-home-assistant/issues)
  and attach the diagnostics file (**Settings → Devices & services →
  SplashMe → three-dot menu → Download diagnostics**).
- Firmware upgrades and account questions: support@splashmepool.com.au.
