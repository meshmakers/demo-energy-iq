# Site pilot (AB#11680): edge Modbus/SunSpec read path into its own tenant

A pilot site with a SolarEdge hybrid inverter, SolarEdge home battery, an import/export meter and an
IDM heat pump streams its values from the edge device `mm-octo-mesh-edge-0004` into a tenant of its
own and shows them on a MeshBoard - **read-only**. Feature AB#11680, Epic AB#10772.

**No site data in this repository or in Azure DevOps**: no address, owner, coordinates, serial numbers,
meter numbers, IP addresses or credentials. They live only on the edge device, in the tenant and in Vault.

## Content

| Path | What |
|---|---|
| `src/SiteEnergyCkModel` | `SiteEnergy-1.0.0`, stripped-down CK model built on EnergyIQ shapes (README lists the deviations) |
| `src/blueprints/SiteEnergy.Pilot` | blueprint: model, archives (`seed-data/archives`), board + process diagram (`seed-data/ui`) |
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
  `RefreshBlueprintCatalogs` and `InstallBlueprint -b SiteEnergy.Pilot-1.0.0` (activates the 9 archives)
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

## prod-1 runbook (each step only after Gerald's go naming the step and prod-1)

Executed by Odysseus with the pre-write impact list (agent-operating-rules §5.9). `<tenant>` is the id
named in the go (proposal `site-pilot-01`). Every step names what it writes.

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
   `<tenant>`, 9 archive entities, 9 CrateDB tables of `<tenant>`). `ImportRt` needs a **user** login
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
   ```bash
   octo-cli -c ImportRt -f src/blueprints/SiteEnergy.Pilot/seed-data/ui/rt-meshboard-siteenergy.yaml -w
   ```
6. **Verify**: Ariadne checks the criteria and records the evidence on AB#11680.
7. **Rollback** (each with its own go): `UndeployWorkload -id 670000000000000000000002` and
   `-id 6b11680a0000000000000c02`, `UndeployDeploymentSite -id 670000000000000000000001`, Semaphore
   templates 93 and 92 with `mode=undeploy` (edge registration and operator on edge-0004), then
   `Delete -tid <tenant>` (only the tenant of step 1).

## Open

- Battery register layout and sign (`solaredge-battery` 0.9.0) and the PV formula: on-site check 4,
  AB#11686. Until then PV power and battery values are flagged unverified.
- Inverter lifetime energy (`I_AC_Energy_WH`, on a hybrid it includes battery discharge) and the meter
  energy counters (`M_Exported`/`M_Imported`): the profiles have them; SiteEnergy has the attributes, the
  archives have no columns yet.
- Self-sufficiency and peak tiles of the Energiebilanz board.
- Heat pump registers (criterion 10): the IDM heat pump answers Modbus TCP on site; no profile yet.
