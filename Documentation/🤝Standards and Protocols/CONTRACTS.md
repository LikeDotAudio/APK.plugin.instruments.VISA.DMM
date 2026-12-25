# Contracts: INSTRUMENT.DMM

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `DMM` |
| `folder` | `INSTRUMENT.DMM` |
| `roles` | inputs, metering |
| `about` | Digital multimeters. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `4_DMM`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 15 keys that map a model name to a BIM part.
- `groups[]`: `0_Bank_All` (station `Octo_Monitor_Station`, id `50.100.4.3`, over `devices` by `type`).

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`, `vocabulary`, `channels`, `domains`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| 34401A | 98 | 36 | 5 | 75 | 161 | 9 |

### `<Model>.qualified.json` (bench evidence)

Files: `34401A.qualified.json`. Keys: `model`, `family`, `compiled`, `source`, `units`, `commands`, `refused`, `grab_qualified`.
Written by `_komand/compile_grab.py`; the generator makes `GRAB` from it (`_komand/generate_device_apis.py:386`).

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 2000 | 15400 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| 34401A | 15401 | own table | 72 | 94 | 75 | 4 | 33 |
| 34410A | 15402 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| 34411A | 15403 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| 34420A | 15404 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| 34450A | 15405 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| 34460A | 15406 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| 34461A | 15407 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| 34465A | 15408 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| 34470A | 15409 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| 3458A | 15410 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| DM3058 | 15411 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| DM3068 | 15412 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| DMM6500 | 15413 | `34401A` | 72 | 94 | 74 | 4 | 33 |
| U1272A | 15414 | `34401A` | 72 | 94 | 74 | 4 | 33 |

The port is `15000 + 4 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=DMM`: the whole command surface.
- `GET /api/instrument/DMM/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/DMM/<Model>` and `/run/apk/instruments/DMM.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/DMM/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/DMM/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `DMM.cad.json`, `DMM.dxf`, `DMM.json`, `DMM.probe.json`, `DMM_N.json`.

- `DMM.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- `DMM_N.json`: the block that repeats for a bank (`ORCHESTRATOR.hunter.VISA/src/instruments/repeat.rs:34`).
- `.cad.json`, `.probe.json`, `.dxf`: the drawing, its probe points and the DXF export.
- Commands that the panel files name: `Do_System_Beeper`, `MEASure_Frequency`, `MEASure_Resistance`, `MEASure_Voltage_AC`, `MEASure_Voltage_DC`, `Read_IDN`, `Reset_Device`, `Set_Func`, `meter_reading`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.
At the time of this page it reports these files as different from BIM: `34401A/34401A.komand`, `gui/DMM.json`. A regeneration would replace them.

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check DMM`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 15. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `34401A` | `34401A.komand`, `34401A.qualified.json`, `34401A.scpi.json`, `SOURCES.md`, `commands_tree.md` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `bench`, `manual`, `model`, `optional`, `roots`, `unresolved`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: `domain`, `kind`, `limits`, `max`, `min`, `unit`, `values`.
- argument `kind` values: `bool`, `enum`, `integer`, `numeric`, `string`, `unknown`.
- `returns` keys: `count`, `fields`, `separator`, `type`, `unit`; `returns.type` values: `AARD`, `BOOL`, `CRD`, `ERROR`, `NR1`, `NR3`.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): none.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/DMM.cad.json` (429 lines)

- Widget `type`: `OcaBin` :3, `OcaTable` :12.
- Bus topics: `APK.audio/Gui/CaptureDrawing/DMM/groups` :170 (and 4 more under `APK.audio/Gui/CaptureDrawing/DMM/`); `APK.audio/System/CapturePoints/DMM/<serial>/<terminal>` :44 (and 8 more under `APK.audio/System/CapturePoints/DMM/`).

### `gui/DMM.json` (782 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `OcaSeparator` :705, `SelectorSwitch` :29, `_GuiAcquireLoop` :504, `_GuiActuator` :453, `_GuiSeek` :238, `_GuiTrendChart` :397, `_NeedleVUMeter` :92, `_TextInput` :760, `_Value` :179.
- `komand_type`: `do` :99, `nab` :77, `set` :78.
- `sub_path`: `DMM` :2.
- `command`: `Do_System_Beeper` :701, `MEASure_Frequency` :313, `MEASure_Resistance` :338, `MEASure_Voltage_AC` :272, `MEASure_Voltage_DC` :259, `Read_IDN` :717, `Reset_Device` :620, `Set_Func` :80, `meter_reading` :83.
- `readback`: `meter_reading` :83.
- `input_name`: `value` :47.
- Listen names: `MEASure_Frequency` :313, `MEASure_Resistance` :338, `MEASure_Voltage_AC` :272, `MEASure_Voltage_DC` :259, `meter_reading/function` :85, `meter_reading/value` :176.

### `gui/DMM.probe.json` (241 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27, `/api/poke` :62.
- Bus topics: `APK.audio/Gui/CapturePoints/DMM` :40; `APK.audio/System/CapturePoints/DMM/<serial>/<terminal>` :157 (and 8 more under `APK.audio/System/CapturePoints/DMM/`); `APK.audio/System/CapturePoints/Poke` :63; `APK.audio/System/CapturePoints/Sweep` :26.

### `gui/DMM_N.json` (330 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `_GuiActuator` :86, `_GuiBankBars` :290, `_GuiButtonToggle` :29, `_GuiLinkGang` :278, `_Value` :152.
- `komand_type`: `nab` :127.
- `sub_path`: `DMM` :2.
- `command`: `meter_reading` :130.
- Listen names: `meter_reading/function` :182, `meter_reading/value` :215.
- Placeholders: `${model}` :17, `${resource}` :17.
- Bus topics: `APK.audio/System/Protocols/visa/Device/DMM/+/+/Reading/meter_reading/function` :308 (and 1 more under `APK.audio/System/Protocols/visa/`).

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/DMM.json:80` | `AUDIO.komand/src/models.rs:31` |
| `converter` | `gui/DMM.json:82` | `AUDIO.komand/src/models.rs:35` |
| `enable` | `gui/DMM.json:77` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/DMM.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/DMM.json:81` | `AUDIO.komand/src/models.rs:33` |
| `komand_domain_from` | `gui/DMM.json:140` | `WEB.Frontend-Assets/SRC/FrontEnd/frameLayout/FieldComponent.jsx:222` |
| `komand_handler` | `gui/DMM.json:76` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_listen` | `gui/DMM.json:85` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/bind_readout.rs:57` |
| `komand_mode_from` | `gui/DMM.json:417` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/graphing/TrendChart/TrendChart.jsx:123` |
| `komand_nab_on_load` | `gui/DMM.json:501` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:112` |
| `komand_readout` | `gui/DMM.json:768` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:144` |
| `komand_type` | `gui/DMM.json:78` | `AUDIO.komand/src/models.rs:27` |
| `poke` | `gui/DMM.probe.json:61` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:168` |
| `readback` | `gui/DMM.json:83` | `AUDIO.komand/src/models.rs:50` |
| `refresh` | `gui/DMM.cad.json:160` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:196` |
| `source` | `gui/DMM.cad.json:161` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaSchematicRail.jsx:36` |
| `stream` | `gui/DMM.probe.json:63` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:409` |
| `sub_path` | `gui/DMM.json:79` | `AUDIO.komand/src/models.rs:29` |

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 1 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
