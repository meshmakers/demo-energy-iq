# SiteEnergy CK model

`SiteEnergy-1.1.0` is a stripped-down construction kit model for one site with PV, a home battery, a
grid import/export meter and a read-only heat pump. It was built for the pilot site of AB#11680 (Epic
AB#10772) on the pattern of the EnergyIQ model of Firmianstraße (`src/EnergyIqCkModel`).

## Why it reuses EnergyIQ shapes and names

- The EnergyIQ boards (`src/blueprints/EnergyIQ.Base/seed-data/ui`) query types and attributes by name.
  With identical type ids (`Site`, `DistributionSystem`, `PhotovoltaicSystem`, `Inverter`,
  `BatteryStorage`, `GridConnection`, `HeatPump`) and attribute names (`AcPower`, `DcPower`,
  `ActivePower`, `StateOfCharge`, `ChargingPower`, `DischargingPower`, ...), a board is adapted by
  replacing the model prefix `EnergyIQ/` with `SiteEnergy/`.
- Units are those of EnergyIQ: power in kW, energy in kWh, signed grid `ActivePower` (positive =
  import, negative = export).
- The model can later be folded into the outcome of AB#11025 (site model in the Energy CK) instead of
  becoming a parallel model.

Dependencies: `Basic-[2.5,3.0)` (NamedEntity, Tree, TreeNode) and `Basic.Energy-[1.10,2.0)`
(`MeteringPoint`, target of `GridConnection.FormalMeteringPoint`).

## Deviations from EnergyIQ

| Element | EnergyIQ | SiteEnergy | Reason |
|---|---|---|---|
| Spatial structure | Site → Building → BuildingStorey → Space, ExternalSpace | Site only; devices are direct children (`System/ParentChild`) | One small site, no room data |
| `GridConnection` | derives from `Meter` → `BuildingElement`, anchored via `SpaceElements` | derives from `Basic/TreeNode`, child of `Site`; carries the meter attributes it needs (`MeterIdentifier`, `ImportedEnergy`, `ExportedEnergy`, `ActivePower`) | No `Meter`/`BuildingElement` hierarchy in the stripped model |
| `HeatPump` | derives from `TechnicalSystem` | derives from `Basic/TreeNode`; only `OperatingMode`, `SupplyTemp`, `ReturnTemp`, `DomesticHotWaterTemp`, `PowerConsumption`, `OutdoorTemp` (1.1.0) | Read-only pilot values of the IDM controller |
| `HeatPump.OutdoorTemp` (1.1.0) | — (weather/room sensors) | new attribute | The IDM controller measures the outdoor temperature (AB#11749) |
| `HeatPump.DomesticHotWaterTemp` | `ThermalEnergyStorage.StorageTempTop` | new attribute | No storage type in the stripped model |
| `Inverter.EnergyProduced` | only on `PVString` (`EnergyProducedKWh`) | on `Inverter` (same attribute id `EnergyProducedKWh`) | The SunSpec lifetime energy counter belongs to the inverter |
| `Inverter.OperatingState` | — | new (`InverterOperatingState`, raw SunSpec `I_Status`) | Shows whether the inverter produces, sleeps or is in fault |
| `Site.HouseLoad` | — (the boards derive consumption per widget) | new | Derived house consumption = inverter AC power + grid import − grid export, archived for the balance |
| `DistributionSystem` | with `TotalEnergy*`, `SystemEfficiency`, `SystemSpaces` | only `SystemType` and `SystemMembers` | Kept for the boards' site selector (electrical system of the site) |
| `PVString`, rooms, sensors, actuators, shading, lighting, schedules, wallboxes, appliances | present | not included | Not part of the use case |

Enums `DistributionSystemType`, `GridConnectionDirection`, `HeatPumpOperatingMode` and the association
roles `SystemMembers`, `FormalMeteringPoint` are copied unchanged.

## Versions

| Version | Change |
|---|---|
| 1.0.0 | First version (AB#11680) |
| 1.1.0 | Additive: `HeatPump.OutdoorTemp` (AB#11749). The heat pump and energy-counter values otherwise use the existing attributes (`HeatPump.SupplyTemp`, `ReturnTemp`, `DomesticHotWaterTemp`, `OperatingMode`, `PowerConsumption`; `Inverter.EnergyProduced`; `GridConnection.ImportedEnergy`, `ExportedEnergy`) |

## Build and validate

The project compiles with the solution (`SiteEnergyCkModel.csproj`, OctoMesh MSBuild tasks). Standalone:

```bash
octo-ckc -c Compile -p src/SiteEnergyCkModel/ConstructionKit -o <output folder>
```

Runtime content (archives, master data, pipelines, boards) of the pilot: `docs/site-pilot.md`.
