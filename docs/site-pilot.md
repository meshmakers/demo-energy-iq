# Site pilot (AB#11680): edge Modbus/SunSpec read path into its own tenant

A pilot site with a SolarEdge hybrid inverter, SolarEdge home battery, an import/export meter and an
IDM heat pump streams its values from the edge device `mm-octo-mesh-edge-0004` into a tenant of its
own and shows them on a MeshBoard - **read-only**. Feature AB#11680, Epic AB#10772.

**No site data in this repository or in Azure DevOps**: no address, owner, coordinates, serial numbers,
meter numbers, IP addresses or credentials. They live only on the edge device, in the tenant and in Vault.

## Content

| Path | What |
|---|---|
| `src/SiteEnergyCkModel` | `SiteEnergy-1.1.0` (1.1.0: `HeatPump.OutdoorTemp`, AB#11749), stripped-down CK model built on EnergyIQ shapes (README lists the deviations) |
| `src/blueprints/SiteEnergy.Pilot` | blueprint: model, archives and rollups (`seed-data/archives`), board + process diagram (`seed-data/ui`) |
| `data/site-pilot/rt-site-pilot.yaml` | site master data (Site, DistributionSystem, PhotovoltaicSystem, Inverter, BatteryStorage, GridConnection, HeatPump) - generic names only |
| `data/site-pilot/rt-site-pilot-dataflow.yaml` | edge deployment site, Modbus adapter, edge pipeline and mesh pipeline; placeholder `MODBUS_HOST` |
| `data/site-pilot/rt-site-pilot-simulation.yaml` | local verification only: a recorded ReadModbusRegister@2 reading (real site values) on the Mesh Adapter instead of the edge pipeline |

## Read path (ReadModbusRegister@2, octo-modbus-plug 3.5.118)

```
edge-0004: Modbus adapter (chart octo-modbus-plug 3.5.118, release r3.5.118)
  FromPolling@1 10 s -> ReadModbusRegister@2, profiles solaredge-inverter / solaredge-meter / solaredge-battery
  (function code 3 only, one TCP connection) -> BufferData@1 1 min -> ToPipelineDataEvent@1
tenant: Mesh Adapter
  W -> kW, grid sign, PV and house load -> CreateUpdateInfo
  -> SaveStreamDataInArchive@1 (Inverter, GridConnection, Site, PhotovoltaicSystem, BatteryStorage) -> ApplyChanges@1
```

The Adapter entity pins `ChartVersion` 3.5.118: ReadModbusRegister@2 and the SolarEdge profiles ship with
it. What the node does for this site (octo-plug-modbus `ReadModbusRegisterV2Node`, `ModbusDeviceReader`):

- **Port and unit id per device**: `port: 502` (as set on site; the profiles default to 1502), unit id 1
  from the profiles. Inverter, meter and battery share one TCP connection (SolarEdge accepts one client).
- **Scale factors are applied dynamically on the edge**: every SunSpec value is read in the same block read
  as its scale-factor register (`scaleFactorRegister` in the profile) and written as `value * 10^SF`. The
  Mesh Pipeline receives watts. 0x8000 ("not implemented") for a value or a scale factor and a NaN float
  become `null`; every derived value is `null` when one of its inputs is `null`.
- **Own paths per device**: inverter, meter and battery write to `$.inverter`, `$.meter` and `$.battery`,
  each with its own read time at `<targetPath>.timestamp` (`$.inverter.timestamp`, ...). The node
  validates the whole configuration before it contacts a device and refuses it when two devices write
  the same path, points or `timeStampPath` (`ModbusConfigurationResolver.ResolveDevices`: "target path
  '...' is also written by ...; set a different 'targetPath' per device"). A shared `$.timestamp` failed
  the edge pipeline c04 on prod-1 on 2026-12-24. The Mesh Pipeline stamps each entity with the read time
  of its device: Inverter and PhotovoltaicSystem with the inverter's, BatteryStorage with the battery's,
  GridConnection and the site house load with the meter's. A device that failed the poll writes no
  timestamp; `CreateUpdateInfo@1` then uses the time of the Mesh Pipeline run.
- `continueOnDeviceError: true`: a device that cannot be read (for example a battery block the inverter
  does not serve) is reported in `$.modbusDeviceStatus` and does not stop the others.
- Only function codes 3/4 are used; the pipeline has no write node (criterion 6).

### Register map

Protocol addresses (base 0, as in the profiles). The SolarEdge technical note and `mbpoll -r` count from 1:
add 1. Values measured on site on 2026-12-23 (no sun, battery discharging, site importing from the grid,
SE10K-RWB48 hybrid inverter, meter model 203 = three-phase wye; `C_SunSpec_ID` at 40000 reads "SunS"):

| Point (profile) | Register, scale factor | Measured raw | Scaled | Target |
|---|---|---|---|---|
| `I_AC_Power` (inverter) | 40083, SF 40084 | 14489, SF 0xFFFF = -1 | 1448.9 W | `Inverter.AcPower` |
| `I_DC_Power` (inverter) | 40100, SF 40101 | not measured | | `Inverter.DcPower`, PV power |
| `I_Status` (inverter) | 40107 | not measured | | `Inverter.OperatingState` |
| `M_SunSpec_DID` (meter) | 40188 | 203 | | (read for diagnosis only) |
| `M_AC_Power` (meter, total) | 40206, SF 40210 | -23575, SF -1 (phases 40207-40209: -8516 / -4771 / -10287) | -2357.5 W | `GridConnection.ActivePower`, house load |
| `B_Power` (battery) **unverified** | 0xE174 float32 | not measured | | battery charge/discharge, PV power |
| `B_StateOfEnergy` (battery) **unverified** | 0xE184 float32 | not measured | | `BatteryStorage.StateOfCharge` |
| `B_Status` (battery) **unverified** | 0xE186 uint32 | not measured | | (read for diagnosis only) |

The battery profile `solaredge-battery` 0.9.0 is built from community integrations, not from a SolarEdge
document: addresses, word order and the sign of `B_Power` are assumptions until AB#11686 confirms them.

### Sign convention

- SolarEdge meter `M_AC_Power`: **positive = export, negative = import** (measured: -2357.5 W while the site
  imported from the grid; the three phases add up to the total).
- SiteEnergy/EnergyIQ `GridConnection.ActivePower`: **positive = import, negative = export** (CK attribute
  description; the archive's computed columns `ImportPower`/`ExportPower` rely on it).
- So the Mesh Pipeline writes `ActivePower = -M_AC_Power / 1000` (the measured reading gives +2.3575 kW import).

### Hybrid inverter: AC power is not PV power

The SE10K-RWB48 is a hybrid inverter with a DC-coupled battery. `I_AC_Power` is the inverter's AC output:
PV + battery discharge - battery charge - conversion losses. At night it is battery discharge (the measured
1448.9 W came with no sun). The Mesh Pipeline therefore derives:

| Value | Formula | Depends on the battery register |
|---|---|---|
| `Inverter.AcPower` | `I_AC_Power / 1000` | no |
| `Site.HouseLoad` | `max(0, I_AC_Power - M_AC_Power) / 1000` = AC output + grid import - grid export | no |
| `PhotovoltaicSystem.TotalCurrentPower` | `max(0, I_DC_Power + B_Power) / 1000`, `null` without a battery value | **yes** |
| `BatteryStorage.ChargingPower` / `DischargingPower` | `max(0, B_Power)` / `max(0, -B_Power)`, in kW, each >= 0 as the board expects | **yes** |
| `BatteryStorage.StateOfCharge` | `B_StateOfEnergy` (%) | **yes** |

The house load holds in every flow direction because the AC output already contains the battery: exporting
(AC 5 kW, export 2 kW: 3 kW), charging from PV (PV 6, charge 2, AC about 4, export 1: 3 kW), charging from
the grid (AC negative, -2 kW, import 3 kW: 1 kW). It equals PV + battery discharge - charge + grid import up to
the inverter's conversion losses, and it uses only measured inverter and meter registers.

**Assumptions until the on-site checks below confirm them**: `I_DC_Power` is the DC power into the
inverter stage, PV plus battery (community integrations of SolarEdge hybrids use PV = `I_DC_Power` +
`B_Power`); `B_Power` is positive while charging. If the battery block cannot be read, PV and the battery
values stay `null` (the entity keeps its last `StateOfCharge`), the AC power, grid power and house load
are still written.

## On-site checks before the adapter is deployed

1. SetApp: Modbus TCP enabled, port **502**, device id **1** (both confirmed 2026-12-23); a fixed address for
   the inverter (DHCP reservation) that edge-0004 reaches.
2. No other Modbus TCP client polls the inverter at the same time (SolarEdge accepts one connection).
3. From edge-0004 (`sudo apt install mbpoll`; `-r` counts from 1):
   ```bash
   mbpoll -a 1 -p 502 -t 4:hex -r 40001 -c 2 -1 <inverter-address>   # 0x5375 0x6E53 = "SunS"   (done)
   mbpoll -a 1 -p 502 -t 4 -r 40084 -c 2 -1 <inverter-address>       # AC power, scale factor  (done)
   mbpoll -a 1 -p 502 -t 4 -r 40189 -c 1 -1 <inverter-address>       # meter model id: 203     (done)
   mbpoll -a 1 -p 502 -t 4 -r 40207 -c 5 -1 <inverter-address>       # meter power, phases, SF (done)
   mbpoll -a 1 -p 502 -t 4 -r 40101 -c 2 -1 <inverter-address>       # DC power, scale factor
   mbpoll -a 1 -p 502 -t 4:float -B -r 57717 -c 1 -1 <inverter-address>  # B_Power (0xE174 + 1); word order: try with and without -B
   mbpoll -a 1 -p 502 -t 4:float -B -r 57733 -c 1 -1 <inverter-address>  # B_StateOfEnergy (0xE184 + 1), 0-100 expected
   ```
4. Battery and DC semantics (verifies the unverified profile and the PV formula together):
   - at night with the battery discharging, `I_DC_Power` + `B_Power` is close to 0 (PV = 0) and `B_Power` is
     negative, about `I_AC_Power` / efficiency;
   - in daylight with the battery idle (full or empty), `I_DC_Power` matches the PV power on the SolarEdge
     display and `B_Power` is about 0;
   - while the battery charges, `B_Power` is positive and the state of energy matches the SolarEdge app.
   Record the result on AB#11686; if a sign or the word order is wrong, the profile is fixed there.

## Local verification (lane stack)

The lane stack needs `platformServices` (it installs `System.UI`, which the board and the blueprint
need) and the Mesh Adapter serving the tenant (devstack `meshAdapter` with `tenantId=sitepilot`).

```bash
octo-ckc -c Compile -p src/SiteEnergyCkModel/ConstructionKit -o <out>
octo-cli -c Create -tid sitepilot                      # lane: --scratch, client-credentials admin
octo-cli -c EnableCommunication
octo-cli -c EnableStreamData
# SiteEnergy's dependencies first: ImportCk resolves them only against models the tenant has
octo-cli -c ImportFromCatalog -cn PublicGitHubCatalog -m "Basic-2.9.0,Basic.Energy-1.10.0" -w
octo-cli -c ImportCk -f <out>/ck-siteenergy.yaml -w
```

Then the content, either way:

- **With a user login** (`octo-cli -c LogIn -i`): `ImportRt -w` of
  `src/blueprints/SiteEnergy.Pilot/seed-data/archives/rt-archives-siteenergy.yaml`, `ActivateArchive -id` for
  each archive (raw first), `ImportRt -w` of `data/site-pilot/rt-site-pilot.yaml`,
  `rt-site-pilot-dataflow.yaml`, `rt-site-pilot-simulation.yaml` and
  `src/blueprints/SiteEnergy.Pilot/seed-data/ui/rt-meshboard-siteenergy.yaml`.
- **With client credentials only** (the devstack login of a lane): `ImportRt` refuses a token without a
  user (`CALLER_IDENTITY_REQUIRED`), `InstallBlueprint` does not. Copy `src/blueprints/SiteEnergy.Pilot` to
  `<lane>/.octo/local-blueprint-catalog/blueprints/v1/SiteEnergy.Pilot/1.0.0` and, for the three
  `data/site-pilot` files, a throw-away blueprint in the lane catalog only (never published) that lists them
  as `seedDataPaths`; publish the model with
  `octo-ckc -c Publish -f <out>/ck-siteenergy.yaml -lcr <lane>/.octo/local-catalog`, then
  `RefreshBlueprintCatalogs` and `InstallBlueprint -b SiteEnergy.Pilot-1.0.0` (activates the 15 archives)
  and the throw-away blueprint. (`octo-bpm publish` has no per-call catalog path; it writes the shared
  local catalog, so copy instead.)

Deploy the two Mesh Adapter pipelines. `DeployDataFlow -id 6b11680a0000000000000c03` refuses while the
edge adapter (`6b11680a0000000000000c02`) has no connection, which is always the case locally, so deploy
them one by one with the definition extracted to a file:

```bash
octo-cli -c DeployPipeline -aid 670000000000000000000002 -pid 6b11680a0000000000000c05 -f <mesh pipeline>.yaml
octo-cli -c DeployPipeline -aid 670000000000000000000002 -pid 6b11680a0000000000000c06 -f <simulation>.yaml
```

Expected with the recorded reading (the real site on 2026-12-23: `I_AC_Power` 1448.9 W, `M_AC_Power`
-2357.5 W; assumed, not measured: `I_DC_Power` 1490 W, `B_Power` -1490 W, `B_StateOfEnergy` 62 %, `I_Status` 4):
`Inverter.AcPower` 1.4489 kW, `DcPower` 1.49 kW, `OperatingState` 4, `GridConnection.ActivePower` +2.3575 kW
(import), `PhotovoltaicSystem.TotalCurrentPower` 0, `BatteryStorage.DischargingPower` 1.49 kW,
`ChargingPower` 0, `StateOfCharge` 62, `Site.HouseLoad` 3.8064 kW - in the entities (GraphQL `runtime`) and
in the newest row of each raw archive (`streamData.transientStreamDataQuery.simple` on `…b001`-`…b005`; the
board queries `…d301`-`…d303` read the same archives).

Verified on the lane stack on 2026-12-23: entities and archives return exactly these values (archive
`GridConnection`: `ImportPower` 2.3575, `ExportPower` 0). With the battery values left out of the
recorded reading, `TotalCurrentPower`, `ChargingPower` and `DischargingPower` became `null` and AC power,
grid power and house load stayed as above. Two Mesh Adapter limits shaped the simulation pipeline (comment
in `rt-site-pilot-simulation.yaml`): FromPolling@1 `input` cannot be set in YAML, and BufferData@1 fails
when it flushes on the Mesh Adapter. The edge pipeline is not affected: the Modbus plug registers the plain
`IEtlContext` that BufferData@1 flushes with. The edge half itself (ReadModbusRegister@2 against the
device) can only run on edge-0004; the decoding and scale-factor handling of the SolarEdge profiles is
covered by the octo-plug-modbus tests (`ReadModbusRegisterV2SolarEdgePointTests`).

## Heat pump and energy counters (AB#11749, phase 2)

Status: on branch `gerald/AB#11749_pilot-heatpump-counters` (contains the AB#11680 branch; one PR for both
Features), verified on the lane stack on 2026-12-25 (below) and running on prod-1 `site-pilot-01` since 2026-12-27
(runbook below, "Execution on prod-1"). The repository files equal the deployed definitions of c04, c05, c07, c08
and the board, with the host placeholders. The plug part is released: octo-plug-modbus r3.5.124 first shipped the
profile `idm-navigator-2`; the pilot runs r3.5.126 (image `octo-communication-plug-modbus:3.5.126.0`, chart
`octo-modbus-plug` 3.5.126), which the Adapter entity c02 in `rt-site-pilot-dataflow.yaml` pins (see "Upgrade path
of the edge plug").

| Part | What |
|---|---|
| Model | `SiteEnergy-1.1.0`, additive: `HeatPump.OutdoorTemp`. Counters use the existing `Inverter.EnergyProduced`, `GridConnection.ImportedEnergy` / `ExportedEnergy` (kWh) |
| Edge c04 | also reads `I_AC_Energy_WH` (inverter, acc32, SF 40095) and `M_Exported` / `M_Imported` (meter, acc32, SF 40242); the plug writes Wh and nulls the SunSpec acc32 0 ("not accumulated") |
| Edge c07 (new) | IDM Navigator 2.0, profile `idm-navigator-2` (octo-plug-modbus, AB#11749 phase 1): input registers only (function code 4), `maxGap: 0`, every 30 s, buffered 1 min; own pipeline, so the IDM never delays the 10 s SolarEdge poll; placeholder `IDM_HOST` |
| Mesh c05 | plausibility filter, counters Wh -> kWh, archives `…b007` (inverter counter) and `…b008` (grid counters) next to `…b001`-`…b005` |
| Mesh c08 (new) | plausibility filter, IDM mode bit field -> `HeatPumpOperatingMode`, `HeatPump` (`…a06`) -> archive `…b006` |
| Archives | new raw archives `…b006` (HeatPump), `…b007` (Inverter `EnergyProduced`), `…b008` (GridConnection `ImportedEnergy`, `ExportedEnergy`); `…b001`-`…b005` keep their columns: an archive stores only its own columns of a row |
| Board | heat pump tile `…d415` (newest row of `…b006`: outdoor, flow, return, hot water, operating mode with German labels, electrical power), counter tables `…d416` (grid) and `…d417` (inverter), queries `…d318`-`…d320`, selector `waermepumpe` in `…d001` |
| Simulation | `…c06` sends counters too; `…c0a` a sentinel reading; `…c09` an IDM reading (invented values, local only) |

**Sentinel filter.** No device sentinel reaches an archive. The plug nulls the SunSpec "not implemented" values of the
inverter and meter profiles (0x8000, acc32 0, NaN), but not the float -3.4e38 (-FLT_MAX) the unverified battery profile
returned once for `B_StateOfEnergy` (2026-12-24 18:00Z), nor out-of-range values. Both mesh pipelines pass every float
value and every counter through one script (`ExecuteCSharp@1`, "plausible ..."): outside `[min, max]`, NaN or infinite
-> `null`, else `value * factor`. Ranges: battery power ±100 kW, state of energy 0-100 %, counters 1 Wh-10^12 Wh,
outdoor -60..70 °C, flow/return/hot water -30..120 °C, electrical power 0-100 kW.

**IDM operating mode.** Register 1090 is a bit field (0 off, 1 heating, 2 cooling, 4 hot water, 8 defrosting;
assumption of the profile). Mapped to `HeatPumpOperatingMode`: 0 -> Off (0), defrosting -> Defrost (6), hot water ->
DomesticHotWater (5), cooling -> ActiveCooling (3), heating -> Heating (2), in this priority; other values -> `null`.

**Read-only (criterion 2).** c07 has one `ReadModbusRegister@2` node with the input-register profile; the data flow
has no Modbus write node. Never write an IDM register, also not for tests.

### Lane verification (2026-12-25)

Lane stack `ab11749-pilot-heatpump`, tenant `hppilot` (user login; the devstack login step failed, AB#11764, so the
octo-cli contexts were registered by hand and logged in with the lane admin). `InstallBlueprint -b
SiteEnergy.Pilot-1.1.0` from the lane catalogs installed SiteEnergy 1.1.0 and activated every archive (`…b001`-`…b008`
`ACTIVATED`); `ImportRt` of the three `data/site-pilot` files; `DeployPipeline` of c05, c08 and the local simulations
c06, c09 (and c0a in place of c06) on the Mesh Adapter.

| Check | Result |
|---|---|
| Entities with c06 + c09 | `Inverter` AcPower 1.4489, DcPower 1.49, EnergyProduced 23456.789; `GridConnection` ActivePower 2.3575, ImportedEnergy 9876.543, ExportedEnergy 12345.678; `BatteryStorage` 62 / 0 / 1.49; `Site.HouseLoad` 3.8064; `HeatPump` OutdoorTemp 2.5, SupplyTemp 35.2, ReturnTemp 30.1, DomesticHotWaterTemp 48, OperatingMode DomesticHotWater, PowerConsumption 1.1 - as expected in `rt-site-pilot-simulation.yaml` |
| Archives | rows every 10 s in `…b001`, `…b002`, `…b004`, `…b005`, `…b007`, `…b008` and every 30 s in `…b006`, with the entity values |
| Sentinel reading (c0a) | `…b004` StateOfCharge, ChargingPower, DischargingPower, `…b005` TotalCurrentPower and `…b007` EnergyProduced `null`; no -3.4e38 and no 0 counter in any archive; AC power, grid power, house load and the meter counters unchanged. The entity attributes are set to `null` as well (they do not keep the last value) |
| Two archives of one CK type | `…b001` and `…b007` (Inverter) and `…b002` and `…b008` (GridConnection) each get one row per run with the same timestamp, each with only its own columns; no ERROR in the Mesh Adapter, asset repository or communication controller log after the pipelines were deployed |
| IDM operating mode | the plug writes a `u16` point as a JSON number (octo-plug-modbus `ReadModbusRegisterV2IdmPointTests` parses every point of the real node's output as a number); c08 maps an integer and a double alike: 5 -> DomesticHotWater, 9.0 -> Defrost, 1 -> Heating, 0 -> Off, 16 -> `null` |

Not verifiable locally: the read of the real controller through edge-0004 (c07 needs the device; its read-only
configuration is covered by the plug tests) and the board in a browser.

## prod-1 runbook, phase 2 (AB#11749; each step only after Gerald's go naming the step and prod-1)

Executed by Odysseus with the pre-write impact list (agent-operating-rules §5.9), in this order, on the tenant of
phase 1 (`site-pilot-01`). Every `ImportRt` follows the tenant-line check of the phase-1 runbook (`Default Tenant:
site-pilot-01`). Rendered files (hosts filled in) live only in the scratchpad, never in the repository. Host of the
heat pump: placeholder `IDM_HOST`, filled in on the rendered file like `MODBUS_HOST`.

1. **Plug release** - done: octo-plug-modbus PR #12 (merge 604aea30), release r3.5.124, image
   `meshmakers/octo-communication-plug-modbus:3.5.124.0` (amd64 + arm64), chart `octo-modbus-plug` 3.5.124.
   Writes nothing in the tenant.
2. **Model** - `SiteEnergy-1.1.0` (additive: `HeatPump.OutdoorTemp`). User login.
   ```bash
   octo-ckc -c Compile -p src/SiteEnergyCkModel/ConstructionKit -o <out> -lce false
   octo-cli -c ImportCk -f <out>/ck-siteenergy.yaml -w
   octo-cli -c LibraryStatus                       # SiteEnergy 1.1.0 installed
   ```
   Impact: the CK model SiteEnergy 1.0.0 of the tenant becomes 1.1.0; one new attribute, no attribute removed or
   changed, no entity touched; the running c04/c05 keep working. Rollback: none needed (additive); the old pipelines do
   not use the attribute. Do not downgrade the model.
3. **Archives** - InsertOnly import of a **reduced file** (header + entities `…b006`, `…b007`, `…b008` of
   `seed-data/archives/rt-archives-siteenergy.yaml`; never the whole file, `…b001`-`…b005` and the rollups exist and
   are active), then activate:
   ```bash
   octo-cli -c ImportRt -f <scratch>/archives-ab11749.yaml -w            # tenant line: site-pilot-01
   octo-cli -c ActivateArchive -id 6b11680a000000000000b006              # then b007, b008
   ```
   Impact: 3 new RawArchive entities and 3 new CrateDB tables of the tenant; nothing existing is changed (InsertOnly
   refuses an existing rtId). Rollback: `DisableArchive -id …b006` (b007, b008); the data stays.
4. **Edge adapter** - chart version, then redeploy (helm upgrade on edge-0004). **No Replace of the c02 file**: it
   would also rewrite the adapter's other attributes.
   ```bash
   octo-cli -c GetAdapter -id 6b11680a0000000000000c02          # note ChartVersion (3.5.118) for the rollback
   octo-cli -c UpdateWorkloadChartVersion -id 6b11680a0000000000000c02 -cv 3.5.126   # not 3.5.124/3.5.125, see below
   octo-cli -c DeployWorkload -id 6b11680a0000000000000c02       # wait for Online
   ```
   Impact: `ChartVersion` of c02 (3.5.118 or 3.5.124 -> 3.5.126); the helm release of the Modbus adapter on edge-0004 is upgraded
   and the adapter restarts (the SolarEdge read pauses for the restart). Rollback: `UpdateWorkloadChartVersion -cv
   3.5.118` and `DeployWorkload` again.
5. **Pipelines** - a **reduced file** (header and dependencies of the rendered `rt-site-pilot-dataflow.yaml`, entities
   c04, c05, c07, c08 only; `MODBUS_HOST` and `IDM_HOST` filled in). c04/c05 exist and are replaced, c07/c08 are new;
   a Replace import inserts the new ones and overwrites the existing ones:
   ```bash
   octo-cli -c GetAdapter -id 6b11680a0000000000000c02      # keep c04 (secrets masked) for the rollback
   octo-cli -c GetAdapter -id 670000000000000000000002      # keep c05 for the rollback
   octo-cli -c ImportRt -f <scratch>/dataflow-ab11749.yaml -r -w      # tenant line: site-pilot-01
   octo-cli -c DeployDataFlow -id 6b11680a0000000000000c03
   octo-cli -c GetLatestPipelineExecution -id 6b11680a0000000000000c07   # edge, IDM, every 30 s
   octo-cli -c GetLatestPipelineExecution -id 6b11680a0000000000000c08   # mesh, IDM
   ```
   Impact: the definitions of c04 (edge: three counter points more) and c05 (mesh: plausibility filter, counters,
   `…b007`/`…b008`) are overwritten; c07 (edge, IDM, read-only, function code 4 only) and c08 (mesh, IDM -> HeatPump
   `…a06`, `…b006`) are added; the data flow is redeployed (edge and central Mesh Adapter). The DeploymentSite, the
   adapters and the data flow entity are not in the file and stay. Rollback: Replace c04/c05 with the definitions of
   the AB#11680 head (`git show 2309abf:data/site-pilot/rt-site-pilot-dataflow.yaml`, rendered), c07/c08 with
   `System/Enabled: false`, `DeployDataFlow` again.
6. **Board** - the board file with **Replace** (it holds only board entities):
   ```bash
   octo-cli -c ImportRt -f src/blueprints/SiteEnergy.Pilot/seed-data/ui/rt-meshboard-siteenergy.yaml -r -w
   ```
   Impact: dashboard `…d001` is overwritten (selector `waermepumpe`); the heat pump tile `…d415`, counter tables
   `…d416`/`…d417` and queries `…d318`-`…d320` are added; the other board entities are rewritten with unchanged content.
   Rollback: Replace with the board file of the AB#11680 head (`git show 2309abf:<path>`); the six new entities stay
   and can be deleted by rtId.

Then Ariadne checks criteria 3-5 on the tenant (entities, `…b006`-`…b008`, board) and the counters against the
SolarEdge display. Never import `rt-site-pilot-simulation.yaml` (c06, c09, c0a) on prod-1.

### Execution on prod-1

- 2026-12-25: steps 2, 3 and 6 done; step 4 not needed (c02 already ran chart 3.5.124). Step 5 was rolled back for
  c04, c07 and c08 (c04 back on the AB#11680 definition, c07/c08 `Enabled: false`): with chart 3.5.124 the two buffered
  edge pipelines c04 and c07 shared one edge buffer, so only the last registered pipeline was flushed and its payloads
  reached the wrong mesh pipeline (AB#11771). The heat pump read was paused.
- 2026-12-27: step 4 with chart 3.5.126 (`UpdateWorkloadChartVersion -cv 3.5.126`, `DeployWorkload`), then step 5
  forward with the reduced file (c04, c05, c07, c08; c07/c08 `Enabled: true`) and `DeployDataFlow` of c03. Since then
  all eight raw archives get rows (10 s, `…b006` 30 s).
- The all-null rows of 2026-12-25 (wrongly routed payloads) remain in the archives; they are not deleted.

### Upgrade path of the edge plug

Use **octo-modbus-plug 3.5.126** (release r3.5.126, image `octo-communication-plug-modbus:3.5.126.0`, multi-arch)
for any adapter that runs more than one buffered edge pipeline (here c04 and c07):

- 3.5.124 ships `idm-navigator-2`, but its edge adapter keeps one shared buffer for all pipelines (AB#11771): with
  c04 and c07 on the same adapter data is lost or reaches the wrong pipeline. Use it only with a single buffered
  edge pipeline.
- **Never use 3.5.125**: its images restored floating 0.1.* SDK packages instead of the pinned release versions
  (AB#11781), so they lack the AB#11771 fix although the chart says otherwise.
- 3.5.126 contains the per-pipeline edge buffer (AB#11771) and builds its images with the pinned SDK versions
  (AB#11781).

Upgrade an existing adapter like runbook step 4 (`UpdateWorkloadChartVersion -cv 3.5.126`, `DeployWorkload`, wait
for `Online`); the SolarEdge read pauses for the restart (about 45 s on 2026-12-27). Rollback: the previous chart
version and `DeployWorkload` again; with 3.5.124 disable c07 first.

### Known limitations

- **The edge buffer is lost on a pod restart** (AB#11795; persistent buffer: Feature AB#11801). The store-and-forward
  buffer of the plug and the edge Mesh Adapter lives in the pod, not on a persistent volume. A restart or redeploy of
  the adapter (chart upgrade, edge reboot) drops the values buffered but not yet forwarded; the archives get a gap
  for that time. Plan chart upgrades and redeploys accordingly.
- **`Enabled: false` may not stick on the edge** (AB#11775). A pipeline set to `System/Enabled: false` can keep
  running on the edge adapter after `DeployDataFlow` and a reconnect. After disabling an edge pipeline (for example
  c07 in a rollback) check with `GetLatestPipelineExecution` that it no longer runs; if it still runs, the rollback is
  not complete: stop and report it (AB#11775).
- **Column "Zeit" stays empty in the last-value tables** (`…d412`-`…d417`; platform Bug AB#11807, Studio). The
  MeshBoard table widget does not take the timestamp of a stream-data row, so the time of the newest value is not
  shown. Not worked around in the board; it shows once AB#11807 is fixed.
- **Electrical power of the heat pump (`PowerConsumption`) may not be a measurement.** On prod-1 it read a constant
  2.50 kW in reads about 10 minutes apart while the pump was heating (Ariadne, 2026-12-27). It comes from IDM input
  register 4122 (`electricalPower` of profile `idm-navigator-2` 0.9.0), whose meaning ("current electrical power
  draw") is an assumption from a community integration, not from an IDM document for Navigator 2.0. A value that does
  not move suggests a nominal or estimated value of the controller (for example when no electricity meter is wired to
  the Navigator); confirm on site against the Navigator display or a meter before the value is used. The plug and the
  pipelines stay unchanged until then.

## Board "Energie Pilotstandort" (criteria 4 and 5)

`src/blueprints/SiteEnergy.Pilot/seed-data/ui/rt-meshboard-siteenergy.yaml`, dashboard
`6b11680a000000000000d001`, built on the EnergyIQ.Base "Energiebilanz" pattern (kWh tiles from Integral queries,
formula KPIs and gauges over the board variables they publish). The board time filter is the **chosen range**
(default: last 7 days); **Tag** in the toolbar gives today.

| Widget (rtId) | What | Source |
|---|---|---|
| Energiefluss live (`…d401`) | live power of grid, PV, battery and the house load (`Site.HouseLoad`) on diagram `…d101`: no wallbox or appliance nodes, grey base lines always visible, coloured flow arrows above 0.05 kW | runtime queries `…d201`-`…d204` |
| Berechnung (`…d411`) | markdown: house-load formula, integration method, windows, limits | static |
| Letzter Wert Netz / Wechselrichter / Batterie (`…d412`-`…d414`) | time and value of the newest archive row per device, no time filter | `…d315`-`…d317` on `…b002`, `…b001`, `…b004` |
| PV-Erzeugung, Netzbezug, Einspeisung, Batterie geladen, Batterie entladen (`…d421`-`…d425`) | kWh in the chosen range | Integral queries `…d304`-`…d308` on the raw archives |
| Hausverbrauch (`…d426`) | PV + Netzbezug + Batterie entladen − Einspeisung − Batterie geladen | formula over the tiles' variables |
| Autarkie (`…d427`) | 1 − Netzbezug / Hausverbrauch in %, clamped 0-100, `–` without consumption | formula gauge |
| Tagesbilanz (`…d428`) | per completed local day: the five energies, Hausverbrauch and Autarkie (line, right axis) | `…d309`-`…d311` on the daily rollups `…b110`-`…b112`, formula series |
| Bezugsspitze je Tag / je Monat (`…d429`, `…d430`) | highest 15-minute average grid import per completed local day / calendar month | `…d312` on `…b107`, `…d313` on `…b108` (all months, no time filter) |
| Höchste 15-min-Bezugsspitzen im Zeitraum (`…d431`) | the five highest 15-minute averages of the chosen range with start and end time | `…d314` on `…b106`, sorted by `ImportAvg15m` |
| Netzleistung, PV-Leistung, Hausverbrauch (`…d402`-`…d404`) | line charts, resolution-aware over the 5-minute rollups | `…d301`-`…d303` |

**Layout** (12 columns, row height 50 px, gap 8 px). A table needs about 250 px for toolbar, header, one row and pager:
the one-row tables `…d412`-`…d417` (`pageSize` 1) have `RowSpan` 5 (282 px); with `RowSpan` 3 (166 px) no row is
visible, with 4 (224 px) the row is cut (measured by Ariadne at 1440 and 1920 px, 2026-12-27). The five-row table
`…d431` has `RowSpan` 8. Rows: `…d401` 1, `…d411`/`…d412` 10, `…d413`/`…d414` 15, KPI tiles 20 and 23, `…d427`/`…d428`
26, `…d429`/`…d430` 32, `…d431` 38, `…d402`/`…d403` 46, `…d404` 52, `…d415` 58, `…d416`/`…d417` 63.

**Operating mode labels.** The table cell of `…d415` receives the enum value name of `HeatPumpOperatingMode`
(`Heating`), not its key, and `valueLabels` look up the cell text. The column therefore maps the names (`Off`,
`Standby`, `Heating`, `ActiveCooling`, `PassiveCooling`, `DomesticHotWater`, `Defrost`, `Fault`) to the German labels
and keeps the keys `0`-`7` for a numeric value.

**House load.** The energy widgets use the criterion-4 formula PV + grid import + battery discharge − grid export −
battery charge. The line chart "Hausverbrauch" shows `Site.HouseLoad` of the mesh pipeline, inverter AC power + grid
import − grid export; it has no battery register in it and differs from the formula only by the inverter's conversion
losses (mean −0.04 kW over 685 rows on 2026-12-24, Ariadne).

**Integration method.** Energies are integrated from the stored power values (10 s cadence); the device energy
counters are not read (they come with AB#11749). Every integral is time-weighted with the last observation carried
forward: each power value counts until the next row arrives.

- kWh tiles: `AggregationSdQuery` with `AggregationType` 7 (Integral) over the board window on the raw archive; the
  result `<column>_integral` is kW × h = kWh.
- Daily balance: `RollupArchive` with `CkRollupFunction` 5 (TimeWeightedAvg), `BucketAlignment` 1 (CalendarDay) in
  `Europe/Vienna`; it stores `<column>_twavg_integral` (kW × ms) and `<column>_twavg_duration` (covered ms) per local
  day (23, 24 or 25 hours). The bar chart scales the integral by `1/3 600 000` to kWh (`valueScale`). A day appears
  after local midnight plus `WatermarkLagMs` (15 minutes); the running day is in the tiles (filter "Tag").
- A gap in the data (edge offline) is bridged with the last value before it, as everywhere in the stream-data
  Integral; the gap is visible in the line charts and in "Letzter Wert".

**Peaks.** `…b106` (`SiteEnergyGridImportRollup15m`) integrates `ImportPower` per quarter hour (TimeWeightedAvg,
FixedSize 900 000 ms); its rollup-internal computed column `ImportAvg15m` = integral / covered duration is the
15-minute average grid import in kW. `…b107` (`SiteEnergyGridImportPeakRollup1d`, CalendarDay) and `…b108`
(`SiteEnergyGridImportPeakRollup1mo`, CalendarMonth), both chained on `…b106` in `Europe/Vienna`, store its `Max`
(`importavg15m_max`). The rollup functions have no "time of the maximum", so the bars show the value; the time of a
peak is in the table `…d431` (filter "Tag" = daily peak with time, "Monat" = monthly peak with time).

**New archives.** `…b106`, `…b107`, `…b108`, `…b110`, `…b111`, `…b112` (rtIds `6b11680a000000000000b1xx`). Activation
order: `…b106` after `…b002`, then `…b107` and `…b108`; `…b110`-`…b112` after their raw archives. History before the
activation is filled with `octo-cli -c BackfillRollup -id <rtId>` (`…b106` before `…b107`/`…b108`).

**Not possible with MeshBoard today** (platform gaps, filed by the CPO, not built around here):

1. Widget-level time window for KPI, gauge, table and bar widgets (only the heatmap has one, AB#7956): today and
   another range, or the daily and the monthly peak with time, cannot be shown side by side.
2. A storable "current day" / "current month" board filter: a `day` selection needs a fixed date; relative 24 h is
   not today.
3. Stale marking: no age threshold on any widget and no clock in board formulas, so values older than 5 minutes are
   not marked; the board shows the time of the last value instead.
4. Time of the maximum in a rollup (arg max): the per-day and per-month peak bars show the value only.

## prod-1 runbook (each step only after Gerald's go naming the step and prod-1)

Executed by Odysseus with the pre-write impact list (agent-operating-rules §5.9). `<tenant>` is the id
named in the go (proposal `site-pilot-01`). Every step names what it writes.

**Before every `ImportRt`: check the tenant line.** `ImportRt` runs against the **bots service** (`Service URI:
…/system/v1`), not the asset repository, and names the target in the line `Default Tenant: <tenant>`. Check the
tenant of the active context first with a read-only call of the same context (`octo-cli -c GetAdapters` prints
`Using tenant: <tenant>`), then the `Default Tenant:` line at the top of the import's own output (printed by every
bots-service job command, octo-cli `JobOctoCommand`); both must name `<tenant>` (`site-pilot-01`). The octo-cli
context is shared state across sessions and can switch under you; stop if either names another tenant.

1. **Tenant** (writes: new tenant database, tenant registry entry, admin user mapping)
   ```bash
   octo-cli -c UseContext -n <prod-1 octosystem context>
   octo-cli -c Create -tid <tenant>
   octo-cli -c UseContext -n <prod-1 <tenant> context>
   octo-cli -c EnableCommunication
   octo-cli -c EnableStreamData
   octo-cli -c CreateUser ...  /  octo-cli -c AddUserToRole ...   # site owner's access, tenant only
   ```
2. **Model and archives** (writes: CK models Basic 2.9.0, Basic.Energy 1.10.0 and SiteEnergy 1.0.0 in
   `<tenant>`, 15 archive entities, 15 CrateDB tables of `<tenant>`; a tenant that already has the first 9
   archives gets the 6 criterion-4 rollups with step 5b). `ImportRt` needs a **user** login
   (`octo-cli -c LogIn -i`; a client-credentials token gets `CALLER_IDENTITY_REQUIRED`).
   Two ways; the go names one:
   - **2a, now, without a release tag** (model compiled from this branch; the tenant holds a model
     version no catalog has, `LibraryStatus` shows CATALOG `-` for SiteEnergy until 2b):
     ```bash
     octo-cli -c ImportFromCatalog -cn PublicGitHubCatalog -m "Basic-2.9.0,Basic.Energy-1.10.0" -w
     octo-ckc -c Compile -p src/SiteEnergyCkModel/ConstructionKit -o <out> -lce false   # remote catalogs
     octo-cli -c ImportCk -f <out>/ck-siteenergy.yaml -w
     octo-cli -c ImportRt -f src/blueprints/SiteEnergy.Pilot/seed-data/archives/rt-archives-siteenergy.yaml -w
     octo-cli -c ActivateArchive -id 6b11680a000000000000b001   # then b002, b003, b004, b005
     octo-cli -c ActivateArchive -id 6b11680a000000000000b101   # then b102, b103, b105
     octo-cli -c ActivateArchive -id 6b11680a000000000000b106   # then b107, b108 (chained on b106), b110, b111, b112
     ```
   - **2b, after the PR is merged and an `r*` release tag of this repository published SiteEnergy-1.0.0
     and SiteEnergy.Pilot-1.0.0 to the catalogs** (CI paths in `devops-build/azure-pipelines.yml`): one
     call installs the models, the archives (activated) and the board (step 5 is then done too):
     ```bash
     octo-cli -c RefreshBlueprintCatalogs
     octo-cli -c InstallBlueprint -b SiteEnergy.Pilot-1.0.0
     ```
   Then, either way, the site master data:
   ```bash
   octo-cli -c ImportRt -f data/site-pilot/rt-site-pilot.yaml -w
   ```
3. **Edge registration** (writes: DeploymentSite + Adapter + DataFlow + 2 pipelines in `<tenant>`;
   edge credentials in Vault through the edge playbook - Odysseus, no secret on a command line)
   ```bash
   sed 's/MODBUS_HOST/<inverter-address>/' data/site-pilot/rt-site-pilot-dataflow.yaml > <scratch>/dataflow.yaml
   octo-cli -c ImportRt -f <scratch>/dataflow.yaml -w      # never commit the rendered file
   octo-cli -c GetDeploymentSites                          # DeploymentSite 6b11680a0000000000000c01
   ```
   **Re-import after a pipeline change** (the file was imported once): never import the whole file again. The
   default mode is InsertOnly, so the second import is refused as soon as `…c01` exists (prod-1, 2026-12-24; nothing
   is written), and a Replace of the whole file would also rewrite the deployment site, the adapter and the data
   flow. Render a **reduced file** in the scratchpad with only the changed pipelines `6b11680a0000000000000c04`
   (edge) and `6b11680a0000000000000c05` (mesh) and the same header, import it with **Replace** and deploy the data
   flow again (with Gerald's go for prod-1):
   ```bash
   # <scratch>/dataflow-pipelines.yaml: header + dependencies of the rendered file, entities c04 and c05 only
   octo-cli -c ImportRt -f <scratch>/dataflow-pipelines.yaml -r -w    # tenant line: site-pilot-01
   octo-cli -c DeployDataFlow -id 6b11680a0000000000000c03
   ```
   Keep a copy of the previous pipeline definitions (`GetAdapter`, secrets masked) in the scratchpad as rollback.
   Then the edge operator, in this order (found on prod-1, 2026-12-23/24):
   1. **Operator hub allow list.** prod-1 runs the operator hub in `Enforce` with an allow list
      (`operatorHubIdentity.edgeOperators` in `clusters/prod-1/values-octo-mesh.yaml` of
      octo-mesh-deployment). Add `<tenant>` / `6b11680a0000000000000c01` by PR, merge it, then run the CD of
      the prod-1 core services (environment approvals). A site missing from the list stays offline.
   2. **Edge operator credentials in Vault** at `edge/devices/<device>/connections/prod-1`: the client pair
      of the shared client `octo-communication-operator-edge` (it exists in prod-1 identity), copied from
      an existing edge device by a human; no playbook writes it, no secret on a command line or in a work item.
   3. **Semaphore template 92** ("Edge: 1 Install Operator", `target_cluster=prod-1`, `mode=deploy`):
      verifies the pair against prod-1 identity and installs the operator on the device.
   4. **Semaphore template 93** ("Edge: 2 Deploy Deployment Site", `tenant_id=<tenant>`,
      `deployment_site_rt_id=6b11680a0000000000000c01`): the DeploymentSite CR reaches `Registered`.
4. **Adapter and pipelines** (writes: helm release of chart **octo-modbus-plug 3.5.118** on edge-0004 -
   the Adapter entity c02 pins `ChartVersion` 3.5.118, the first release with ReadModbusRegister@2 and the
   SolarEdge profiles; pipeline registrations). Before it: the on-site checks above, at least items 1-3.
   The Data Flow also deploys the Mesh Pipeline c05 to the tenant's **central Mesh Adapter**
   (`670000000000000000000002`, created by the Communication blueprint on the Default Cloud site
   `670000000000000000000001`). On a new prod-1 tenant both are `Undeployed`, so before `DeployDataFlow`:
   - **Deploy the Default Cloud site first**: `DeployDeploymentSite -id 670000000000000000000001`. The
     central operator creates the site's CR only on that controller message (a restart does not help);
     until then `DeployWorkload` of the central adapter stays `Pending` (controller log: "No operator
     currently owns deployment site ...").
   - **Check the chart version of the central Mesh Adapter**: prod-1 enforces the MCP server allow list, so
     the chart must render `OCTO_ADAPTER__MCPSERVERALLOWLIST` from `mcpServerAllowList`. 3.5.121 does,
     3.5.112 (pinned by the Communication blueprint of OctoMesh 3.5.112) does not and the deploy is refused
     ("MCP server allow-list refused the deploy of 'Mesh Adapter'"); 3.5.122 does not exist. Raise
     `ChartVersion` of `670000000000000000000002` to a version that renders it before `DeployWorkload`.
   - **The central Mesh Adapter must be Online** before `DeployDataFlow`; without its connection the deploy is
     refused with `DATA_FLOW_DEPLOY_FAILED`.
   ```bash
   octo-cli -c DeployDeploymentSite -id 670000000000000000000001   # Default Cloud site of <tenant>
   octo-cli -c GetAdapters                                         # 670...02: ChartVersion renders the MCP allow list
   octo-cli -c DeployWorkload -id 670000000000000000000002         # central Mesh Adapter; wait for Online
   octo-cli -c DeployWorkload -id 6b11680a0000000000000c02         # edge Modbus adapter; wait for Online
   octo-cli -c DeployDataFlow -id 6b11680a0000000000000c03         # refused while c02 or 670...02 has no connection
   octo-cli -c GetLatestPipelineExecution -id 6b11680a0000000000000c04   # edge, every 10 s
   octo-cli -c GetLatestPipelineExecution -id 6b11680a0000000000000c05   # mesh, every minute
   ```
   Check against the SolarEdge app: `GridConnection.ActivePower` positive while importing,
   `Inverter.AcPower` = the inverter's AC power; `$.modbusDeviceStatus` of the edge pipeline's debug data
   names a device that cannot be read (for example the battery). PV and battery values stay flagged
   unverified until on-site check 4 is recorded on AB#11686.
   Never import `rt-site-pilot-simulation.yaml` on prod-1.
5. **Board** (writes: process diagram, dashboard, widgets, queries in `<tenant>`)
   - **5a, first import** (no board in the tenant yet):
     ```bash
     octo-cli -c ImportRt -f src/blueprints/SiteEnergy.Pilot/seed-data/ui/rt-meshboard-siteenergy.yaml -w
     ```
   - **5b, update of an imported board** (site-pilot-01 holds the 4-widget board of 2026-12-24 and the 9 archives
     of step 2). Writes: 6 new RollupArchive entities and 6 CrateDB tables; the dashboard `…d001`, process diagram
     `…d101`, queries `…d201`-`…d203` and `…d301`-`…d303` and widgets `…d401`-`…d404` are overwritten (rows of
     `…d402`-`…d404`, description and time filter of `…d001` change); new queries `…d304`-`…d317` and widgets
     `…d411`-`…d414`, `…d421`-`…d431` are added. Nothing else: no site, device, pipeline or raw archive entity.
     The energy-flow fix after 17cd80f adds the query `…d204` (house load of the Site) and overwrites the process
     diagram `…d101` (wallbox and appliance nodes removed, house load, base lines) and the widget `…d401` (binding
     `haus`); a tenant that already holds the board of 17cd80f needs only sub-step 2.
     1. The 6 new rollups, InsertOnly, from a **reduced file** (header + entities `…b106`, `…b107`, `…b108`,
        `…b110`, `…b111`, `…b112` of `rt-archives-siteenergy.yaml`; never the whole archives file, its first 9
        archives exist and are active), then activate and backfill in order:
        ```bash
        octo-cli -c ImportRt -f <scratch>/archives-criterion4.yaml -w     # tenant line: site-pilot-01
        octo-cli -c ActivateArchive -id 6b11680a000000000000b106          # then b107, b108, b110, b111, b112
        octo-cli -c BackfillRollup -id 6b11680a000000000000b106           # then b107, b108, b110, b111, b112
        ```
     2. The board file with **Replace**; it holds only board entities (process diagram, dashboard, widgets,
        queries), so Replace touches nothing else:
        ```bash
        octo-cli -c ImportRt -f src/blueprints/SiteEnergy.Pilot/seed-data/ui/rt-meshboard-siteenergy.yaml -r -w
        ```
     Rollback: Replace with the board file of the previous head (`git show 551a804:<path>`; the 30 new board
     entities stay and can be deleted by rtId), `DisableArchive` of the 6 new rollups. Rollback of only the
     energy-flow fix: Replace with `git show 17cd80f:<path>` (`…d204` stays, unused).
6. **Verify**: Ariadne checks the criteria and records the evidence on AB#11680.
7. **Rollback** (each with its own go): `UndeployWorkload -id 670000000000000000000002` and
   `-id 6b11680a0000000000000c02`, `UndeployDeploymentSite -id 670000000000000000000001`, Semaphore
   templates 93 and 92 with `mode=undeploy` (edge registration and operator on edge-0004), then
   `Delete -tid <tenant>` (only the tenant of step 1).

## Open

- Battery register layout and sign (`solaredge-battery` 0.9.0) and the PV formula: on-site check 4,
  AB#11686. Until then PV power and battery values are flagged unverified.
- Inverter lifetime energy (`I_AC_Energy_WH`, on a hybrid it includes battery discharge) and the meter
  energy counters (`M_Exported`/`M_Imported`): read and archived with AB#11749 (section "Heat pump and energy
  counters"); the board energies stay integrals of the power values.
- Board platform gaps (section "Board"): widget-level time window, storable current day/month filter, stale
  marking, time of the maximum. Until then: one chosen range on the board, peak time only in the window table, no
  stale marking.
- Board criterion 4/5 parts and the 6 new rollups are not yet verified against a running stack (no devstack build of
  this repository, AB#11683); the board runs on prod-1 since 2026-12-25 (phase-2 step 6), its check there is open.
- Heat pump: AB#11749 (section "Heat pump and energy counters"); every IDM point except the outdoor temperature is an assumption of the profile `idm-navigator-2`.
