# EnergyIQ - Intelligent Building Energy Optimization

**EnergyIQ** is an OctoMesh-based solution for building energy optimization. It combines standardized building data models (IFC, VDI 3814) with AI-powered optimization.

## Getting Started

### Prerequisites

1. **OctoMesh Platform** - Follow the installation guide:
   [OctoMesh Getting Started Locally](https://docs.meshmakers.cloud/docs/technologyGuide/gettingStartedLocally/prerequisites)

2. **OctoMesh CLI** (`octo-cli`) - Installed with the platform

3. **.NET SDK 10.0** - For building the Construction Kit

4. **PowerShell** - For running the setup scripts

### Installation

#### 1. Build the project

```bash
cd demo-energy-iq
dotnet build -c Release
```

#### 2. Log in to OctoMesh

```powershell
cd scripts
./om_login_local.ps1
```

The script configures the local OctoMesh instance and opens the browser for authentication.

#### 3. Create tenant

```powershell
./om_create_tenants.ps1
```

Creates the tenant `energyiqdemo` with its own database.

#### 4. Import Construction Kit

```powershell
./om_importck.ps1
```

Imports the following Construction Kits:
- **Basic** - Base types (NamedEntity, Tree, TreeNode)
- **EnergyIQ** - Domain model (Space, Building, TechnicalSystem, etc.)

#### 5. Import runtime data

```powershell
./om_importrt.ps1
```

Imports (archives, rollups, boards, queries and tree navigation from the `EnergyIQ.Base` blueprint
folder `src/blueprints/EnergyIQ.Base/seed-data/`, everything else from `data/`; on shared tenants install
the blueprint instead, see "EnergyIQ.Base blueprint" below):
- **Archives and MeshBoards** - stream-data archives, rollups, dashboards and their queries
- **Adapter** - Mesh Adapter configuration
- **Pipelines** - Simulation pipeline for demo data
- **Queries** - Predefined queries
- **BIM Data** - Demo building "Firmianstraße 31A" with:
  - 2 buildings (main building + annex)
  - 3 storeys with 12 rooms
  - PV system (4 strings, 2 inverters, battery storage)
  - HVAC systems (heat pump, air handling unit)

### Starting the Simulation

After import, the simulation pipeline runs automatically, generating realistic sensor data every 10 seconds:

| Data Type | Range | Description |
|-----------|-------|-------------|
| Temperature | 18-24°C | Diurnal cycle (sine) |
| Humidity | 35-65% | Phase-shifted |
| CO2 Level | 500-900 ppm | Triangle wave |
| Illuminance | 100-700 lux | Daylight progression |
| PV Power | 0-18.4 kW | Solar progression |
| Battery Charge | 30-90% | Charge/discharge cycle |

### Accessing the Data

After installation, the data is available via the OctoMesh GraphQL API:
- **GraphQL Playground**: `https://localhost:5001/graphql`
- **Tenant**: `energyiqdemo`

Example query for all rooms with current measurements:
```graphql
query {
  spaces: rtEntitiesByCkTypeId(ckTypeId: "EnergyIQ/Space") {
    rtId
    attributes {
      Temperature
      Humidity
      CO2Level
    }
  }
}
```

## Vision

A platform that:
- Represents buildings as a **Digital Twin** (rooms, building services, sensors)
- Captures, aggregates, and analyzes **energy data**
- Provides **AI optimization** for heating, cooling, ventilation, and lighting
- Is **standards-compliant** (ISO 16739-1 IFC, VDI 3814)

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     EnergyIQ Platform                       │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Building   │  │   Energy    │  │    Optimization     │  │
│  │  Model      │  │   Data      │  │    Engine           │  │
│  │  (CK)       │  │  (TimeSeries│  │    (AI/ML)          │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    OctoMesh Platform                        │
│         Construction Kit │ Data Pipeline │ GraphQL API      │
└─────────────────────────────────────────────────────────────┘
```

## Standards Reference

### ISO 16739-1:2024 (IFC 4.3)
Industry Foundation Classes for BIM data exchange. Provides the **spatial structure**:
- Site → Building → BuildingStorey → Space
- BuildingElements (Wall, Door, Window, etc.)

### VDI 3814 (Building Automation)
German guideline for building automation systems. Provides the **automation model**:
- Room automation (RA) / Plant automation (AA)
- BA functions (controllers, schedulers, etc.)
- Data point structure

## Construction Kit Model

See [docs/construction-kit.md](docs/construction-kit.md) for the complete CK specification.

### Core Concept: OO Instead of Data-Point-Centric

Measurements are **attributes on the object**, not separate entities:

```
Space
├── Temperature: number        ← TimeSeries (actual value)
├── TemperatureSetpoint: number ← Setpoint
├── HeatingValvePosition: number ← Control output
└── ...
```

Not:
```
Space ──► DataPoint("Temperature")  ← Avoid indirection
```

## Project Structure

```
demo-energy-iq/
├── docs/
│   ├── developer-guide.md     # Developer Guide (EN)
│   ├── construction-kit.md    # CK Specification
│   └── standards-reference.md # IFC & VDI 3814 Details
├── src/
│   ├── blueprints/
│   │   └── EnergyIQ.Base/     # Blueprint: boards, queries, archives, rollups (AB#7996)
│   │       ├── blueprint.yaml
│   │       └── seed-data/     # archives/, ui/, queries/ - the only copy of these files
│   └── EnergyIqCkModel/
│       └── ConstructionKit/   # CK definitions (YAML)
│           ├── ckModel.yaml   # Model metadata
│           ├── types/         # 18 entity types
│           ├── attributes/    # 30 attribute definitions
│           ├── associations/  # 7 associations
│           ├── records/       # 3 record types
│           └── enums/         # 6 enumerations
├── data/
│   ├── bim/                   # RT model examples
│   │   └── rt-firmianstrasse.yaml
│   ├── _pipelines/            # Simulation adapters
│   │   └── rt-simulation-adapters.yaml
│   └── _general/              # Adapters, Loxone/MQTT/AI configurations (tenant data)
├── scripts/                   # Setup scripts
│   ├── om_login_local.ps1     # OctoMesh login
│   ├── om_create_tenants.ps1  # Create tenant
│   ├── om_importck.ps1        # Import CK
│   ├── om_importrt.ps1        # Import RT data
│   └── om_delete_tenants.ps1  # Delete tenant
└── README.md
```

## Features

- [x] **Spatial Structure** - Site, Building, BuildingStorey, Space
- [x] **Building Elements** - Wall, Door, Window, ShadingDevice, Luminaire
- [x] **Technical Systems** - Boiler, AirHandlingUnit, Chiller, Pump
- [x] **PV System** - PhotovoltaicSystem, PVString, Inverter, BatteryStorage
- [x] **VDI 3814 Attributes** - Actual values, setpoints, control outputs, operating modes
- [x] **Simulation Pipeline** - Realistic sensor data simulation
- [ ] **Energy Aggregation** - Consumption calculation per room/building
- [ ] **AI Optimization** - AI-powered optimization

## Fusch MQTT site

The smart meter at the Fusch site (SHRDZM module, MQTT) is modelled as a `GridConnection` with its own edge and mesh
pipelines, see [docs/fusch-mqtt-site.md](docs/fusch-mqtt-site.md) (files, OBIS to attribute to unit table, activation
steps). The Fusch files are not part of the local demo import scripts.

## Fusch Loxone site (AB#7695, AB#7696)

The Loxone Miniserver Gen 2 at the Fusch site (`192.168.20.4`, Fusch LAN) is reached **only** through the Fusch Loxone
edge adapter on edge device `mm-octo-mesh-edge-0003` (`data/_general/rt-adapters-fusch.yaml`). The connection is the
LoxoneConfiguration `FuschLoxoneMiniserverConfig` (`data/_general/rt-loxone-configuration-fusch.yaml`): host and port
only; the user and the password (a Secret attribute) are entered after the import in Refinery Studio on the
configuration entity (like the Firmianstraße `LoxoneMiniserverConfig`; not in Vault), never in this repository.
Host, port or credential changes take effect only after `DeployDataFlow` of the Fusch Loxone data flows. The read-only discovery pipeline (`data/_pipelines/rt-pipelines-loxone-fusch.yaml`)
returns rooms, categories and controls of the Miniserver; the result of the first run is the inventory
[docs/fusch-loxone-inventory.md](docs/fusch-loxone-inventory.md). Exact prod-1 steps, checks and rollback:
[docs/fusch-loxone-runbook.md](docs/fusch-loxone-runbook.md). The Fusch Loxone files are not part of the local demo
import scripts.

**Live PV (AB#7696):** the data flow `Fusch Loxone PV live` (same file) watches six Miniserver states over the adapter's
WebSocket (read only) and writes them, unscaled, onto the Fusch PV model: string meters `actual` [kW] / `total` [kWh]
→ PVString `CurrentPower` / `EnergyProduced` (Süd `…0a13`, Nord `…0a14`), Fronius `prodCurr` [kW] / `prodTotal` [kWh]
→ PhotovoltaicSystem `TotalCurrentPower` / `TotalEnergyProduced` (`…0a12`; the total is the inverter value, not a sum).
Power values also become rows in `PVStringArchive` and `PhotovoltaicSystemArchive`. Grid power is **not** written
(same quantity as the SHRDZM meter on `…0a03`), there is no battery and no numeric wall connector power
([inventory](docs/fusch-loxone-inventory.md)). The watched states and targets are fixed by state UUID and rtId — no
Loxone/Control entities or DataPointMappings, so the Firmianstraße auto-map and coverage pipelines never touch Fusch.
**Archive sampling:** Loxone sends a value only when it changes, so the rows are event-based, not every 10 s; the
Energiebilanz kWh formula `SUM × 10/3600` is therefore not exact for Fusch (nor for the Firmianstraße Loxone rows).
Boards should take kWh from the energy counters or a time-weighted aggregation, or show the empty state.

**Rooms and devices (AB#7697):** `data/bim/rt-fusch.yaml` models the Fusch rooms and devices the inventory lists — 11
Spaces (Loxone rooms) in the storeys UG/EG/OG of the Fusch building (AB#7889), 5 room temperature sensors, the heat mixer (Valve with flow temperature
sensor), 6 blinds (ShadingDevice) and 10 lights (Luminaire) — with the Firmianstraße types and roles and names ending in
"Fusch". The same live data flow feeds them read only (room and mixer temperature, blind position × 100, light on/off
and level by the Firmianstraße rules) and writes the TemperatureSensor, Luminaire and ShadingDevice archives; the watch
list grows from 6 to 28 states ([runbook](docs/fusch-loxone-runbook.md) section 8).

## MeshBoards: site selector (AB#7692)

The boards **Energie** and **Energiebilanz** (`src/blueprints/EnergyIQ.Base/seed-data/ui/rt-meshboards-energyiq.yaml`) have one visible selector
**Standort** in the toolbar. It lists the electrical DistributionSystems of the tenant — one per site (Firmianstraße;
Fusch only where `data/bim/rt-fusch.yaml` is imported, e.g. prod-1, not by the local import scripts) — and defaults to
Firmianstraße. Hidden selectors follow it (`followsSelectorId`), each resolves the picked system to the
entities of one type over `EnergyIQ/SystemMembers` (grid connection, PV system, battery through the PV system,
wallboxes, appliances, all meters), and every widget is bound to the matching follower. A site that has no entity of a
type (Fusch: no battery, no appliances) shows the widget's empty state; no widget falls back to the whole archive or to
another site. Only the selector's default names a site.

**Adding a site:** model an electrical DistributionSystem (`DistributionSystemTypeValue` 3) whose `SystemMembers` are the
site's GridConnection, PhotovoltaicSystem (battery as member of the PV system), ChargingStations, Appliances and
Meters. The board picks it up without a change. Requires octo-frontend-libraries with AB#7719 (follower selectors,
multi-hop scope, picker filter, empty scope, runtime queries bound to a selector).

**Energiebilanz kWh:** the KPIs show `SUM(kW) × 10/3600`, which is only correct for rows written exactly every 10 s
(the demo simulator). The live sites write grid rows about every 5 s and PV/battery rows on change, so the kWh shown
there are wrong (mostly too high, change-driven PV rows can also come out too low); a correct figure needs a time-weighted energy aggregation in the platform. Measurements per KPI and
site: [docs/meshboard-site-selector-fit.md](docs/meshboard-site-selector-fit.md).

**Raumtemperaturen, Heizung & Kühlung, Beschattung & Beleuchtung (AB#7693):** the same visible **Standort** selector,
but on `EnergyIQ/Site` (default Firmianstraße): rooms, sensors and plant hang off the spatial tree, which the electrical
DistributionSystem does not reach at every site. Followers walk **Site → Building → BuildingStorey → Space** and from
the room to the room sensors, heat pump, storage tanks, pump, luminaires or blinds; the outdoor sensor is found through
an ExternalSpace directly under the Site. Every site must model storeys — a room directly under a Building is not found
(Fusch: storeys UG/EG/OG, AB#7889); a site without an entity of a type (Fusch: heat pump, tanks, pump, outdoor sensor)
shows the widget's empty state. The room picker "Raum" on Raumtemperaturen lists only the rooms of the picked site
(AB#7926, dependent picker `scopeSource` of octo-meshboard AB#7893, path Site → Building → BuildingStorey → Space); when
the site changes, a room outside the new site is cleared, or replaced by the default room if that belongs to the site.
The five tiles "Wärmepumpe – …" (AB#7888) read the heat-pump meter of the picked site: the follower goes one hop
further, from the heat pump to the meter that measures it (EnergyIQ 2.14.0 `EquipmentMeters`, inbound `MeteredBy`) —
Site → Building → BuildingStorey → Space → HeatPump → Meter, 5 hops, the MeshBoard maximum. Fusch has no heat pump, so
the tiles show the empty state there.

**Adding a site** (these three boards): Site → Building → BuildingStorey → Space, with sensors (`SpaceSensors`),
luminaires and blinds (`SpaceElements`) on the rooms and plant (`ParentChild`) in a room, as in `rt-firmianstrasse.yaml`.
The heat-pump meter needs `EquipmentMeters` → its HeatPump (EnergyIQ 2.14.0).

## EnergyIQ.Base blueprint (AB#7996)

The product content every EnergyIQ tenant shares ships as the blueprint **`EnergyIQ.Base`**
(`src/blueprints/EnergyIQ.Base/`): 19 RawArchives, 14 RollupArchives, the 5 MeshBoards with their
37 widgets and 33 queries, the `_trees` query and the Runtime Browser tree navigation. It depends on
`EnergyIQ-[2.15.0,3.0)` and lists `Basic-2.5.0` / `Basic.Energy-1.10.0` explicitly (transitive CK
dependencies are not resolved on install). No pipelines in 1.0.0.

**One copy of each file.** The seed YAML lives only in `seed-data/` (each file listed in
`seedDataPaths`; a blueprint cannot read files outside its folder, `../data/...` passes pack and fails at
install). `scripts/om_importrt.ps1` imports the same files for the local dev loop.
`scripts/check_energyiq_blueprint_seed.py` (run by CI) enforces this and the content rule below.

**Board formulas and variables use `$name` in the seed, never `${name}`.** The blueprint install
interpolates `${...}` in every string value and warns `Unknown blueprint variable` for any name it does not
know (it leaves the text unchanged, but the install is no longer clean). The MeshBoard formula and variable
syntax accepts both forms and evaluates them identically (octo-meshboard `rewriteFormula`), so the seed uses
`$name`; only real blueprint variables (`${octo.*}`) keep the braces. The seed check enforces it.

**Computed archive columns declare `Path: ''` and `Required: false`** next to Name/Formula/ResultType,
exactly what `AddComputedColumn` writes. Without them the seed import only warns, and `ActivateArchive`
(and the tenant's recompute tick) fail with `Attribute value cannot be null … 'Path'` (platform Bug AB#8034).
The seed check enforces it.

**What stays tenant data** (in `data/`, imported per tenant, never in the blueprint): sites and their
digital twin (`data/bim/*`, including the site price and CO2 values), adapters and deployment sites,
Loxone/MQTT/AI configurations, anything with a secret, and pipelines (every current pipeline is bound to
a site's rtIds or to the Loxone CK).

**Install / update**

```powershell
octo-cli -c EnableCommunication
octo-cli -c EnableStreamData
octo-cli -c InstallBlueprint -b EnergyIQ.Base-<version>      # new tenant, or adopts existing ImportRt content (same rtIds)
octo-cli -c PreviewBlueprintUpdate -tv EnergyIQ.Base-<new>   # always look at the diff first
octo-cli -c UpdateBlueprint -tv EnergyIQ.Base-<new>
octo-cli -c ListBlueprintInstallations
```

**Post-install, manual until AB#7991:** activate every archive once, RawArchives first, then the
RollupArchives (`octo-cli -c ActivateArchive -id <rtId>`; the list of rtIds is in `scripts/om_importrt.ps1`);
optionally `octo-cli -c BackfillRollup -id <rollupRtId>` for history. Then import a site
(e.g. `data/bim/rt-firmianstrasse.yaml`); without a site the boards show their empty state.
A re-apply keeps an activated archive activated (`Archive.Status` is runtime state).

**Rule for archive changes.** `Archive.Columns` is seed-owned, so a blueprint update writes the column
list of an existing archive without any CrateDB DDL or backfill. Until the platform can do that through the
seed path, do **not** change the columns of an existing archive or an existing RollupArchive definition
(bucket, aggregations, sources) in this blueprint: columns on an active archive wait for AB#7997 (ingested
and computed columns via blueprint update) and AB#8002 (background backfill), rollup changes for
AB#7992/AB#7993. Until then such a change is a new archive with a new rtId (or a manual
`AddComputedColumn` on the tenant, as AB#7925 did). For the same reason, **do not install the blueprint on a tenant
whose active GridConnection/BatteryStorage archives lack the four AB#7925 computed columns** (the energyiq
tenants on test-2 and prod-1) until AB#7997 + AB#8002 are done: an install would write the column
definitions without the columns.

**Release.** Every seed change needs a version bump in `blueprint.yaml` (CI fails with OCTO-BP100
otherwise). A push to `main` publishes to the private catalog (test-2). staging-1 and prod-1 install only from
an `r*` tag (private + public catalog) and only with **Gerald's go per cluster**, with `DumpTenant` before
and entity counts per in-scope type before/after. No `ImportRt` of the blueprint files against staging or prod.

## SiteEnergy pilot (AB#11680)

A stripped-down model (`src/SiteEnergyCkModel`, `SiteEnergy-1.0.0`) and blueprint (`src/blueprints/SiteEnergy.Pilot`) for
one site with PV, home battery, grid meter and a read-only heat pump, fed from an edge device over Modbus TCP / SunSpec.
Master data and the DataFlow are tenant data in `data/site-pilot`. Runbook and register map: `docs/site-pilot.md`.
The board shows live energy flow, the time of the last value, kWh balance and self-sufficiency of the chosen range,
a daily balance and 15-minute grid import peaks per day and month; widgets, rollups and limits: `docs/site-pilot.md`,
section "Board".

## CI/CD (Azure DevOps)

`devops-build/azure-pipelines.yml` runs on the self-hosted `meshmakers-ci-agents`:
version → restore → test → **CK model publish** → artifacts.

### CK model publishing (AB#4697)

The `EnergyIQ` model is validated and published by the shared
`validate-and-publish-ck-versions` step of `octo-pipeline-templates`, after the tests:
a version and schema gate on every build, then the catalogs below, never replacing a
published version — a content change needs a version bump in `ckModel.yaml`. The build
only compiles the model (`/p:OctoPublishCkModel=false` overrides the csproj, which keeps
the flag for local development).

| Branch | CK catalog |
|---|---|
| `refs/tags/r*` (release) | `PrivateGitHubCatalog` **and** `PublicGitHubCatalog` |
| `main` | `PrivateGitHubCatalog` only |
| `test/*`, `dev/*` | none (validate only) |

prod-1 reads **only** `PublicGitHubCatalog` — the private catalog is not configured there.

Without this the model is reachable only through a manual `ImportCk`: `LibraryStatus`
shows `CATALOG -` and `FixAll` cannot repair a broken tenant. That is exactly what
happened on the `energyiq` tenant on 2026-08-04, when `EnergyIQ-2.9.0` went
`ResolveFailed` the moment `Basic.Energy` was updated 1.1.4 → 1.3.0.

> **Publishing alone is not enough.** Compiling resolves the dependency *range* in
> `ckModel.yaml` (`Basic.Energy-[1.0,2.0)`) to a concrete pinned version at build time.
> A published `EnergyIQ-2.9.0` therefore stays pinned to whichever `Basic.Energy` version
> was current when it was built, and goes `ResolveFailed` on the next bump. The model
> must be rebuilt and republished whenever `Basic` or `Basic.Energy` changes.

Package versions in `EnergyIqCkModel.csproj` use `$(OctoVersion)` — never hardcode
`999.0.0.0`, which is the DebugL-local version and makes the project unbuildable in CI.

## License

See [LICENSE](LICENSE)
