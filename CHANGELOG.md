# Changelog

## Unreleased

- AB#11749: **Pilot heat pump and energy counters, read-only** (stacked on AB#11680). `SiteEnergy-1.1.0` (additive
  `HeatPump.OutdoorTemp`), blueprint `SiteEnergy.Pilot-1.1.0`: raw archives `…b006` (heat pump), `…b007` (inverter
  lifetime energy) and `…b008` (grid import/export counters), so `…b001`-`…b005` stay unchanged. Edge pipeline `…c04`
  also reads `I_AC_Energy_WH`, `M_Exported`, `M_Imported`; new IDM edge pipeline `…c07` (profile `idm-navigator-2`,
  function code 4 only, `maxGap: 0`, every 30 s, placeholder `IDM_HOST`) and IDM mesh pipeline `…c08`. A plausibility
  filter in both mesh pipelines turns sentinels (float -3.4e38, NaN, out of range, counter 0) into `null` before
  anything is archived. Board: heat pump tile `…d415` and counter tables `…d416`/`…d417`. Local simulations `…c09`
  (IDM) and `…c0a` (sentinel reading). Docs: `docs/site-pilot.md`, section "Heat pump and energy counters".
  Verified on the lane stack (entities, archives `…b001`-`…b008`, sentinel reading, operating-mode mapping); Adapter
  `…c02` pins `octo-modbus-plug` 3.5.126 (release r3.5.126: `idm-navigator-2` since r3.5.124, per-pipeline edge buffer
  AB#11771, pinned SDK packages in the image AB#11781; never r3.5.125); prod-1 runbook phase 2 (six steps with impact
  and rollback), its execution on prod-1 (2026-12-25 partly rolled back, 2026-12-27 forward), the plug upgrade path and
  the known limitations (edge buffer lost on pod restart AB#11795/AB#11801, `Enabled: false` may not stick on the edge
  AB#11775) in `docs/site-pilot.md`. The repository files equal the definitions running on prod-1 (host placeholders). Board readability fix
  (2026-12-27): the one-row tables `…d412`-`…d417` get `RowSpan` 5 and the peak table `…d431` `RowSpan` 8, the widgets
  below move down; the operating-mode column maps the enum value names to German labels; known limitations: empty
  column "Zeit" (AB#11807) and a possibly nominal heat-pump power value (register 4122).

- AB#11680: **SiteEnergy pilot (single site, read-only edge Modbus/SunSpec)**. New CK model `SiteEnergy-1.0.0`
  (`src/SiteEnergyCkModel`, a stripped-down model on EnergyIQ type and attribute names, deviations in its README), blueprint
  `SiteEnergy.Pilot-1.0.0` (5 raw + 4 rollup archives, process diagram copy, MeshBoard "Energie Pilotstandort"),
  generic master data and the read-only DataFlow in `data/site-pilot` (edge: `ReadModbusRegister@2` with the
  `solaredge-inverter`/`-meter`/`-battery` profiles of octo-modbus-plug 3.5.118, port 502, function code 3 only, scale
  factors applied in the same block read; mesh: kW, grid sign from the on-site measurement (SolarEdge meter positive =
  export, `ActivePower` positive = import), house load = AC output + grid import, PV on the hybrid inverter =
  `I_DC_Power` + `B_Power` instead of the AC power, battery charge/discharge; PV and battery values depend on the
  unverified battery profile, AB#11686), CI validates and publishes both like EnergyIQ. The local simulation sends a
  reading with the values measured on site. Runbook, register map, sign convention and hybrid note: `docs/site-pilot.md`.
  Each device writes its own paths (`$.inverter`, `$.meter`, `$.battery`, read time at `<device>.timestamp`):
  `ReadModbusRegister@2` refuses two devices on one path, which failed the edge pipeline on prod-1 with a shared
  `$.timestamp`; each entity is stamped with the read time of its device. The prod-1 runbook names the operator hub allow
  list, the Vault edge credentials, Semaphore templates 92/93, `DeployDeploymentSite` of the Default Cloud site and the
  central Mesh Adapter (chart version that renders the MCP allow list, Online before `DeployDataFlow`).
  Board criteria 4/5: the MeshBoard "Energie Pilotstandort" gets calculation notes (house load = PV + grid import +
  battery discharge − grid export − battery charge, integration method), the time of the last value per device, kWh
  tiles, house load and a self-sufficiency gauge for the chosen range (board time filter, default 7 days, "Tag" =
  today), a daily balance bar chart with per-day self-sufficiency, the highest 15-minute average grid import per day
  and per month, and the five highest 15-minute peaks of the range with their time. Energies are time-weighted
  integrals of the stored power values (no device counters, AB#11749). Six new rollups: 15-minute time-weighted grid
  import with the computed `ImportAvg15m` (`…b106`), its daily/monthly maximum (`…b107`, `…b108`) and daily energy
  rollups of PV, grid and battery (`…b110`-`…b112`, Europe/Vienna days). Not possible in MeshBoard and listed in the
  docs: widget-level time window, storable current day/month filter, stale marking, time of a rollup maximum. The
  runbook names the reduced Replace re-import of the pipelines `…c04`/`…c05`, the tenant-line check of every
  `ImportRt` (bots service, `Default Tenant:`) and the update of an imported board (step 5b).
  Energy-flow diagram of the pilot (`…d101`, no longer a copy of the EnergyIQ.Base diagram): the house shows the house
  load (`Site.HouseLoad`, new runtime query `…d204`, binding `haus` in widget `…d401`), the wallbox and appliance
  nodes are gone (the pilot site has neither; they showed "0,0 kW" from their default value), and every remaining
  connection (grid, PV, battery to the house) has a grey base line that is always visible, with the coloured flow
  arrow on it above 0.05 kW. Re-import: step 5b, sub-step 2. Missing arrow heads are a MeshBoard library bug
  (`markerEnd`), fixed separately.

- AB#11172: **Loxone pipelines read with an explicit `take`** (runtime read guard, AB#10749). `GetRtEntitiesByType@1` in
  "Store Control States" (`…6008`, `Loxone/Control` by `LoxoneUuid`) and "Configure State Sync" (`…6009`,
  `LoxoneConfiguration` by well-known name) get `take: 100`. Both reads are filtered to one key and return one entity
  (a few for a duplicated Control), so nothing is cut; the guard no longer reports them as unbounded reads (41005).
  Re-import `data/_pipelines/rt-pipelines-loxone.yaml` and redeploy the data flow to apply it.

- AB#7926: **Raumtemperaturen room picker lists only the rooms of the picked site** (EnergyIQ.Base **1.3.1**). The `raum`
  selector gets `scopeSource { selectorId: standort, path Site → Building → BuildingStorey → Space }` (octo-meshboard
  AB#7893), so with Fusch picked only Fusch rooms are listed and a Firmianstraße room is cleared (the default room is a
  Firmianstraße room, so it applies only there). The board description no longer says the room does not follow the
  site. Needs a Studio build with octo-meshboard AB#7915/AB#7916. "Raum (Licht)" / "Raum (Beschattung)" no longer exist (AB#7693).

- AB#7943: **Energiebilanz gauges "Autarkie" and "Eigenverbrauchsquote"** (EnergyIQ.Base **1.3.0**). Two formula gauges
  (octo-meshboard AB#7950, widgets `…ed3` / `…ed4`, 0-100 %, no decimals) below the kWh tiles, computed from the board
  variables the tiles publish (no second set of kWh queries): *Autarkie* = 1 − `$gridImportKwh` / Verbrauch,
  *Eigenverbrauchsquote* = (`$pvEnergyKwh` − `$gridExportKwh`) / `$pvEnergyKwh`, with Verbrauch = Import − Export + PV +
  Entladen − Geladen (energy balance of the site). Clamped to 0-100; a denominator ≤ 0 gives `1 / 0`, which the gauge
  shows as "-" (never 0, never NaN). A site without battery publishes no battery variables, so the gauge shows "-" for
  Autarkie there until Studio can default an unpublished widget variable (open, see docs). The seed check now also
  requires every formula widget to reference only defined variables.
  The `DischargePower` computed column of the BatteryStorageArchive uses `coalesce` (AB#8060):
  `if(coalesce(chargingpower, 0) < 0, -chargingpower, if(coalesce(dischargingpower, 0) > 0, dischargingpower, 0))`, so
  Firmianstraße (Loxone, separate `DischargingPower`) no longer shows 0 kWh discharged. On an activated archive switch it
  with `UpdateComputedColumnFormula` (backfill). Formulas, edge cases and measurements:
  `docs/meshboard-site-selector-fit.md`, "Energiebilanz gauges".

- AB#7941: **Energie board "Energiefluss live"** (EnergyIQ.Base **1.2.0**). A process widget at the top of the board shows
  the current power of grid (+ Bezug / − Einspeisung), PV, battery (Laden, Entladen, Ladezustand), wallboxes and devices
  around the house for the picked site, in kW (de-AT) with an arrow per flow direction. New process diagram `…0d01`
  (`seed-data/ui/rt-process-diagrams-energyiq.yaml`), five runtime queries `…0a01`–`…0a05` (one binding per selector
  follower, wallboxes and devices summed per site), widget `…0b01`; the other Energie widgets moved down 9 rows. A node the
  site does not have (Fusch: battery) shows "–", never 0. Needs the Studio build with AB#7954. The seed check allows
  `System.UI/ProcessDiagram`. Layout, properties, bindings and sign conventions: `docs/meshboard-site-selector-fit.md`,
  Part 6.

- AB#7944: **Energie board "Tagesprofil – womit wird der Verbrauch gedeckt?"** (EnergyIQ.Base **1.1.0**). A stacked
  area chart (widget `…e001`) splits the site's consumption per time bucket of the board window into *direkt aus PV*
  = `max(0, $PV - $Export - $Charge)`, *aus Batterie* = `$Discharge` and *aus Netz* = `$Import`, with *PV-Erzeugung* as
  a line over the stack (formula series, octo-meshboard AB#7951/AB#7952). Operands are hidden query series on the
  AB#7925 computed columns; four new power queries `…e002`–`…e005` (ImportPower, ExportPower, ChargePower,
  DischargePower). The heatmap moved down one block. A missing operand is a gap, never 0. Waits for AB#8046 (Studio):
  0 instead of gaps for a site without battery (Fusch), fixed 15-minute buckets, wireframe colours and the dashed PV
  line. Needs the computed columns on active archives (AB#8002/AB#7997) for the grid and battery shares. Formulas,
  clamp rule and sources: `docs/meshboard-site-selector-fit.md`, Part 5.

- AB#8040: **Firmianstraße grid connection reachable from its Site.** New ExternalSpace "Netzanschluss Firmianstraße"
  (`6789a00000000000000052e8`, `ParentChild` child of Site `6789a00000000000000000a1`); GridConnection "Hausanschluss"
  (`6789a00000000000003000a1`) anchors to it via `SpaceElements`, the same site model as Fusch. Before, the
  GridConnection had no spatial anchor and no path led from the Site to it. Data prerequisite for the site comparison
  AB#7948 (blocked by AB#8039). Tenant data only (`data/bim/rt-firmianstrasse.yaml`); no blueprint, board or archive change.
  Note: `rt-firmianstrasse.yaml` is not in sync with the live energyiq tenant (e.g. Space Pset thermal values are written
  live). A full-file `ImportRt -r` therefore resets live values to the file and is not a no-op; add single entities
  with a minimal file or the entity tools instead.

- AB#7996: **EnergyIQ.Base 1.0.2** makes the install warning-free: the Eigenverbrauch KPI formula on Energiebilanz
  is `max(0, $pvEnergyKwh - $gridExportKwh)` instead of the `${...}` form, which the blueprint install read as two
  unknown blueprint variables (2 warnings on 1.0.1, value unchanged). MeshBoard evaluates both forms identically
  (`rewriteFormula`, octo-meshboard spec "rewrites ${x} and $x to safe identifiers"). The seed check now rejects
  `${name}` except blueprint variables (`${octo.*}`); README/CLAUDE.md state the rule.
  1.0.2 also completes the four computed archive columns (ImportPower/ExportPower on GridConnectionArchive,
  ChargePower/DischargePower on BatteryStorageArchive) with `Path: ''` and `Required: false`, as `AddComputedColumn`
  writes them: without them a fresh tenant could not activate those two archives (500, "Attribute value cannot be
  null ... 'Path'") and the tenant's recompute tick failed every minute. This also affected `om_importrt.ps1` on any
  fresh tenant since AB#7925. Platform part: AB#8034. The seed check now requires Path and Required on every column.

- AB#7996: **EnergyIQ.Base 1.0.1** fixes the install of 1.0.0, which failed with "RtCkTypeId 'System/Query' not found"
  on a fresh test-2 tenant: the `_trees` query used the former abstract `System/Query` type, which no longer exists in
  System 2.8.0 (the entity was missing on energyiq for the same reason). It is now a `System/SimpleRtQuery` with
  the same rtId (`seed-data/queries/_trees.yaml`); the seed check no longer allows `System/Query`. Do not install 1.0.0.

- AB#7996: **Blueprint `EnergyIQ.Base-1.0.0`.** The product content - 19 RawArchives, 14 RollupArchives, 5 MeshBoards
  (37 widgets, 33 queries), the `_trees` query and the tree navigation - ships as a blueprint
  (`src/blueprints/EnergyIQ.Base/`), published by CI after the CK step (`validate-and-publish-blueprints`: main ->
  private catalog, `r*` -> private + public, feature branches validate only). The seed files moved with `git mv`
  from `data/_general/` and `data/_queries/` into `seed-data/{archives,ui,queries}/` - one copy, rtIds unchanged, so an
  install adopts existing ImportRt content; `scripts/om_importrt.ps1` imports them from there. Dependencies:
  `EnergyIQ-[2.15.0,3.0)`, `Basic-[2.5.0,3.0)`, `Basic.Energy-[1.10.0,2.0)`, System/StreamData/UI 2.3. No pipelines,
  no site data, no adapters/configurations/secrets; the new CI check `scripts/check_energyiq_blueprint_seed.py`
  enforces it. Archive activation stays manual until AB#7991; column/rollup changes through the blueprint wait for
  AB#7997/AB#8002 and AB#7992/AB#7993. Do not install on a tenant whose active archives lack the AB#7925 computed columns (energyiq on test-2/prod-1)
  until AB#7997 + AB#8002.
  staging/prod only from an `r*` tag with Gerald's go per cluster.

- AB#7925: **Energiebilanz kWh tiles show the real energy for every site.** The six tiles are stream-data **Integral**
  queries (AggregationType 7, kW × h = kWh, `valueMultiplier: 1`) instead of SUM × 10/3600, which was right only for
  10-s simulator rows (live: grid about 2x, PV up to 3.7x, battery 7x too high). New computed archive columns (AB#4189):
  `ImportPower`/`ExportPower` on GridConnectionArchive, `ChargePower`/`DischargePower` on BatteryStorageArchive, plus
  the ingested column `DischargingPower` (live Loxone batteries write discharge separately). Einspeisung now reads the
  grid meter (selector `netz`) instead of the simulator-only PV column `GridFeedIn`; Eigenverbrauch is a formula KPI
  `max(0, PV − Einspeisung)`; query `…ec5` (SelfConsumption) is removed. KPIs publish `pvEnergyKwh`, `gridExportKwh`,
  `gridImportKwh`, `batteryChargeKwh`, `batteryDischargeKwh` for the AB#7943 gauges. Tile labels follow the wireframe
  (PV-Erzeugung, Einspeisung). `SelfConsumption`/`GridFeedIn` stay, documented as simulator-only. Activated archives
  get the columns with `AddComputedColumn` (not by re-import); "Batterie entladen" stays 0 for Firmianstraße on
  existing tenants until an ingested column can be added to an active archive (AB#7997). Existing tenants also need the
  old sign filters of `…ec7`–`…ec9` cleared once (AB#8005). Formulas, cross-check and rollout:
  `docs/meshboard-site-selector-fit.md`, "Energiebilanz kWh via Integral (AB#7925)".
- AB#7947: **EnergyIQ 2.15.0** adds two optional `Site` attributes for the site comparison (cost and CO2):
  `EnergyPrice` (Double, EUR/kWh net, energy component only — no VAT, grid fees, taxes or feed-in revenue) and
  `Co2Factor` (Double, kg CO2-eq/kWh), in the new `attributes/tariff.yaml`, both `ownership: TenantOwned` (a seed re-import or blueprint re-apply keeps
  the site admin's value; the seed value is the initial value only). No `defaultValues`: an empty attribute
  means the documented default (0.1600 EUR/kWh net = Eurostat household band DC `nrg_pc_204_c`, Austria 2025, energy and supply component, a demo reference;
  0.152 kg/kWh = Umweltbundesamt REP-0989, Austrian supply mix), see `docs/construction-kit.md`. Additive minor
  bump, no migration; dependencies resolve to `Basic-2.5.0`, `Basic.Energy-1.10.0`, `System-2.7.0` as for 2.14.0.
  RT dependency headers of both seed files now `EnergyIQ-[2.15,3.0)`.
  Demo seed values on the two Sites (Firmianstraße 0.2345, Fusch 0.1987 EUR/kWh net, both 0.152 kg/kWh).
  Rollout order: CK 2.15.0 first (catalog via CI, then update the tenant's EnergyIQ), then import
  `rt-firmianstrasse.yaml` / `rt-fusch.yaml`. test-2 via CI; staging/prod only via blueprint with Gerald's go.

- AB#7942: Energie board gets the heatmap **"Netzbezug – Stunde × Tag"**: the mean net grid power (kW) of the picked
  site per Europe/Vienna hour × day over its own window of the last 30 days (badge "Last 30 days", independent of the
  board Zeitraum), bound to the follower `netz`. The cell is `ActivePower` (signed: feed-in hours show ≤ 0), because
  `ImportPower` (AB#7925) is not live; no `ActivePower > 0` filter, because averaging only positive rows overstates the
  hour. New 1-hour rollup **`GridConnectionRollup1h`** (`…67e6b`, AVG → sum/count on GridConnectionArchive) read with
  `weightedAvg` (Σ sum / Σ count = exact hourly mean), `timestampIsBucketEnd` + `bucketWidthMinutes: 60`; query `…67e6a`
  (sorted on `window_start`), widget `…67e83`. The 5-min rollup took 5–6 s on test-2 (3.5 MB uncompressed). Needs the
  octo-meshboard heatmap options of AB#7956. Rollout: import, `ActivateArchive` + `BackfillRollup` of `…67e6b`. Unit in
  the title (the legend has no unit option). Details, DST day and the Fusch test-2 gap:
  `docs/meshboard-site-selector-fit.md` Part 4.
- AB#7693: Beschattung & Beleuchtung drops the room pickers "Raum (Licht)" / "Raum (Beschattung)" (they did not
  follow the site and showed one room). The two per-room line charts become site-wide heatmaps: light switches and
  blind movements per day x hour (count of change rows), scoped by the `leuchten` / `raffstores` followers.
- AB#7888: **EnergyIQ 2.14.0** adds the association `EquipmentMeters`: `Meter` → `TechnicalSystem`, outbound
  `MeteredEquipment` (ZeroOrOne), inbound `MeteredBy` (N) — the IFC assignment of a meter to the product it measures,
  declared once on `Meter` (2.8.0 rule). `rt-firmianstrasse.yaml` links the Stromzähler Wärmepumpe (`…3007a8`) to the
  HeatPump (`…60f1`). On **Heizung & Kühlung** the five heat-pump meter widgets (queries `…e206`–`…e20a`) drop the pin
  `…3007a8` and bind the new follower `wpzaehler` (Site → Building → BuildingStorey → Space → HeatPump → Meter via
  `MeteredBy`, 5 hops); titles back to "Wärmepumpe – …". Fusch has no heat pump: those widgets show the empty state.
  Rollout order: CK 2.14.0 first, then the RT files. `ImportRt -r` keeps omitted attributes, so the removed
  `RtIds` pins must be cleared once by GraphQL on existing tenants (steps in the PR).
- AB#7693: Beschattung & Beleuchtung, the four bar charts (Einschaltquote, Schaltvorgänge, Ø Beschattung, Brenndauer)
  showed "Widget not configured": their configs had only `valueField`, which the bar chart does not accept. Three use a
  static `series` entry now. Brenndauer uses dynamic mode (`seriesGroupField: name`, `stackedBar`), because `valueScale`
  (ms → h) applies only there (platform bug AB#7923).
- AB#7692: Energie board, table "Aktuelle Leistungen": column title "Wirkleistung (kW)" instead of "(W)".
  `ActivePower` is kW in EnergyIQ; the values were right, only the label was wrong.
- AB#7693: MeshBoards **Raumtemperaturen**, **Heizung & Kühlung** and **Beschattung & Beleuchtung** get the visible
  site selector "Standort" on `EnergyIQ/Site` (default Firmianstraße). Hidden followers walk Site → Building →
  BuildingStorey → Space to the room sensors, heat pump, storage tanks, heating pump, luminaires and blinds, and Site →
  ExternalSpace to the outdoor sensor; the tables, the outdoor and plant charts and the four light/blind bar charts
  (grouping queries) are bound to them. Pins removed: outdoor sensor `…10051a1`, Warmwasserspeicher `…64f5`. The site-scoped
  widgets need storeys at every site (Fusch: AB#7889); Fusch has no heat pump, tanks, pump or outdoor sensor, so those
  widgets show the empty state there. Open: the five heat-pump meter tiles keep the Firmianstraße
  meter pin `…3007a8` and are titled "Wärmepumpe Firmianstraße – …" until AB#7888; the room pickers are not limited to
  the picked site (platform gap). Firmianstraße changes: "Aktuelle Raumtemperaturen" lists the 18 room sensors only, the
  Warmwasserspeicher chart shows the Heizpuffer as an empty legend entry.
- AB#7889: Fusch rooms sit in the storeys UG/EG/OG (`…0a70`-`…0a72`, elevations approximate, room assignment confirmed
  by Gerald), like Firmianstraße, so both sites have the same depth Building → BuildingStorey → Space for the room
  boards (AB#7693). Runbook section 8.3.
- AB#7692: MeshBoards **Energie** and **Energiebilanz** get one visible site selector "Standort" (electrical
  DistributionSystems, picker filter `systemType = ELECTRICAL`, default Firmianstraße). Hidden followers resolve the pick
  to the grid connection, PV system, battery (two-hop path through the PV system), wallboxes, appliances and meters; every
  widget, including the runtime table "Aktuelle Leistungen" and all six Energiebilanz KPIs, is bound to its follower. A
  site without e.g. a battery shows the empty state. Firmianstraße figures no longer include Fusch rows (PV KPI, meter
  table). Requires a Studio whose octo-frontend-libraries support follower selectors, multi-hop scopes, picker
  filters and selector-bound runtime queries (AB#7719). The Energiebilanz kWh factor 10/3600 was measured against prod-1
  rows: it holds for no live site (grid rows every 5 s, PV/battery on change; kWh mostly too high) — documented in
  `docs/meshboard-site-selector-fit.md`, board description and YAML header; a correct figure needs a platform energy
  aggregation.
- AB#7697: Fusch rooms and devices in `data/bim/rt-fusch.yaml` (rtIds `6a10f05c0000000000000a20` to `…a69`), only what
  the Miniserver inventory lists: 11 Spaces (Loxone rooms) under the Fusch building, 5 room TemperatureSensors, the heat
  mixer as Valve (Mixing) with its flow TemperatureSensor, 6 ShadingDevices (blinds) and 10 Luminaires (light
  controllers); same types and roles as Firmianstraße, names end in "Fusch", EnergyIQ stays 2.13.0. The Fusch live data
  flow (`…0d03`) now also maps 22 Miniserver states read only onto them (room and mixer `tempActual`, blind `position`
  × 100, light `activeMoodsNum` → IsOn/DimmingLevel by the Firmianstraße rules) and into the TemperatureSensor,
  Luminaire and ShadingDevice archives; watch list 6 → 28 states, the 6 PV mappings unchanged. Sample extended to 29
  states. Runbook section 8: prod-1 import, redeploy, checks and rollback.
- AB#7696: Fusch Loxone live data flow rolled out on prod-1 (2026-10-30); runbook warning about `Configure State Sync`
  removed, as AB#7741 fixed it.
- AB#7741: Firmianstraße `Configure State Sync` (`67f0b00ec4ff02221e0b6009`) now loads its LoxoneConfiguration by
  well-known name `LoxoneMiniserverConfig` instead of the first configuration with a host. With the Fusch
  configuration in the same tenant (AB#7695) it could otherwise overwrite the Fusch watch list. No other pipeline used
  the "first of type" pattern.
- AB#7696: DataFlow `Fusch Loxone PV live` (`…0d03`-`…0d06` in `data/_pipelines/rt-pipelines-loxone-fusch.yaml`): PV
  string power/energy and the PV system total from the Fusch Miniserver (WebSocket, read only) onto PVString `…0a13` /
  `…0a14` and PhotovoltaicSystem `…0a12`, power rows into `PVStringArchive` and `PhotovoltaicSystemArchive`. Fixed state
  UUIDs and target rtIds (site-safe, no DataPointMappings); grid power not written (SHRDZM stays its only writer).
  Runbook section 7. Nothing is deployed by this change.
- AB#7695: Fusch Loxone inventory `docs/fusch-loxone-inventory.md` from the first discovery run on prod-1 (23 rooms,
  46 categories, 68 controls: PV, grid, wall connector, battery, rooms, heating/cooling, shading, lighting, proposed
  EnergyIQ targets; Loxone grid power = SHRDZM quantity, so not mapped) and the constructed PV state sample
  `data/samples/loxone-fusch-states.json`. Miniserver host corrected to `192.168.20.4`. Runbook: credentials are set in
  Refinery Studio on the configuration entity (no Vault), host changes need `DeployDataFlow`, reading the execution
  output via debug capture.
- AB#7695: Fusch Loxone edge adapter `Fusch Loxone Edge Adapter` (`6a10f05c0000000000000b04`, chart `octo-loxone-adapter`, hosted by
  the existing site `Fusch Edge`), LoxoneConfiguration `FuschLoxoneMiniserverConfig` (`…0b03`, host `192.168.20.10` (corrected to `192.168.20.4` later), user and
  password set at rollout, placeholders only in the repository) and the read-only DataFlow `Fusch Loxone discovery`
  (`…0d01`/`…0d02`: Miniserver structure without the identity block as execution result). Runbook for prod-1:
  `docs/fusch-loxone-runbook.md`. Nothing is deployed by this change.
- AB#7694: Fusch has the same electrical model as Firmianstraße in `data/bim/rt-fusch.yaml`: Building, DistributionSystem
  `Elektrisch Fusch`, PhotovoltaicSystem `PV-Anlage Fusch` with the strings `PV Dach String Süd` / `PV Dach String Nord`,
  ExternalSpace `Stellplatz Fusch` and ChargingStation `Tesla Wall Connector Fusch` (rtIds `6a10f05c0000000000000a10` to
  `…a16`). Existing Fusch entities unchanged; EnergyIQ stays 2.13.0.
