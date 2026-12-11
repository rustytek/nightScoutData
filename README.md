# nightScoutData

Custom Home Assistant integration for reading Nightscout CGM, loop/pump, treatment, sensor-age, and cannula-age data into Home Assistant sensors. The repository also contains a separate REST YAML fragment used in the owner's Home Assistant configuration to derive pod and CGM sensor change timestamps.

This is read-only monitoring software. It does not control a pump, CGM, loop controller, or Nightscout uploader, and it is not medical advice.

## Capabilities

The `custom_components/nightscout` integration currently implements:

- A Home Assistant UI config flow using a Nightscout base URL and optional API credential.
- One config entry per Nightscout site URL; duplicate exact URLs are rejected through a URL hash.
- Polling approximately once per minute.
- Glucose sensors in mg/dL and mmol/L, delta in both units, and trend direction. If Nightscout omits delta, the integration calculates it from the latest two glucose entries when possible.
- Best-effort loop/pump status parsing for Loop-style, OpenAPS/Trio-style, and older AndroidAPS/Medtronic-style device-status uploads.
- Sensors for insulin on board, carbs on board, basal rate, pump battery, insulin remaining, and loop last-run timestamp.
- Rolling 24-hour treatment summary sensors for last manual bolus, last bolus amount, manual bolus insulin today, automatic bolus units as an attribute, carbs today, last carbs, and last meal pre-bolus timing.
- Sensor-age and cannula-age sensors derived from Nightscout `Sensor Change` and `Site Change` treatments.
- HACS-compatible repository layout (`hacs.json` plus `custom_components/nightscout`).

Treatment summaries depend on the uploading system's event types and annotations. In particular, automatic boluses are excluded from manual bolus totals when they are marked `automatic` or uploaded as `SMB`.

## Limitations

- No automated tests, CI, lint configuration, package metadata, or pinned supported Home Assistant version are present.
- There is no options flow and no reconfigure flow. Changing a Nightscout URL requires deleting and re-adding the integration entry.
- The code checks `show_sgv` and `show_pump` flags but the current UI never sets them, so the implemented sensor groups are effectively always enabled.
- API parsing is schema-dependent and best-effort. Missing or unexpected Nightscout fields generally produce unknown sensor states rather than a complete integration failure.
- Raw API requests use private internals of `py_nightscout`, so dependency upgrades may break the integration.
- `translations/en.json` contains stale references to fields and sensors that the current config flow does not implement.
- Device registration is inconsistent between the service device and sensor entities, so Home Assistant device grouping may be imperfect.
- The integration does not implement alarms, notifications, predictions, dose calculations, write operations, or control actions.
- `nightscout_sensors.yaml` is tailored to the owner's existing two-site setup rather than being a generic reusable configuration.
- Generated `__pycache__` bytecode files are currently tracked in the repository and may be stale; they are not source files.
- Nightscout data is sensitive medical data. This repository must not be used to expose credentials, private endpoint URLs, or real personal medical values.

## Requirements

- A Home Assistant installation capable of running custom integrations.
- HACS, for the documented installation workflow.
- A reachable Nightscout site and, when required by that site, a read-capable API credential.
- Home Assistant will install the integration dependency `py_nightscout==1.3.3` from `manifest.json`.

No exact compatible Home Assistant version is pinned or verified in this repository.

## Installation and Use

### Custom integration

The intended workflow is installation through HACS as a custom repository. After installing or updating through HACS, restart or reload Home Assistant as prompted, then add the **Nightscout** integration from Settings → Devices & Services.

The config flow asks for:

- the Nightscout base URL;
- an optional API credential.

Do not place tokens in documentation or commit them to this repository.

### REST YAML fragment

`nightscout_sensors.yaml` is separate from the custom integration and is not loaded automatically. It is intended to be included in the Home Assistant YAML configuration with:

```yaml
rest: !include nightscout_sensors.yaml
```

If the Home Assistant configuration already contains `rest:` entries, merge the entries appropriately instead of blindly duplicating top-level configuration.

The checked-in file is owner-specific. Before reusing it, adapt its resource secrets, display names, unique IDs, and comments. The corresponding Nightscout endpoint URLs belong in Home Assistant `secrets.yaml`, not in this repository.

After changing or deploying the YAML, run Home Assistant's YAML configuration check and reload REST entities. If the REST entities are disabled in the Home Assistant entity registry, downstream automations can silently stop firing; re-enable the entities and reload REST entities.

## Operational Notes

- The REST resources poll hourly. The custom integration polls approximately once per minute.
- Pod/CGM timestamp entities are only as accurate as the treatment records uploaded to Nightscout.
- Unknown states can be expected when a field is not uploaded, a Nightscout API returns an error, or an Omnipod reservoir value is not reported.
- Two local Nightscout add-on instances exist in the owner's environment as part of a planned migration away from cloud-hosted uploads, but migration is not represented as complete here. Do not perform that migration as a side effect of editing this repository.

## Development and Verification

There is no test suite. A cheap offline Python syntax check that does not execute Home Assistant imports or write bytecode is:

```bash
python3 - <<'PY'
from pathlib import Path
for path in Path("custom_components/nightscout").glob("*.py"):
    compile(path.read_text(encoding="utf-8"), str(path), "exec")
print("python syntax ok")
PY
```

JSON metadata can be checked with:

```bash
python3 -m json.tool custom_components/nightscout/manifest.json >/dev/null
python3 -m json.tool custom_components/nightscout/strings.json >/dev/null
python3 -m json.tool custom_components/nightscout/translations/en.json >/dev/null
python3 -m json.tool hacs.json >/dev/null
```

Meaningful verification currently requires a Home Assistant test or production instance and a controlled Nightscout test site. Do not copy real medical values or private endpoint details into test output, issues, documentation, or commit messages.

For implementation details, operational constraints, and agent-specific rules, see [`AGENTS.md`](./AGENTS.md).
