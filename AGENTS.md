# nightScoutData

`AGENTS.md` is the authoritative project and agent-instruction document for this repository. `CLAUDE.md` is only a compatibility pointer.

## Project Overview

This repository contains a custom Home Assistant integration, `custom_components/nightscout`, that reads data from one or more Nightscout sites and exposes it as Home Assistant sensor entities. It also contains `nightscout_sensors.yaml`, a person-specific REST sensor configuration that the owner deploys separately into the Home Assistant configuration directory to track pod and CGM sensor change timestamps.

The integration is read-only monitoring software. It does not send commands to a pump, CGM, loop controller, or Nightscout uploader, and it must not be represented as medical advice or as a safe basis for automated insulin dosing.

- Repository: `https://github.com/rustytek/nightScoutData`
- Integration domain: `nightscout`
- Current integration version in `manifest.json`: `0.3.1`
- Python dependency installed by Home Assistant: `py_nightscout==1.3.3`
- Intended distribution: HACS custom repository
- Config entries: UI config flow only; one entry per Nightscout site URL

## Security, Privacy, and Medical-Safety Rules

These rules override convenience:

- **Never open `secrets.yaml`, `.env`, token exports, or any file that may contain credentials.** If a secret value is genuinely required, ask the user to provide only that specific value through an appropriate private channel. The user has previously had to rotate credentials after an unintended file read.
- **Do not expose secrets, tokens, exact Nightscout URLs, local host addresses, private network endpoints, or personal medical values in documentation, logs, commits, or reports.** The previous version of these documents contained private endpoint details; do not re-add them.
- Treat names and entities tied to a person's diabetes devices as sensitive medical context. Refer to "configured sites" or "tracked people" generically in public-facing documentation unless the user explicitly approves more detail for a private note.
- Do not include real glucose, insulin, carbohydrate, pod, sensor, or loop values in examples or test output.
- Document software behavior only. Never frame sensor values, pre-bolus timing, IOB, COB, basal rate, or automation examples as treatment recommendations.
- The integration only reads Nightscout APIs. Do not add write/delete operations against treatments, entries, device status, profile, or pump/loop control endpoints without explicit user approval and a separate safety review.

## Repository Layout

```text
custom_components/nightscout/
  __init__.py              Config-entry setup/unload, API construction, device registration
  config_flow.py           UI config flow and connection validation
  const.py                 Base sensor descriptions for glucose and age sensors
  coordinator.py           One-minute polling, raw API parsing, treatment summarization
  sensor.py                Sensor entity definitions and setup
  utils.py                 URL hashing for config-entry unique IDs
  manifest.json            Integration metadata and py_nightscout requirement
  strings.json             Config-flow strings
  translations/en.json     English translation strings (partly stale; see limitations)
hacs.json                  HACS metadata
nightscout_sensors.yaml    Owner-specific REST sensor YAML deployed outside this repo
README.md                  Human-facing overview and usage notes
AGENTS.md                  This file
CLAUDE.md                  Pointer to this file
```

Generated Python bytecode under `custom_components/nightscout/__pycache__/` is currently tracked in the repository. It is not source material: never edit it, do not use it to infer behavior, and do not treat it as intentional runtime code. Removing it is a repository-hygiene change that should be handled only when the user approves a non-documentation change.

## Integration Behavior and Data Flow

1. The user adds the integration through the Home Assistant UI with a Nightscout base URL and an optional API credential. The URL is hashed with SHA-256 to create the config-entry unique ID, so duplicate entries for the same exact URL are rejected.
2. `config_flow.py` validates the URL by requesting server status through `py_nightscout`. If the server reports `authDefaultRoles == "status-only"`, it also attempts to read SGV entries to confirm that the supplied credential can read data.
3. `__init__.py` creates a `py_nightscout.Api` using Home Assistant's shared aiohttp session, performs an initial server-status request, creates a `NightscoutDataUpdateCoordinator`, performs the first refresh, and forwards the entry to the sensor platform.
4. The coordinator polls approximately once per minute. It intentionally uses raw JSON for several endpoints because `py_nightscout` models do not match all Nightscout upload formats:
   - `/api/v1/entries/sgv.json?count=2` for glucose, delta, and direction.
   - `/api/v1/devicestatus.json?count=1` for loop/pump status.
   - `/api/v1/treatments.json` for sensor/cannula age queries and a rolling 24-hour treatment summary.
   - The server-status API through `py_nightscout` for server metadata.
5. `sensor.py` creates sensor entities from the coordinator data.

The raw-fetch helpers access private `py_nightscout` attributes (`api._session` and `api._api_kwargs`). This is deliberate in the current implementation but makes the integration fragile across `py_nightscout` upgrades.

### Glucose sensors

When enabled, the integration creates:

- Blood Sugar (`mg/dL`)
- Blood Sugar mmol/L (`mmol/L`, calculated as mg/dL divided by 18)
- Blood Sugar Delta (`mg/dL`)
- Blood Sugar Delta mmol/L (`mmol/L`)
- Blood Sugar Direction

If Nightscout omits `delta`, the coordinator derives it from the latest two SGV records when possible. Missing or malformed values become `None`; broad exception handlers log errors and generally leave sensors unknown rather than failing the whole update.

### Loop/pump status sensors

The devicestatus parser handles three upload shapes:

- Loop-style `loop.*` data.
- OpenAPS/Trio-style `openaps.*` data.
- Older AndroidAPS/Medtronic-style `pump.iob` data.

Implemented entities are:

- Insulin on Board, with a `calculated_at` attribute when available.
- Carbs on Board.
- Basal Rate, using the enacted temporary basal rate when present and selected extended pump fields as a fallback.
- Pump Battery.
- Insulin Remaining. Omnipod systems commonly report no exact reservoir value above 50 U, so unknown can be normal.
- Loop Last Run timestamp, with `failure_reason`, `suspended`, `bolusing`, and `uploader` attributes.

The parser is best-effort and schema-dependent. It does not validate that a value is clinically meaningful or current beyond exposing timestamps and stale-looking attributes.

### Treatment summary sensors

The coordinator requests up to 1000 treatment records created in the prior 24 hours and summarizes them. Implemented entities are:

- Last Bolus timestamp, with units as an attribute.
- Last Bolus Amount.
- Bolus Insulin Today, with attributes for manual bolus count, automatic bolus units, 24-hour record count, and event-type counts.
- Carbs Today.
- Last Carbs timestamp, with grams as an attribute.
- Last Meal Pre-bolus in minutes, with related bolus/carb attributes.

Treatment logic details:

- Any treatment with insulin greater than zero is treated as a bolus except event types listed in `_NOT_BOLUS_TYPES` (`Temp Basal`, `Basal`, `Profile Switch`, and `Suspend Pump`).
- A bolus is considered automatic when the treatment has `automatic: true` or event type `SMB`; automatic boluses are excluded from manual totals.
- "Today" is based on Home Assistant's local start of day, while the fetch window is the trailing 24 hours in UTC.
- Pre-bolus pairing uses the latest carb entry and the nearest manual bolus within plus or minus 90 minutes. Positive means the bolus preceded the carb entry; negative means it followed the carb entry; unknown means no manual bolus was paired.

### Sensor and cannula age sensors

The integration separately queries the most recent treatment whose event type is exactly:

- `Sensor Change` for Sensor Age.
- `Site Change` for Cannula Age.

Ages are reported in hours. These queries rely on Nightscout returning the requested treatment in the expected order and do not use the broader `Sensor Start` matching used by the REST YAML.

## REST YAML Configuration

`nightscout_sensors.yaml` is not loaded automatically by the custom integration. It is a separate Home Assistant `rest:` YAML fragment intended to be copied or included in the Home Assistant configuration, normally with:

```yaml
rest: !include nightscout_sensors.yaml
```

If the target configuration already has `rest:` entries, the entries must be merged rather than duplicating an incompatible top-level structure.

Current behavior:

- Defines two separate REST resources, one per configured Nightscout site.
- Each resource polls an endpoint stored in Home Assistant secrets once per hour (`scan_interval: 3600`). The file comments describe the endpoint as returning the last five treatments, but the exact query string is inside the secret URL and cannot be verified from this repository.
- Each resource derives two timestamp sensors:
  - last pod/site change from treatments with event type `Site Change`;
  - last CGM sensor start/change from treatments with event type `Sensor Start` or `Sensor Change`.
- The file is tailored to the owner's existing two-site setup and contains person-specific entity names, unique IDs, comments, and secret key names. Adapt all of these before reuse; do not publish the corresponding secret values.

Deployment and operational notes:

- Deploy the YAML to the Home Assistant configuration directory using the owner's established secure file-transfer method. Do not hard-code private network addresses in this repository.
- After deployment, reload REST entities from Home Assistant's YAML reload UI or restart Home Assistant.
- If these REST entities are disabled in Settings → Entities, downstream automations can silently stop firing and may produce no useful trace. Re-enable the entities, then reload REST entities. Prior operational notes mention a helper call named `ha_set_entity(enabled=True)` in the owner's environment; that helper is not defined in this repository, so use the standard entity-registry UI unless the helper is known to exist.
- Template sensors and automations elsewhere in the owner's Home Assistant configuration derive due dates and notifications from these entities, but those files are not part of this repository.

## Local Nightscout Migration State

Two local Nightscout add-on instances are installed and running on the owner's Home Assistant host as a planned replacement for cloud-hosted Nightscout uploads. Migration is **not complete**: uploaders were still using the cloud service when this state was documented. The local instances intentionally have different default authorization roles, so do not assume both require or reject the same credential.

High-level migration checklist, when the owner explicitly chooses to proceed:

1. Migrate uploaders/devices first and confirm data is flowing to the local Nightscout instances before changing Home Assistant.
2. Update the relevant Home Assistant secrets for treatment and analysis endpoints. Keep tokens out of this repository, use least-privilege credentials, and account for each local instance's authorization role.
3. Reload REST entities or restart Home Assistant.
4. Recreate each integration config entry in Settings → Integrations → Nightscout. There is no reconfigure flow, so changing the URL means deleting and re-adding the entry.
5. Reload or restart the integration after deploying integration code updates.
6. Review and update automation descriptions and any hard-coded references that still mention the prior cloud endpoints.

Do not perform this migration as a side effect of documentation or routine maintenance work.

## Setup and Deployment

### Custom integration

The intended owner workflow is HACS:

1. Push the desired integration changes to the repository's `main` branch (git operations are handled centrally in this workspace unless the user explicitly instructs otherwise).
2. Update/reinstall the HACS custom repository entry in Home Assistant.
3. Restart or reload Home Assistant as required by HACS.
4. Add or reload the Nightscout integration entry.

Manual copying may work structurally because the repository follows the `custom_components/<domain>` layout, but the documented owner workflow is HACS.

### Configuration

- Add the integration through the UI using a Nightscout base URL and optional API credential.
- The config flow stores `url`, optional `api_key`, and `site_name`.
- There is no implemented options flow or reconfigure step.
- The code checks `show_sgv` and `show_pump` entry-data flags with a default of `True`, but the current UI never sets those flags. In practice all implemented sensor groups are created.

## Limitations and Known Issues

- No automated tests, CI configuration, package metadata, lint configuration, or pinned Home Assistant version exist in this repository.
- Compatibility with current and future Home Assistant versions is not guaranteed. The code uses newer Home Assistant APIs, but `hacs.json` does not declare a minimum version.
- `translations/en.json` is partly stale: it refers to a nonexistent `server` field, a nonexistent `sensors` step, and an alarm sensor that is not implemented. `strings.json` more closely matches the actual config flow.
- The coordinator catches broad exceptions per endpoint. This improves partial availability but can hide systemic failures and leave entities unknown without making the whole coordinator update fail.
- Private `py_nightscout` attributes are used for raw API requests.
- Device registration is inconsistent: the service device registered in `__init__.py` uses the server URL in its identifier, while entity `device_info` uses the config-entry ID. This can produce imperfect or split device grouping in Home Assistant.
- Nightscout's treatment ordering is assumed for latest-treatment queries; no explicit sort parameter is sent.
- Treatment aggregation is approximate. It depends on uploader event types, timestamps, and annotations such as `automatic`; it is not a clinical record reconciliation system.
- The REST YAML is owner-specific rather than a generic reusable package.
- Tracked `__pycache__` bytecode is repository noise and can become stale relative to source files.
- There are no alerting entities, alarm logic, predictive calculations, dose calculations, or control actions in this repository.

## Verification Commands and Manual Checks

There is no test suite. For a cheap offline syntax check that does not execute imports or write bytecode, run from the repository root:

```bash
python3 - <<'PY'
from pathlib import Path
for path in Path("custom_components/nightscout").glob("*.py"):
    compile(path.read_text(encoding="utf-8"), str(path), "exec")
print("python syntax ok")
PY
```

JSON metadata can be syntax-checked with:

```bash
python3 -m json.tool custom_components/nightscout/manifest.json >/dev/null
python3 -m json.tool custom_components/nightscout/strings.json >/dev/null
python3 -m json.tool custom_components/nightscout/translations/en.json >/dev/null
python3 -m json.tool hacs.json >/dev/null
```

Manual verification in Home Assistant:

1. Install or reload the integration and confirm the config flow accepts a valid test Nightscout URL.
2. Confirm the expected glucose, loop/pump, treatment, sensor-age, and cannula-age entities appear.
3. Check Home Assistant logs for endpoint-specific errors.
4. Compare entity timestamps and unknown states against non-sensitive test data or the owner's private UI; never copy real medical values into notes or reports.
5. If changing the REST YAML, validate it in Home Assistant's YAML configuration check, reload REST entities, and confirm downstream entities recover.

## Agent Constraints

- Documentation-only tasks must not alter source code, YAML behavior, dependencies, or tracked bytecode.
- Do not commit, push, pull, rebase, reset, or modify git configuration unless the user explicitly instructs it; central parent-repository workflows normally handle git operations.
- Do not contact real Nightscout instances for routine verification. Live checks can expose credentials and personal medical data and should happen only at the user's explicit direction.
- Do not add medical advice, dosing logic, closed-loop control, or clinical interpretation.
- Preserve the read-only nature of the integration unless the user explicitly requests and reviews a design change.
- Do not reintroduce exact private endpoint values, addresses, token formats, or personally identifying medical context into `README.md`, `AGENTS.md`, or `CLAUDE.md`.
