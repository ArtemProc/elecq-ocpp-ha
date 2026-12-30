# Changelog – Elecq AU101 OCPP Integration

## v1.1.4 – Startup bootstrap fix
- Started the OCPP schedule poll loop as a Home Assistant background task so it no longer blocks startup until the setup timeout

## v1.1.3 – Remove unsupported telemetry sensors
- Removed current, voltage, frequency, temperature, and power-factor sensors because the AE104 firmware does not report those measurands
- Removed the corresponding tiles from the bundled dashboard
- Kept `Effective Limit`, power, energy, and the diagnostic `Meter Values` raw map

## v1.1.2 – Dashboard telemetry
- Added a Telemetry section to the bundled dashboard with effective limit, per-phase current, voltage, frequency, temperature, and power factor

## v1.1.1 – Telemetry correctness
- Fixed Kelvin temperature normalization
- Fixed fallback-location aggregation so readings from different probes are not mixed
- Kept the last accepted schedule visible through a disconnect
- Routed notification-driven schedule refreshes through the guarded poll loop

## v1.1.0 – Read-only telemetry
- Added read-only current, voltage, frequency, temperature, and power-factor sensors
- Added an `Effective Limit` sensor from the charger's composite schedule
- Added a diagnostic `Meter Values` sensor with every raw sampled value
- No control messages were added; the charger's Power Monitor remains in control

## v1.0.6 – Dependency fix
- Fixed config flow failing on current Home Assistant by updating `ocpp` to 2.1.0
- `ocpp` 0.16.0 imported `jsonschema._validators`, which newer jsonschema versions removed

## v1.0.5 – Branding
- Removed BashTheDog branding from the integration badge image

## v1.0.4 – Dashboard
- Added a ready-to-paste dashboard using only built-in Home Assistant cards
- Corrected the documented entity IDs
- Documentation now points to the Gitea repository

## v1.0.0 – Initial Release
- Full OCPP 2.0.1 WebSocket server embedded in Home Assistant
- Real-time charger status updates
- EV plugged-in detection
- Accurate charging state (`Charging`, `EVConnected`, `SuspendedEV`, `Idle`)
- Power & energy monitoring (instant + smoothed)
- Remote start/stop charging via OCPP commands
- Safe switch behavior (grey-out while awaiting charger)
- Session energy tracking
- Status, binary sensor, and switch entities created
- Fully local processing (no cloud)
- Added README, info.md, badges, and integration icons
