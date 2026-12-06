# TVHeadend Tuner Monitor — Home Assistant Integration

A custom Home Assistant integration that monitors your local TVHeadend instance, reports the connectivity state of every DVB tuner and IPTV input, exposes signal-quality metrics, and provides a one-click restart button.

---

## Features

| Entity type | What it does |
|---|---|
| **Binary sensor – Available** (per input) | `ON` when that input is listed by TVHeadend. A DVB adapter stays listed while idle. An IPTV input is listed while a stream is active. |
| **Binary sensor – Streaming** (per input) | `ON` while the input has at least one subscription |
| **Sensor – Signal Strength** | Signal level in % (relative) or dB (absolute). Unknown for IPTV, and for a DVB tuner that is idle. |
| **Sensor – SNR** | Signal-to-noise ratio. Unknown for IPTV. |
| **Sensor – BER** | Bit-error rate. Unknown for IPTV. |
| **Sensor – Uncorrected Blocks** | UNC counter per input |
| **Sensor – Active Subscriptions** | Live recordings / streams on that input |
| **Sensor – Bitrate** | Current bitrate, in kbps |
| **Sensor – Total Tuners** | Inputs seen so far, including an IPTV input that is currently idle |
| **Sensor – Available Tuners** | Inputs present in the latest `/api/status/inputs` response |
| **Sensor – Server Version** | TVHeadend software version string |
| **Button – Restart TVHeadend** | Calls a `shell_command` to restart the service |

Each DVB tuner and each IPTV input gets one device and the same eight entities: **Available**, **Streaming**, **Signal Strength**, **SNR**, **BER**, **Uncorrected Blocks**, **Active Subscriptions**, and **Bitrate**. The server device has **Total Tuners**, **Available Tuners**, **Server Version**, and the restart button.

IPTV inputs are created on the poll where a stream first uses that input name. See [IPTV inputs](#iptv-inputs).

---

## Requirements

- Home Assistant 2023.x or newer
- TVHeadend 4.2 or 4.3 running locally (HTTP API must be reachable)
- Network access from HA to TVHeadend (default port **9981**)

---

<!-- ha-marketplace:exclude-start -->
## Installation

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=jb123567&repository=TV-Headend-HA-Tuner-Monitor&category=integration)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=jb123567&repository=TV-Headend-HA-Tuner-Monitor&category=integration)

The Marketplace badge needs Home Assistant 2026.11 or newer. The HACS badge opens HACS on older versions, and the Marketplace on 2026.11 and newer.

### Option 1 – HACS or the Marketplace (recommended)

Once this repository is in the default catalog, search for **TVHeadend Tuner Monitor** and install it.

Until then, add it as a custom repository:

1. Open HACS → Integrations → ⋮ → Custom repositories. On Home Assistant 2026.11 and newer, use **Settings → Marketplace**.
2. Add this repository URL, category **Integration**.
3. Install **TVHeadend Tuner Monitor** and restart Home Assistant if it asks you to.

### Option 2 – Manual

1. Copy the `custom_components/tvheadend_tuner/` folder into your Home Assistant config directory:
   ```
   <config>/custom_components/tvheadend_tuner/
   ```
2. Restart Home Assistant.

The integration domain is `tvheadend_tuner`, and the folder in this repository now uses that same name. Home Assistant requires the folder name to match the domain. HACS and the Marketplace install into `custom_components/tvheadend_tuner/` because they install by domain, so an install that already came from HACS is already in the right folder. Config entries stay on the domain `tvheadend_tuner`.

If you previously copied this repository in by hand as `custom_components/tv_headend_monitor/`, delete that old folder after updating and restart. Leaving both folders in place loads the integration twice under the same domain.

<!-- ha-marketplace:exclude-end -->

---

## Configuration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=tvheadend_tuner)

1. Go to **Settings → Devices & Services → Add Integration**.
2. Search for **TVHeadend Tuner Monitor**.
3. Fill in:
   - **Host** – IP address or hostname of your TVHeadend server (e.g. `192.168.1.10`)
   - **Port** – default `9981`
   - **Username / Password** – leave blank if TVHeadend has no auth
   - **Scan interval** – how often to poll (default 30 s, min 10 s)

---

## Enabling the Restart Button

TVHeadend has no HTTP restart endpoint, so the restart button uses Home Assistant's `shell_command` integration.

### If HA runs on the **same host** as TVHeadend (bare-metal / venv):

Add to `configuration.yaml`:
```yaml
shell_command:
  restart_tvheadend: "sudo systemctl restart tvheadend"
```

You may need to allow the `homeassistant` user to run this without a password:
```
# /etc/sudoers.d/ha-tvheadend
homeassistant ALL=(ALL) NOPASSWD: /bin/systemctl restart tvheadend
```

### If TVHeadend runs in **Docker**:

```yaml
shell_command:
  restart_tvheadend: "docker restart tvheadend"
```

(Replace `tvheadend` with your actual container name.)

### If TVHeadend is on a **different host** (SSH):

```yaml
shell_command:
  restart_tvheadend: "ssh user@192.168.1.10 'sudo systemctl restart tvheadend'"
```

After editing `configuration.yaml`, go to **Developer Tools → YAML → Reload Shell Command**.

---

## IPTV inputs

DVB adapters are always included in TVHeadend's `/api/status/inputs` response, including while they are idle, so their entities are created when the integration loads.

An IPTV input appears in that response when a stream starts. TVHeadend names the slot (`IPTV #1`) and reports the stream (`1 - Sky Sports Main Event in IPTV #1`). The next poll creates that input's device and the same eight entities a DVB tuner has. Nothing has to be reloaded.

The input name is the identity. `IPTV #1` stays `IPTV #1` from one session to the next. DVB entity IDs use this same name rule, so those IDs stay the same. The session `uuid` changes when a stream starts and is stored only as an attribute.

When the stream stops, TVHeadend omits the input. With nothing else reported, the body is `{"entries":[],"totalCount":0}`. The entities stay registered and go idle:

- **Available** and **Streaming** turn off
- **Active Subscriptions** returns to 0
- Signal, SNR, and BER stay unknown, because TVHeadend sends scale 0 for IPTV

History and dashboards keep the same entity IDs. A restart restores every input that already has a device, idle, until the next stream. **TVHeadend Total Tuners** includes those idle inputs. **TVHeadend Available Tuners** counts inputs in the latest response.

A renamed input is tracked under the name TVHeadend reports. The device model is `IPTV Input` when that name contains "IPTV". Every other name keeps the model `DVB / SAT>IP Tuner`.

---

## Example Automations

### Alert when a tuner disconnects

```yaml
automation:
  - alias: "Notify when DVB tuner disconnects"
    trigger:
      - platform: state
        entity_id: binary_sensor.dvb_t_0_available
        to: "off"
    action:
      - service: notify.mobile_app_your_phone
        data:
          message: "⚠️ DVB tuner disconnected! Check the USB connection."
```

### Auto-restart TVHeadend if all tuners drop

```yaml
automation:
  - alias: "Restart TVHeadend if all tuners lost"
    trigger:
      - platform: numeric_state
        entity_id: sensor.tvheadend_available_tuners
        below: 1
        for: "00:02:00"
    action:
      - service: button.press
        target:
          entity_id: button.restart_tvheadend
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| "Cannot connect" during setup | Check host/port, firewall, and that TVHeadend is running |
| All tuners show disconnected | Check TVHeadend → Configuration → DVB Inputs; adapters must be enabled |
| Signal values are 0 | Tuner is idle (no active subscription); values are only live when tuning. IPTV signal, SNR, and BER stay unknown; that is what TVHeadend reports. |
| IPTV input has no entities | Start the stream and wait for the next poll. The input is added automatically and kept after the stream stops. |
| Restart button shows notification instead of restarting | Follow the shell_command setup steps above |

---

## File structure

```
custom_components/tvheadend_tuner/
├── __init__.py          # Integration setup / teardown
├── manifest.json        # Integration metadata
├── strings.json         # Config-flow strings
├── translations/en.json # English strings shown in the UI
├── const.py             # Constants
├── config_flow.py       # UI-driven config & options flow
├── coordinator.py       # DataUpdateCoordinator (polling)
├── inputs.py            # Stable input names and dynamic discovery
├── tvheadend.py         # Async TVHeadend HTTP API client
├── binary_sensor.py     # Tuner connected/disconnected sensors
├── sensor.py            # Signal quality + aggregate sensors
└── button.py            # Restart button
```
