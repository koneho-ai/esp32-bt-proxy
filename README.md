# ESP32 Bluetooth Proxy

ESPHome Bluetooth proxy firmware for a generic 30-pin classic ESP32 dev
board (ESP32-WROOM-32, 4 MB flash, USB-C). It forwards BLE
advertisements to Home Assistant and relays active GATT connections
over Wi-Fi. The proxy is protocol-agnostic: Home Assistant integrations
speak each device's protocol (e.g. a treadmill, a label printer).

## Configuration

- `bt-proxy.yaml` — the ESPHome config. 4 active connection slots
  (ESPHome default 3, recommended max 5); drop to 3 in both
  `esp32_ble.max_connections` and `bluetooth_proxy.connection_slots`
  if the board proves unstable.
- `secrets.yaml.example` — copy to `secrets.yaml` (gitignored) and fill
  in the Wi-Fi credentials. This matches the config deployed on the
  `bt-proxy` device in the ESPHome Device Builder (2026-12-23);
  sensors/telemetry will be added on a later flash.

## Flashing

First flash over USB:

```sh
cp secrets.yaml.example secrets.yaml  # then edit secrets.yaml
esphome run bt-proxy.yaml
```

or compile in the ESPHome dashboard / web.esphome.io. Subsequent
updates go over OTA.

After flashing, Home Assistant should discover the device as an
ESPHome node; once added, it acts as a Bluetooth proxy and BLE devices
in range start appearing for discovery by their integrations.

## Placement

Put the board within BLE range of the devices it should proxy, away
from routers and metal enclosures. One proxy covers one area; add more
proxies (rename via `esphome.name`) and Home Assistant
automatically connects through whichever hears a device best.
