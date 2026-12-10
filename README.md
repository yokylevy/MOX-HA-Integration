# MOX-HA-Integration

Control a [Mox](http://www.mox.com.au/lt/index.htm) smart home system from [Home Assistant](https://www.home-assistant.io/), using a set of [AppDaemon](https://appdaemon.readthedocs.io/) apps, with optional MQTT entities, room dashboards and timers.

Mox is an Australian home automation system: controllers in the electrical board switch the lights, ceiling fans, air conditioners and boilers, and move the curtains, and wall keypads and a touch panel control them. Mox doesn't speak any standard IoT protocol, but its gateway accepts simple UDP messages on the local network. This project speaks that protocol, so Home Assistant becomes the Mox system's brain: every Mox output appears in Home Assistant, follows the wall switches in real time, and can be used by any automation, dashboard or voice assistant.

## Features

- **Every Mox output in Home Assistant.** On/off outputs (lights, fans, air conditioners, boilers) are `input_boolean` helpers, and curtains are `input_number` helpers (0-100, 100 = open). Changing a helper switches the device. Using a wall switch updates the helper within a second, so Home Assistant always shows the real state.
- **Reliable two-way sync.** There are no feedback loops: a change that came from Mox isn't sent back. Quick toggles are delayed, never dropped. Every on/off command is checked and sent again if it was lost. After a restart, all states are refreshed within seconds.
- **Real entities through MQTT (optional).** Each device is also a proper `light`, `fan`, `switch` or `cover`, with a curtain **stop** button (Mox's own stop command). They work with areas, "turn off all lights", voice assistants and HomeKit / Google bridges. When the gateway is offline, they show as unavailable.
- **Gateway monitoring.** `binary_sensor.mox_gateway_online` goes off when Mox stops answering, ready for an alert automation.
- **Wall switches for replaced controllers (optional).** If a Mox curtain controller was replaced, for example by a KinCony F16 running ESPHome, its Mox wall switches can drive the new covers: hold to open or close, a short press to stop, a short press to nudge, just like Mox.
- **Daily timers (optional).** Several on/off times per device, for example the air conditioners, set from the dashboard. Optionally the room fan comes on when the air conditioner goes off (fan swap).
- **"Away from home" (optional).** A helper that any Mox wall switch turns off, because someone is home. Automations can skip things while you're away.
- **Shabbat and holidays (optional).** While the Jewish Calendar's *issur melacha* sensor is on, devices that should be on are switched on again after a power cut.
- **Room dashboards (optional).** `tools/make_dashboards.py` builds AppDaemon HADashboard pages from a short rooms file: a main page with a tile per room, and a page per room with its lights, fans, switches, curtains (▲ ■ ▼) and timers. There's a frosted-glass skin with a background picture and a phone layout chosen automatically, and HTTPS and a password are supported.
- **Your data stays yours.** The device list (controllers, outputs, names) is a YAML file outside the code. The repository holds only code and examples.

## Architecture

```
  Home Assistant                            AppDaemon add-on                          Mox
 ┌──────────────────────┐   state changes  ┌──────────────────────┐   UDP 6670    ┌──────────────┐
 │ input_boolean.*      │ ───────────────▶ │ mox_control          │ ────────────▶ │              │
 │ input_number.*       │                  │  commands, rate      │               │   Mox        │
 │ (one per Mox output) │ ◀─────────────── │  limit, confirmation │               │   gateway    │
 │                      │   helper updates │ mox_status_requester │ ◀──────────── │              │
 │ binary_sensor.       │ ◀─────────────── │  polls, receives,    │   UDP 6666    │  controllers │
 │  mox_gateway_online  │                  │  gateway sensor      │  (statuses,   │  wall keys   │
 │                      │                  │ mox_switches         │   key presses)│  panel       │
 │ light/fan/switch/    │   MQTT discovery │ mox_mqtt ─ Mosquitto │               └──────────────┘
 │ cover.* (optional)   │ ◀──────────────▶ │ mox_timers           │
 └──────────────────────┘                  └──────────────────────┘
            ▲                                         ▲
            │ dashboards, automations,                │ mox_data/mox_devices.yaml
            │ voice assistants                        │ (device list, reloaded on save)
```

- **Commands (Home Assistant → Mox).** A helper changes, from the dashboard, an automation, an MQTT entity or the timers. `mox_control` sends the matching UDP message to the gateway, then checks 2 seconds later that the device really switched.
- **Statuses (Mox → Home Assistant).** The gateway reports device states to whoever asked it last, for a few minutes after a request, so `mox_status_requester` asks about one device every 30 seconds. Each reported change first tells `mox_control` ("this came from Mox, don't send it back") and then updates the helper.
- **The helpers are the single source of truth.** MQTT entities, timers and dashboards all read and write the helpers, so every part stays consistent, and each optional app can be removed on its own.

## Repository contents

| Path | What it is |
|------|------------|
| `appdaemon/Mox/mox_control.py` | **Required app.** Home Assistant → Mox: sends helper changes to the gateway, with feedback-loop protection, a 2-second rate limit (delayed, never dropped), command confirmation and resend, curtain stop, Shabbat recovery, and device list reload. |
| `appdaemon/Mox/mox_status_requester.py` | **Required app.** Mox → Home Assistant: receives status messages on UDP 6666, updates the helpers, polls the gateway so it keeps reporting, publishes `binary_sensor.mox_gateway_online`, handles the "away from home" switch, and forwards wall switch messages to `mox_switches`. |
| `appdaemon/Mox/mox_protocol.py` | The Mox UDP protocol: builds switch, curtain, stop and status-request messages, and parses status replies (see [The Mox protocol](#the-mox-protocol)). Plain Python, unit tested. |
| `appdaemon/Mox/mox_devices.py` | Loads and validates `mox_devices.yaml` (devices, gateway address, optional `kind`/`title`/`icon`), and reloads it in place when the file is saved. |
| `appdaemon/Mox/mox_mqtt.py` | Optional app: publishes every device through MQTT discovery as a light, fan, switch or cover, mirrors the helpers, and passes MQTT commands back (including curtain STOP). |
| `appdaemon/Mox/mox_switches.py` | Optional app: Mox wall switches of replaced controllers → other Home Assistant covers (keypad buttons with long/short press behaviour, and switches that command old outputs directly). |
| `appdaemon/Mox/mox_timers.py` | Optional app: daily on/off timers per device from dashboard helpers, and the fan swap. |
| `appdaemon/Mox/apps.yaml` | Registers the apps with AppDaemon. Every option is listed as a comment. |
| `mox_data/mox_devices.example.yaml` | Example device list. Copy it to `mox_devices.yaml` (kept outside the repository) and list your devices. |
| `config/configuration.yaml` | Example Home Assistant configuration: helpers for the devices, Jewish Calendar, HTTPS. |
| `tools/make_dashboards.py` | Generates the HADashboard pages (wide and phone layouts) from a rooms file. |
| `dashboards/rooms.example.yaml` | Example rooms file for `make_dashboards.py`. |
| `dashboards/custom_css/mox_glass/` | The frosted-glass dashboard skin (based on AppDaemon's *glassic*), with a background picture and the automatic phone layout switch. |
| `dashboards/custom_widgets/` | Dashboard widgets: `cover_up` / `cover_stop` / `cover_down` buttons, and `confirm_switch` (asks "are you sure?" before switching; built on `baseconfirmswitch/`). |
| `tests/` | Unit tests for the apps and the dashboard generator, with a small fake AppDaemon (`tests/fake_appdaemon`), so no Home Assistant or Mox is needed: `pip install pyyaml`, then `python -m unittest discover tests`. |

The rest of this README covers the protocol, installation, every optional feature and troubleshooting. The history of the project is at the end, in [Background](#background).

## The Mox protocol

The gateway listens on UDP port **6670**. Each Mox controller has a number and 8 outputs numbered **17-24**. Messages are hex bytes:

| Message | Format (hex) |
|---------|--------------|
| Switch on/off | `03` + controller (6 digits) + output (2) + `0100000203` + `01` on / `00` off |
| Set curtain | `03` + controller (6) + output (2) + `0100000204` + position (2) + `00` |
| Stop curtain | `07` + controller (6) + output (2) + `0200000402` (the message a Mox wall switch sends) |
| Request status | `02` + controller (6) + output (2) + `0100000102` |
| Reply: on/off | `03` + controller (6) + output (2) + `0100000303` + `01` on / `00` off |
| Reply: curtain | `03` + controller (6) + output (2) + `0100000304` + position (2) + `00` |

Status replies are sent to UDP port **6666** on the Home Assistant host. The gateway answers a status request for that device, keeps reporting device status for a few minutes afterwards, and reports every change immediately, which is why the requester polls every 30 seconds. It also passes on other clients' traffic, such as the wall panel's status requests (starting `01`) and wall button presses (`02` + controller + a channel above 24 + `010000020301`). Only the two reply formats above are read as statuses; wall switch key presses, curtain commands and stops are passed on to `mox_switches`. The [homebridge-mox](https://github.com/YahavGB/homebridge-mox) project documents the same messages, and dimmer ones too.

After every on/off command, `mox_control` asks Mox for that device's status 2 seconds later. If the device didn't switch, the command is sent once more. If it still hasn't switched, the helper shows Mox's real state and `mox.log` has a warning. Curtains aren't checked this way, since they're still moving. When AppDaemon starts, the status of every device is requested once, so the helpers catch up within seconds.

## Requirements

- Home Assistant OS or Supervised, with the **AppDaemon** add-on installed (AppDaemon 4.x).
- The Mox gateway reachable from the Home Assistant host. Its address defaults to `172.16.254.254`; to change it, add a `gateway:` section to `mox_devices.yaml` (see the example file).
- Optional, for the MQTT entities: the **Mosquitto broker** add-on and the **MQTT** integration.
- Optional, for the Shabbat recovery: the **Jewish Calendar** integration.
- Optional, to generate dashboards or run the tests: Python 3 with PyYAML (`pip install pyyaml`) on any computer.

## Deployment

Paths below are for the AppDaemon add-on, whose folder is `/addon_configs/a0d7b954_appdaemon` on the host and `/config` inside the add-on. You can copy files with the Samba share, Studio Code Server or the SSH add-on.

1. **Copy the apps.** Copy everything in `appdaemon/Mox/` to `/addon_configs/a0d7b954_appdaemon/apps/mox/`.

2. **Create the device list.** Copy `mox_data/mox_devices.example.yaml` to `/addon_configs/a0d7b954_appdaemon/mox_data/mox_devices.yaml`, set your gateway's address and list your devices (name, controller, output, type). Keep it outside the `apps` folder: AppDaemon reads every YAML file in `apps` as app configuration.

3. **Create the helpers in Home Assistant.** For every device, add an `input_boolean` or `input_number` with the same name, either in the UI (Settings > Devices & services > Helpers) or in `configuration.yaml` as in `config/configuration.yaml`. Curtains need `min: 0`, `max: 100`, `step: 1`. Also add an `input_boolean` named `refresh_mox_status`: turning it on asks the gateway for the status of every device.

4. **Add the Mox log.** The apps write to a log named `mox_log`. Add it to `/addon_configs/a0d7b954_appdaemon/appdaemon.yaml`:

   ```yaml
   logs:
     mox_log:
       name: mox_log
       filename: /homeassistant/logs/mox.log
   ```

5. **Restart the AppDaemon add-on.** In its log you should see `Calling initialize() for mox_control` and `Calling initialize() for mox_status_requester` with no errors after them.

6. **Test.** Toggle a light from Home Assistant: `mox.log` shows `Command sent: setting <name> on`. Flip a wall switch: the helper changes and `mox.log` shows a line from `mox_status_requester`.

### Updating

- **Code:** copy the changed `.py` files to `apps/mox`. AppDaemon reloads the apps by itself.
- **Device list:** just save `mox_devices.yaml`. `mox_control` checks it every 30 seconds and reloads it (`mox.log`: `mox_devices.yaml reloaded: N devices`). If the file has an error, the log names it and the previous list stays in use. Add the Home Assistant helpers for new devices before saving. Changing `listen_port` needs an AppDaemon restart.

### Optional: Shabbat and holidays

`mox_control` resends the "on" command for every helper that is on, once a minute, while `binary_sensor.jewish_calendar_issur_melacha_in_effect_2` is on (from the Jewish Calendar integration). This restores devices after a power cut when nobody will switch them back on by hand. Without that sensor the feature stays inactive; to use another sensor, change `RECOVER_SENSOR` at the top of `mox_control.py`.

### Optional: "away from home" switch

Set `away_switch` to an `input_boolean` (for example one you turn on in the app when you leave). `mox_status_requester` turns it off whenever an on/off device is switched in Mox without Home Assistant asking, such as a wall switch, because someone is home. Changes made from Home Assistant don't count, nor do the first 2 minutes after AppDaemon starts (while the helpers catch up with Mox). `mox.log` shows `… turned off: <device> was switched at home`.

```yaml
mox_status_requester:
  module: mox_status_requester
  class: Mox_status_requester
  away_switch: input_boolean.away_from_home
```

### Optional: real lights, fans, switches and curtains (MQTT)

The helpers work everywhere in Home Assistant, but voice assistants and "turn off all the lights" only know them as generic switches. The `mox_mqtt` app also publishes every device through [MQTT discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery) as a proper entity: `light.<name>`, `fan.<name>`, `switch.<name>` or `cover.<name>` (curtains, with open, close, stop and position). Each one is its own device, so it can be put in an area.

The helpers stay the source of truth: an MQTT entity follows its helper, and a command to it changes the helper, which `mox_control` sends to Mox as usual. Existing automations and dashboards keep working. When the gateway is offline (`binary_sensor.mox_gateway_online` off) or AppDaemon stops, the MQTT entities show as unavailable.

1. Install the **Mosquitto broker** add-on and the **MQTT** integration, and create a Home Assistant user for AppDaemon (not an administrator). Put its name and password in Home Assistant's `secrets.yaml` as `mqtt_user` and `mqtt_password`.
2. Add the MQTT plugin to `appdaemon.yaml`, next to `HASS`, and restart the AppDaemon add-on:

   ```yaml
   appdaemon:
     plugins:
       HASS:
         ...
       MQTT:
         type: mqtt
         namespace: mqtt
         client_host: core-mosquitto
         client_port: 1883
         client_id: appdaemon_mox
         client_user: !secret mqtt_user
         client_password: !secret mqtt_password
         client_topics: NONE          # mox_mqtt subscribes to its own topics
         birth_topic: mox/bridge/status
         birth_payload: online
         will_topic: mox/bridge/status
         will_payload: offline
   ```

3. Optionally set `kind` (`light`, `fan` or `switch`, the default), `title` and `icon` for each on/off device in `mox_devices.yaml` (see the example file). Curtains are always covers. Changes are picked up within a minute; changing `title` or `icon` keeps the entity (and its area), changing `kind` replaces it.

`mox.log` shows `MQTT command: <name> ON` for each command from an MQTT entity. Without the plugin the app only logs `MQTT plugin not configured` and does nothing. Topics: `mox/<name>/state`, `mox/<name>/set`, and for curtains `mox/<name>/position` and `mox/<name>/set_position` (change `mox` with `topic_prefix` in `apps.yaml`).

### Optional: Mox wall switches for other curtains

If a Mox curtain controller was replaced (for example by a KinCony F16 running ESPHome) but its Mox wall switches are still on the wall, the `mox_switches` app connects them to the new covers. `mox_status_requester` passes it every switch message the gateway sends.

- **Buttons:** most Mox curtain switches send a press (`02` + controller + button + `0100000203` + `01`) and a release (`…02`). They behave like Mox curtains: hold to open or close fully, a short press in the opposite direction while the curtain moves stops it, and a short press while it's still moves it by `step` percent. This relies on the cover reporting `opening` / `closing` (ESPHome time-based covers do).
- **Outputs:** some switches are programmed to command a curtain output directly (`03` … `0100000204` + position, and `07` … `0200000402` to stop). Those commands are passed to the cover.

```yaml
mox_switches:
  module: mox_switches
  class: Mox_switches
  long_press: 0.6   # seconds held before it counts as a long press
  step: 5           # percent moved by a short press
  buttons:
    - {controller: 400, up: 169, down: 170, cover: cover.bedroom_curtain}
  outputs:
    - {controller: 400, port: 18, cover: cover.kitchen_curtain}
```

To find a switch's numbers, run a small UDP listener on the network that sends the gateway a status request every second (the gateway reports to whoever asked last) and press each half of the switch a different number of times. Stop it afterwards, or Home Assistant won't receive the presses. `mox.log` shows `Wall switch 400-169: cover… open` for each action.

### Optional: room dashboards (AppDaemon HADashboard)

`tools/make_dashboards.py` builds [HADashboard](https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html) pages from a short rooms file: a main page with a clock and a tile per room, and a page per room with its lights, fans and switches as tiles and a row per curtain with ▲ ■ ▼ buttons.

1. Copy `dashboards/custom_css` and `dashboards/custom_widgets` to the AppDaemon add-on folder (`/addon_configs/a0d7b954_appdaemon/`). The `mox_glass` skin shows frosted tiles over a background picture: put a photo named `background.jpg` in `custom_css/mox_glass/` (a dark blue gradient is used until then).
2. Copy `dashboards/rooms.example.yaml` somewhere private (for example `mox_data/dashboards.yaml`), list your rooms and devices, and run `python tools/make_dashboards.py mox_data/dashboards.yaml out`.
3. Copy `out/*.dash` to the add-on's `dashboards` folder and open `http://<home-assistant>:5050/Main?skin=mox_glass`. A room with `standalone: true` gets a page of its own, with no tile on the main page and no button back to it, for example for tenants of a rental unit; open it by its address (`/<id>`). It isn't a separate login: anyone with the dashboard password can open every page by its address. The `skin` setting is passed on when you move between pages. To use the skin even when a link has no `?skin=`, also copy `custom_css/mox_glass` to `custom_css/default`: AppDaemon looks for custom skins before its own. Every page is also made in a phone layout (4 columns, name ending in `_m`): the skin opens it by itself on screens narrower than 700 pixels, so one link works on phones and tablets.

**Secure access from outside.** HADashboard has no login by default, so don't open its port to the internet as it is. AppDaemon can use HTTPS with Home Assistant's certificate and a password (asked once per browser; it also protects the AppDaemon admin page and API). Put `appdaemon_password: ...` in Home Assistant's `secrets.yaml`, change the `http:` section of `appdaemon.yaml`, restart the add-on, then forward the port on your router:

```yaml
http:
  url: https://0.0.0.0:5050
  password: !secret appdaemon_password
  ssl_certificate: /ssl/fullchain.pem
  ssl_key: /ssl/privkey.pem
```

AppDaemon reads the certificate when it starts, so restart the add-on after the certificate is renewed.

### Optional: daily timers (for example for air conditioners)

The `mox_timers` app switches devices on and off at times set on the dashboard. Each device gets `slots` timers, unless its line in `devices` gives its own number (`- light.bedroom_light: 1`). Each timer is three helpers named after the device: `input_boolean.timer_<name>_<n>` (enabled), and `input_datetime.timer_<name>_<n>_on` and `_off` (time only). Create them under Settings > Helpers, or with the helper API. Times repeat every day, and a timer can run past midnight. Changing a timer's on or off time switches that timer on (unless both times are equal, which means not set); switch it off on the dashboard to pause it. While `away_switch` is on, "on" times are skipped and "off" times still run. After creating helpers, restart AppDaemon: it only knows entities that existed when it started (`mox.log` warns about missing ones). In the rooms file, `timers: 3` on a device adds its timer rows to the room page, under a label with the device's name; `timers: 1` adds a single row whose switch is named after the device ("Timer Light"), with no label. `mox.log` shows `Timer 2: input_boolean.parents_ac on`. Optional `fans:` (device → fan) adds a fan swap: while `input_boolean.fan_swap_<device>` is on, the fan goes on when the device goes off and off when it goes on (not on while away). `fan_swap: true` in the rooms file shows its switch under the timers.

```yaml
mox_timers:
  module: mox_timers
  class: Mox_timers
  slots: 3
  away_switch: input_boolean.away_from_home
  devices:
    - input_boolean.parents_ac
    - light.parents_light: 1   # one timer for this light
```

### Gateway online sensor and alert

`mox_status_requester` publishes `binary_sensor.mox_gateway_online` (device class *connectivity*). It is **on** while Mox messages keep arriving (normally many per minute) and turns **off** when none has arrived for 10 minutes. Its attributes show `last_message` and `messages_received`. Change the limit in `apps.yaml`:

```yaml
mox_status_requester:
  module: mox_status_requester
  class: Mox_status_requester
  offline_after: 600   # seconds without a Mox message before the gateway counts as offline
```

The sensor is created by AppDaemon, so it appears a few seconds after AppDaemon starts, and it is refreshed every 10 minutes (it comes back by itself after a Home Assistant restart). `mox.log` records each change (`Mox gateway is OFFLINE` / `online`).

Example automation that notifies a phone (replace `notify.mobile_app_my_phone` with your phone's notify action):

```yaml
- alias: Mox gateway offline alert
  triggers:
  - trigger: state
    entity_id: binary_sensor.mox_gateway_online
    from: 'on'
    to: 'off'
    id: offline
  - trigger: state
    entity_id: binary_sensor.mox_gateway_online
    from: 'off'
    to: 'on'
    id: online
  actions:
  - choose:
    - conditions:
      - condition: trigger
        id: offline
      sequence:
      - action: notify.mobile_app_my_phone
        data:
          title: Mox gateway offline
          message: >-
            No message from the Mox gateway since
            {{ state_attr('binary_sensor.mox_gateway_online', 'last_message') }}.
      - action: persistent_notification.create
        data:
          notification_id: mox_gateway_offline
          title: Mox gateway offline
          message: Check the gateway's power and network connection.
    - conditions:
      - condition: trigger
        id: online
      sequence:
      - action: notify.mobile_app_my_phone
        data:
          title: Mox gateway back online
          message: The Mox gateway is responding again.
      - action: persistent_notification.dismiss
        data:
          notification_id: mox_gateway_offline
  mode: queued
```

## Troubleshooting

- **`binary_sensor.mox_gateway_online` is off, or commands are logged but nothing switches and `mox.log` has no `mox_status_requester` lines:** the gateway can't be reached. Check its power and network connection, and that the `gateway` address in `mox_devices.yaml` is still right.
- **A device list edit isn't picked up:** `mox.log` shows `mox_devices.yaml not reloaded` with the bad entry (missing field, unknown `input_type`, duplicate name, or a controller/output used twice). Fix it and save again. If the file is broken when AppDaemon starts, the apps don't start and the error log names the entry.
- **A device changes in Mox but not in Home Assistant:** check that its name in `mox_devices.yaml` matches the helper exactly.

## Background

Making MOX smart home to work with Home Assistant.

Mox is an Australian company which develops smart home control devices.

However its devices doesn't work with IOT protocols.

You can learn more about Mox at their web site: http://www.mox.com.au/lt/index.htm

When we built our home at 2014 we used Mox for constructing the smart home we wanted to have.

Most of the lights, and all ceiling ventilators, air conditioners, and window shutters are controlled centrally from the electricity board by Mox controllers.

The main problem was with the 10" touch screen which controls the system, It stored all the automations scripts.

Then one day the screen stopped working. we could still use the wall switches to turn on and off things, but all the automations we planed didn't work anymore.

Fortunately I had another 7" screen in the 2nd flore, so I connected my laptop to it, and started sniffing the network traffic (using wireshark).

We have two types of controllers, a simple on/off for lights, ceiling ventilators etc. And a curtain controller which you can set the percentage off window covering with.

Each controller has a representing number and has 8 output contactors which are numbered from 17 to 24.

I found out that the system is using UDP protocol and the message sent was quite easy to understand.

The message started with a command type prefix (0x03 for sending command), the controller number and the output number (both hex), the percentage of window covering for curtain controller or 1/0 for on or off for the simple controller.

I started with sending a fake message using few lines off python code and it worked. I could turn my office light on and off.

I allso found that after sending the system a message, for few minutes it keeps sending back the status off (randomly selected) devices, and reports immediately on every device status change.

Then after few tries and fails, I found Home Assistant and app-daemon.

In Home Assistant configuration file, I declared Boolean variables for each on/off device, and a number variable for each curtain.

I wrote two little services. One that tracks every change in the variables values and sends a command to the represented device to fallow the change. And another one that listen to system messages, and whenever a device status is changed it changes the representing variable accordingly.

I added a separate file with a dictionarry off all my home devices, includig name, type, adress and port.

Now every change of any variable on my Home Assistant dashboard is turning devices on or off, and avery manual change (using wall switches) is represented amidiatly on my Home Assistant dashboard.

I can now do much more clever automations with my smart home than I could before.

The joy came back to my life :-), Hope it can help you too.
