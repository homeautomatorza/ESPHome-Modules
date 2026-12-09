# Changelog

## Stored YAML recovery — ESPHome 2026.12.0b2

2026-12-09

### Added

- Shared settings revision `2026.0.1b` enables `store_yaml` for YAML recovery from a running device. It requires ESPHome `2026.12.0b2` and retains the framework's encrypted API.
- Public defaults are `include_secrets: false` and `allow_unencrypted: false`. Recovered secret files contain keys that need their values restored. Redaction regenerates YAML, so comments and formatting are not retained.

### Recovery and backups

- Download with `esphome recover-yaml --device <device-address> --output recovered-config`, supplying the running device's API key when requested. Keep that key in a separate protected backup: losing both the source files and API key prevents recovery through the encrypted API.
- `allow_unencrypted: true` permits a build without API encryption; it does not bypass encryption when an API key remains configured. Unencrypted API recovery is a deliberate lab policy that must be chosen beforehand, not a lost-key remedy for installed encrypted firmware.
- Do not combine secret-bearing YAML storage with an unencrypted API. Remote packages and non-YAML assets need separate backups or sources. Review recovered files before sharing them.
- With a device file that refers to another source tree by absolute path, recovered YAML may retain that reference. Adjust it before relying on a restore independent of the original tree.

### Validation

- Pascal successfully recovered YAML from a physical ESP32-C3 Super Mini and approved beta/dev use. Ten YAML files were recovered; all seven non-secret files matched their sources byte for byte.
- That physical test used private `include_secrets: true` settings. The published redacted profile passes C3 configuration and redaction checks with synthetic credentials; physical recovery of this profile and a rebuild from recovered files remain pending.
- No new firmware compilation, upload or device operation was performed by Alfred for this publication.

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
