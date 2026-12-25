# Architecture — INSTRUMENT.DMM

← [Manual and Artifacts](INDEX.md)

15 models, 1 command tables, ports 15400 to 15414.

```
INSTRUMENT.DMM/
  thing.json          roles on the bench (authored)
  gui/                DMM.cad.json DMM.dxf DMM.json DMM.probe.json DMM_N.json
  <Model>/            <Model>.gui and <Model>.api.json ; with a table also .komand, .scpi.json, commands_tree.md, SOURCES.md
  Documentation/      wiki; SDK.md and SDK/ are generated
```

Models: 2000, 34401A, 34410A, 34411A, 34420A, 34450A, 34460A, 34461A, 34465A, 34470A, 3458A, DM3058, DM3068, DMM6500, U1272A.

## Flow

1. DATABASE.server.BIM holds one part for each model. Its panel generator writes the files here.
2. `_komand/generate_device_apis.py` writes each `api.json` from the model table, or from the donor `34401A`.
3. The images of NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the library.
4. The orchestrator stamps one panel for each discovered box and publishes it retained.
5. A press reaches KOMAND on the bus. KOMAND writes SCPI to the write topic of the box. The VISA plugin does the exchange.
6. KOMAND publishes the reply retained under `Reading/<command>`.

## SDK pages

`_komand/family_sdk_docs.py` writes `README.md`, `SDK.md` and one page for each model. The box connectors on each page come from the BIM part.
