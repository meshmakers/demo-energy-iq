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
| `data/site-pilot/rt-site-pilot-simulation.yaml` | local verification only: recorded register set on the Mesh Adapter instead of the edge pipeline |

## Read path (first-data scope, ReadModbusRegister@1)

```
edge-0004: Modbus adapter (octo-modbus-plug)
  FromPolling@1 10 s -> ReadModbusRegister@1 (function code 3, 16-bit registers) -> BufferData@1 1 min
  -> ToPipelineDataEvent@1
tenant: Mesh Adapter
  value * 10^SF / 1000 (kW), sign of the meter, house load -> CreateUpdateInfo
  -> SaveStreamDataInArchive@1 (Inverter, GridConnection, Site, PhotovoltaicSystem) -> ApplyChanges@1
```

What ReadModbusRegister@1 (octo-plug-modbus) can and cannot do, checked in the code:

- It connects to **TCP port 502, unit id 1**, always (`OctoModbusClient.Port = 502`, the connection manager
  sets only the address; EasyModbus' default unit id is 1). The SolarEdge default port is often 1502:
  **set the Modbus TCP port to 502 in SolarEdge SetApp**.
- `INT16` reads one register and is correct: power values and SunSpec scale factors work.
- `UINT16` throws for values above 32767 (EasyModbus returns signed values); fine for `I_Status`.
- `INT32`/`UINT32` read only one register and `FLOAT32` fails: the 32-bit energy counters and the
  float32 battery registers (state of charge, battery power) need ReadModbusRegister@2 (AB#9407).
- Each value is a separate request, so a value and its scale factor come from two reads a few
  milliseconds apart. SolarEdge can change a scale factor between them; a rare outlier is possible
  until ReadModbusRegister@2 reads a register block.
- Only function codes 3/4 are used; the pipeline has no write node (criterion 6).

Registers (PDU addresses of the SolarEdge SunSpec technical note; `mbpoll -r` counts from 1, so add 1):

| Value | Register | Type | Target |
|---|---|---|---|
| AC power, scale factor | 40083, 40084 | int16, int16 | `Inverter.AcPower`, `PhotovoltaicSystem.TotalCurrentPower` |
| DC power, scale factor | 40100, 40101 | int16, int16 | `Inverter.DcPower` |
| Operating state | 40107 | uint16 | `Inverter.OperatingState` |
| Meter 1 total real power, scale factor | 40206, 40210 | int16, int16 | `GridConnection.ActivePower` |

Sign: SolarEdge reports meter power positive = export. The mesh pipeline multiplies by `sign = -1`
so that `ActivePower` follows EnergyIQ (positive = import). If the on-site check shows the opposite,
set both `sign` arguments of the mesh pipeline to `1`.

House load = inverter AC power + grid import − grid export (`Site.HouseLoad`). The battery of the
hybrid inverter is DC-coupled, behind the inverter's AC output, so it needs no extra term.

## On-site checks before the adapter is deployed

1. SetApp: Modbus TCP enabled, port **502**, device id **1**; a fixed address for the inverter (DHCP
   reservation) that edge-0004 reaches.
2. No other Modbus TCP client polls the inverter at the same time (SolarEdge accepts one connection).
3. From edge-0004 (`sudo apt install mbpoll`):
   ```bash
   mbpoll -a 1 -p 502 -t 4:hex -r 40001 -c 2 -1 <inverter-address>   # 0x5375 0x6E53 = "SunS"
   mbpoll -a 1 -p 502 -t 4 -r 40084 -c 2 -1 <inverter-address>       # AC power, scale factor
   mbpoll -a 1 -p 502 -t 4 -r 40189 -c 1 -1 <inverter-address>       # meter model id, 201-204 expected
   mbpoll -a 1 -p 502 -t 4 -r 40207 -c 5 -1 <inverter-address>       # meter power, phases, scale factor
   ```
4. Note the meter power sign while the site exports (compare with the SolarEdge display).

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

Expected with the recorded register set: `Inverter.AcPower` 3.1 kW, `DcPower` 3.3 kW,
`GridConnection.ActivePower` −1.25 kW (export), `Site.HouseLoad` 1.85 kW, in the entities and in the raw
archives (GraphQL `streamData.streamDataQuery` of the board queries `…d301`-`…d303`).

Verified on the lane stack on 2026-12-22: entities and archives return exactly these values
(`PhotovoltaicSystem.TotalCurrentPower` 3.1, `Inverter.OperatingState` 4). Two Mesh Adapter limits shaped
the simulation pipeline (comment in `rt-site-pilot-simulation.yaml`): FromPolling@1 `input` cannot be set
in YAML, and BufferData@1 fails when it flushes on the Mesh Adapter. The edge pipeline is not affected:
the Modbus plug registers the plain `IEtlContext` that BufferData@1 flushes with.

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
   Then provision edge-0004's tenant credentials and start the communication operator in edge mode
   (documented edge path: Vault + Semaphore edge playbook).
4. **Adapter and pipelines** (writes: helm release of octo-modbus-plug on edge-0004, pipeline
   registrations)
   ```bash
   octo-cli -c DeployWorkload -id 6b11680a0000000000000c02
   # wait until Refinery Studio (Communication, adapters) shows c02 connected
   octo-cli -c DeployDataFlow -id 6b11680a0000000000000c03      # refused while c02 has no connection
   octo-cli -c GetLatestPipelineExecution -id 6b11680a0000000000000c04   # edge, every 10 s
   octo-cli -c GetLatestPipelineExecution -id 6b11680a0000000000000c05   # mesh, every minute
   ```
   Never import `rt-site-pilot-simulation.yaml` on prod-1.
5. **Board** (writes: process diagram, dashboard, widgets, queries in `<tenant>`)
   ```bash
   octo-cli -c ImportRt -f src/blueprints/SiteEnergy.Pilot/seed-data/ui/rt-meshboard-siteenergy.yaml -w
   ```
6. **Verify**: Ariadne checks the criteria and records the evidence on AB#11680.
7. **Rollback** (each with its own go): `UndeployWorkload -id 6b11680a0000000000000c02`, stop the
   operator on edge-0004, remove the edge registration, then `Delete -tid <tenant>` (only the tenant of
   step 1).

## Open (after ReadModbusRegister@2, AB#9407)

Battery state of charge and power (float32), inverter lifetime energy and meter energy counters
(32-bit), device profiles for reuse (criterion 8), self-sufficiency and peak tiles of the Energiebilanz
board, heat pump registers (criterion 10).
