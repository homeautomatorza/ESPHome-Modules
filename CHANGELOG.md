# Changelog

## ESPHome 2026.12.0b2 beta update

2026-12-09

### Added

- `common/network/wifi.yaml` revision `2026.0.2` adds **Connected Channel** through `sensor.wifi_info.channel`, using ID `${device_internal_name}_wifi_connected_channel`.
- The diagnostic appears in the Wi-Fi Diagnostic web group and is disabled by default in Home Assistant. Enable the entity there when needed.

### Compatibility

- The development environment now uses ESPHome `2026.12.0b2`; its Python dependency consistency check passed.
- The updated Wi-Fi package selects `2026.12.0b2` as its supported revision baseline. Its earlier release notes retain the historical `2026.7.3` validation separately.
- Connected Channel updates with Wi-Fi connection state. `update_interval` is not supported under `channel` and has been omitted.
- Projects using this updated Wi-Fi package should use ESPHome `2026.12.0b2`. Compatibility of this addition with older releases has not been established.

### Validation

- Nine isolated board test configurations passed ESPHome `2026.12.0b2` schema validation with synthetic credentials: C3/C6/S3 Super Mini; C5/C6/S3/P4 FireBeetle 2; WT32-ETH01; and AI-Thinker ESP32-CAM. The Ethernet-only WT32 configuration does not include Wi-Fi diagnostics.
- Pascal confirmed Connected Channel working on an ESP32-C3 Super Mini, displaying channel 6, and signed off the addition for `2026.12.0b2` on 2026-12-09.
- These checks do not establish compatibility for every module or recipe. Other-board hardware tests and reconnection tests are not included in the sign-off. No new firmware was compiled or uploaded by Alfred for this publication.
