# Janzeer node in Home Assistant

A Home Assistant **package** of RESTful sensors for a Janzeer node - no custom
component, nothing to install from HACS. It shows the node's sync status, block
heights, peer count and version next to your other home devices, derives a
single "node healthy" signal, and can notify you when the node stays unhealthy
or when an update is available.

## What you get

| Entity | Source | Meaning |
|---|---|---|
| `sensor.janzeer_sync_status` | `GET /api/v1/info/sync` | `SYNCHRONIZED` when the node has caught up |
| `sensor.janzeer_tip_height` | `GET /api/v1/info/sync` | Height of the node's chain tip, in blocks |
| `sensor.janzeer_target_height` | `GET /api/v1/info/sync` | Height the node is syncing towards, in blocks |
| `sensor.janzeer_peers` | `GET /api/v1/info/sync` | Connected peers |
| `sensor.janzeer_sync_progress` | derived | Tip / target as a percentage |
| `sensor.janzeer_node_version` | `GET /api/v1/info/version` | Running node version, e.g. `0.1.16` |
| `sensor.janzeer_latest_version` | `GET /api/v1/info/update` | Newest released node version |
| `binary_sensor.janzeer_update_available` | `GET /api/v1/info/update` | On when a newer node version exists (`device_class: update`) |
| `binary_sensor.janzeer_node_healthy` | derived | On when the node is synchronized, has at least one peer, and its tip moved in the last 3 minutes |

Plus two example automations: a notification when "node healthy" has been off
for 5 minutes, and a notification when an update becomes available.

## Setup

1. **Enable packages.** In your Home Assistant `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. **Copy the package.** Put `janzeer.yaml` from this folder into the
   `packages/` folder of your Home Assistant configuration.

3. **Set the node address - in one place.** The address lives in a single
   helper at the top of `janzeer.yaml`:

   ```yaml
   input_text:
     janzeer_node_url:
       initial: "http://localhost:7019"
   ```

   Change `initial` to your node's address (a node serves its API on port
   7019 by default), for example `http://192.168.1.50:7019`. Every sensor
   builds its URL from this one value, and you can also change it later from
   the UI under **Settings -> Devices & services -> Helpers -> Janzeer node
   URL** - no file edit, no restart of the node.

   Prefer a plain literal URL? Replace each `resource_template:` line in
   `janzeer.yaml` with `resource:` followed by the full URL, e.g.
   `resource: "http://192.168.1.50:7019/api/v1/info/sync"`, and delete the
   `input_text` block.

4. **Restart Home Assistant** (or reload: Developer tools -> YAML ->
   Restart). The entities above appear under the names in the table.

5. **Check the automations.** They are created disabled-by-default style
   examples under **Settings -> Automations & scenes**; they send through the
   generic `notify.notify` service. Edit them to use your own service, for
   example `notify.mobile_app_<your_phone>`, if you want the alerts on your
   phone.

## How "node healthy" works

`binary_sensor.janzeer_node_healthy` is a template binary sensor that is on
only while **all three** hold:

- `sensor.janzeer_sync_status` is `SYNCHRONIZED`,
- `sensor.janzeer_peers` is above 0,
- the tip height changed within the last 3 minutes (the sensor's
  `last_changed` timestamp is recent - a stalled chain stops moving it).

If the node cannot be reached at all, the REST sensors go `unavailable` and
the healthy sensor reports `unavailable` rather than a misleading "off"; the
5-minute automation therefore also covers a node that comes back in a bad
state. Poll intervals: sync every 30 s, version every 10 min, update check
every hour - change `scan_interval` in `janzeer.yaml` if you want different
rates.

## Trying the API by hand

The package reads exactly what the node serves; you can see the same JSON in a
terminal:

```bash
curl -s http://localhost:7019/api/v1/info/sync
curl -s http://localhost:7019/api/v1/info/version
curl -s http://localhost:7019/api/v1/info/update
```

Each answer wraps its fields in a `payload` object, e.g. sync returns
`payload.syncStatus`, `payload.tipHeight`, `payload.targetHeight` and
`payload.peers` - those are the paths the sensors' `value_template`s read.

## Troubleshooting

- **All entities `unavailable`:** the address in `input_text.janzeer_node_url`
  is wrong, the node is stopped, or Home Assistant runs in a container/VM that
  cannot reach the node - `localhost` then means Home Assistant's own
  container, so use the node's LAN address instead.
- **Entities exist but never change:** check the node itself with the `curl`
  commands above; a node that is still syncing reports a `syncStatus` other
  than `SYNCHRONIZED`, and "node healthy" stays off until it catches up.
- **No automations:** packages load automations too, but a full restart is
  needed the first time - a YAML reload of automations alone is not enough
  when the package file is new.
