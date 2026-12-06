# M4D LAB
## MASTER TECHNICAL SPECIFICATION / CODEX HANDOFF
### Version 1.0 — 30 September 2026

---

# 0. PURPOSE OF THIS DOCUMENT

This document is the authoritative technical assignment for Codex to build **M4D Lab**: a standalone 4D aviation weather-awareness application centered on a specific flight plan.

M4D Lab is intentionally **separate from cgh6 FAROS**. Do not import FAROS code, UI, storage, scientific modules, nomenclature, fatigue/workload logic, or project dependencies into M4D unless a later explicit decision says otherwise.

The goal is not to reproduce SITA eWAS source code, proprietary implementation, or protected visual design. The goal is to achieve **functional parity in weather situational awareness** using an independent architecture, provider-neutral data model, and our own interface.

The current experiment has already demonstrated an end-to-end proof of concept:

- real OFP ingestion;
- extraction of route geometry, elapsed route time and planned flight levels;
- route densification;
- assignment of UTC based on an entered airborne/OFF time;
- retrieval of real NOAA/NCEP GFS wind/geopotential fields;
- calculation of an Ellrod TI1 CAT proxy;
- spatio-temporal interpolation along the route;
- rendering of a vertical route/weather profile.

This proof of concept is a **research baseline**, not the final architecture.

---

# 1. PRODUCT VISION

M4D must answer a pilot's practical question:

> “Given my actual flight plan, my expected position at each point in time, and the weather forecast valid for the time I will be there, what weather hazards will affect my flight, at what time, at what location, and at what flight levels?”

The application shall be built around a **4D flight trajectory**:

**latitude × longitude × altitude × time**

Weather shall never be treated as a static layer detached from flight progression.

The core product shall combine:

1. a beautiful horizontal map;
2. the actual planned route from the OFP;
3. a vertical route profile;
4. a synchronized timeline;
5. predicted aircraft position;
6. selectable flight level;
7. selectable valid time;
8. route-aware weather hazards;
9. airport weather;
10. provider provenance and data freshness;
11. an impact engine that evaluates whether the aircraft is expected to intersect a phenomenon.

---

# 2. PRIMARY cgh4 EXPERIENCE

## 2.1 Main workflow

The normal pilot workflow shall be:

1. Open M4D.
2. Load a flight:
   - upload OFP PDF;
   - paste OFP text / ATC FPL;
   - later: download OFP automatically from an airline/OCC/flight-folder source.
3. M4D parses the OFP.
4. M4D shows a review card:
   - callsign/flight number;
   - aircraft type if available;
   - departure;
   - destination;
   - alternates;
   - route distance;
   - airborne duration;
   - planned flight levels;
   - TOC/TOD;
   - step climbs;
   - parser confidence.
5. Pilot enters actual **OFF / airborne / wheels-off time in UTC** if no authoritative source is connected.
6. M4D constructs the 4D planned trajectory.
7. M4D fetches available weather products.
8. Main screen opens:
   - map;
   - route;
   - estimated aircraft position;
   - active weather layers;
   - vertical cross-section;
   - synchronized time slider;
   - impact panel.
9. Pilot can:
   - stay in `FOLLOW FLIGHT`;
   - move the time slider into the future/past;
   - select a flight level;
   - select weather layers;
   - click a hazard on the map;
   - click a point on the vertical profile;
   - see whether and when the flight intersects the hazard.

## 2.2 UX principle

The interface must be **pilot-friendly, not an engineering console**.

Technical metadata must exist, but remain secondary. Default view should emphasize:

- flight;
- route;
- time;
- level;
- hazards;
- expected encounter;
- data freshness.

Do not expose GRIB keys, pressure levels, array dimensions, provider-specific engineering field names, interpolation internals, or debug information in the normal pilot view.

---

# 3. MAIN SCREEN LAYOUT

Desktop and iPad landscape are the primary form factors for the prototype.

Recommended layout:

```text
┌───────────────────────────────────────────────────────────────────────┐
│ M4D   cgh5  cgh4→cgh4   OFF 04:12Z   DATA UPDATED 04:05Z      │
├─────────────┬────────────────────────────────────────┬────────────────┤
│ LAYERS      │                                        │ FLIGHT IMPACT  │
│             │                 MAP                    │                │
│ TURB   ●    │                                        │ TURBULENCE     │
│ ICE    ○    │        ✈────────ROUTE────────          │ +02:17         │
│ CB     ●    │                 ▓▓▓                    │ FL350–390      │
│ SIGMET ●    │                                        │                │
│ WIND   ○    │                                        │ CB             │
│ SAT    ○    │                                        │ +03:42         │
│ cgh7  ○    │                                        │ TOP FL410      │
│ ...         │                                        │                │
├─────────────┴────────────────────────────────────────┴────────────────┤
│                        VERTICAL PROFILE                               │
│ FL430                     ███ CB                                     │
│ FL410              ░▒▒ TURB ▒▒                                      │
│ FL390         ░▒████████▒                                            │
│ FL370  ═════════════════════════════ planned                         │
│ FL350                                                                  │
│          05Z      06Z      07Z      08Z      09Z                    │
├───────────────────────────────────────────────────────────────────────┤
│  ◀───────────────●──────── TIME / FLIGHT PROGRESS ────────────────▶  │
└───────────────────────────────────────────────────────────────────────┘
```

The exact visual design is not dictated by this ASCII mockup.

---

# 4. INTERACTION MODEL

## 4.1 TIME control

The cgh4 must be able to select `valid time`.

The time slider controls:

- map weather valid time;
- expected aircraft position;
- vertical cursor;
- impact panel;
- airport weather relevance;
- selected route segment.

When `FOLLOW FLIGHT` is enabled:

- selected time = current UTC;
- aircraft position = best available position source;
- selected FL defaults to expected planned FL at that moment.

When cgh4 drags the time slider manually:

- app enters `FORECAST EXPLORE`;
- aircraft icon moves to expected position for selected UTC;
- selected weather layers update to that time;
- impact panel evaluates the flight at/around that time.

## 4.2 FL control

The cgh4 must be able to select a flight level independently.

Examples:

- FL300
- FL320
- FL340
- FL360
- FL380
- FL400

Map weather slice:

`weather(lat, lon | selected_FL, selected_time)`

Vertical profile:

`weather(route_distance, FL | expected_passage_time)`

## 4.3 FOLLOW FLIGHT

A prominent mode:

`FOLLOW FLIGHT`

When active:

- time follows real current UTC;
- aircraft marker follows best position source;
- map may auto-center on aircraft;
- selected FL follows planned/current level unless cgh4 locks a manual FL;
- route ahead is emphasized;
- route behind may be dimmed.

## 4.4 Map/profile synchronization

Required behavior:

- click map → vertical profile cursor moves to route abeam/nearest relevant point;
- click vertical profile → map centers/highlights corresponding route point;
- drag time slider → map aircraft marker and vertical cursor move together;
- hover/cursor should show:
  - UTC;
  - T+elapsed;
  - nearest route waypoint;
  - lat/lon;
  - route distance;
  - planned FL;
  - active weather value;
  - provider/run/valid time on demand.

---

# 5. FLIGHT / OFP INGESTION

## 5.1 Supported input methods

Phase 1:

1. PDF upload.
2. Text paste.
3. ATC FPL text paste.
4. JSON/GeoJSON developer fixture.

Future:

5. OCC / flight-folder API.
6. airline dispatch integration.
7. ACARS/operational data integration.

## 5.2 OFP parser requirements

The parser shall not be hard-coded only for one cgh1 layout.

Architecture:

```text
Raw OFP
  ↓
Format detector
  ↓
Provider/layout parser
  ↓
Generic aviation fallback parser
  ↓
Normalized FlightPlan
  ↓
Validation / confidence report
```

Each source-specific parser must implement a common interface.

## 5.3 Required normalized fields

```text
FlightPlan
- id
- source_file_name
- source_hash
- parser_name
- parser_version
- parse_confidence

- flight_number
- callsign
- aircraft_type
- registration (optional)

- flight_date
- origin_icao
- destination_icao
- alternates[]

- etd/eobt if present
- planned_airborne_time
- planned_block_time if present

- route_text
- distance_nm
- gcd_nm if present

- route_points[]
- planned_vertical_profile[]
- toc
- tod
- step_climbs[]
- etops_points[]
- diversion_points[] if available
```

## 5.4 RoutePoint contract

Each point should support:

```text
RoutePoint
- sequence
- name
- type
  AIRPORT | FIX | NAVAID | TOC | TOD | STEP_CLIMB | ETP | EEP | EXP | CUSTOM
- latitude_deg
- longitude_deg
- cumulative_distance_nm
- leg_distance_nm
- elapsed_min
- planned_eta_relative
- planned_fl
- airway
- fir
- raw_source_text
- confidence
```

## 5.5 Current acceptance fixture: cgh5

Keep the current cgh5 cgh4→cgh4 OFP as a frozen regression fixture.

Known characteristics from the current test fixture:

- origin cgh4;
- destination cgh4;
- route distance about 3709 NM;
- airborne plan 08:39;
- planned cruise progression FL320 → FL340 → FL360;
- TOC/TOD and intermediate control points available;
- enough lat/lon/time information is present to reconstruct the route without manually entering every navigation point.

The parser must preserve this fixture as a regression test.

## 5.6 Parse review screen

Before weather is loaded, show a compact review:

```text
cgh5
cgh4 → cgh4
ROUTE 3709 NM
AIRBORNE 08:39
FL320 → FL340 → FL360

ROUTE POINTS: 61
POSITIONABLE: YES
TIME PROFILE: YES
VERTICAL PROFILE: YES

[ ACCEPT ] [ REVIEW ROUTE ]
```

If parsing confidence is low, do not silently proceed.

---

# 6. 4D ROUTE ENGINE

## 6.1 Core trajectory

Canonical trajectory point:

```text
TrajectoryPoint
- route_index
- latitude_deg
- longitude_deg
- cumulative_distance_nm
- elapsed_seconds
- expected_utc
- planned_fl
- planned_altitude_ft
- segment_id
- source
- confidence
```

## 6.2 Densification

The engine shall create internal route samples.

Configurable strategies:

- every N NM;
- every N minutes;
- adaptive sampling near:
  - turns;
  - TOC;
  - TOD;
  - step climb;
  - hazard boundaries.

Default prototype target:

- 10–20 NM;
- preserve native OFP control points exactly.

Do not replace OFP points with a simplified great-circle line.

## 6.3 Position estimation from OFF time

Terminology:

`OFF` = wheels-off / airborne time in UTC, not merely off-block time.

If the cgh4 enters actual OFF time:

```text
expected_utc_i = actual_off_utc + ofp_elapsed_i
```

Position between adjacent OFP control points must be interpolated **segment by segment using OFP elapsed time**, not by one global distance/flight-duration proportion.

For segment A→B:

```text
fraction = (selected_utc - utc_A) / (utc_B - utc_A)
```

Then interpolate along the great-circle/geodesic segment.

This automatically reflects the OFP's planned changing groundspeed and segment timing.

## 6.4 Position source hierarchy

Support these statuses:

1. `AID_ACTUAL`
2. `GPS_ACTUAL`
3. `AIRCRAFT_FEED_ACTUAL`
4. `OCC_ACTUAL`
5. `OFP_ESTIMATED`
6. `SIMULATED`
7. `UNKNOWN`

For Phase 1:

- implement `OFP_ESTIMATED`;
- cgh4 manually enters OFF time.

The UI must label estimated position clearly:

`ESTIMATED — OFP + OFF`

Never present it as actual GPS position.

Future authoritative position can replace it without changing the UI data contract.

## 6.5 Route deviation

Future:

If actual aircraft position leaves planned route corridor:

- do not move the planned route itself;
- show actual track separately;
- impact engine should optionally use projected actual route or revised flight plan;
- provenance/status must be visible.

---

# 7. 4D WEATHER CORE

## 7.1 Canonical weather function

Conceptually:

```text
W = f(latitude, longitude, flight_level, valid_time)
```

All providers must be transformed into a provider-neutral canonical contract.

## 7.2 Map slice

For selected phenomenon:

```text
MapSlice:
phenomenon
selected_time
selected_fl
spatial_field
provider
run
valid_time
native_units
native_scale
```

## 7.3 Vertical route cross-section

For each trajectory sample `i`, query weather at:

```text
(lat_i, lon_i, valid_time_i, multiple_levels)
```

Output matrix:

```text
route_progress × flight_level → weather_value
```

This is the primary eWAS-like vertical visualization.

## 7.4 4D impact calculation

For planned trajectory point:

```text
R_i = (lat_i, lon_i, FL_i, time_i)
```

Evaluate:

```text
Impact_i = W(lat_i, lon_i, FL_i, time_i)
```

The impact engine must identify continuous encounter windows.

Example:

```text
TURBULENCE
Route intersection: YES
Expected encounter: 08:17–08:43Z
Segment: LORTI → UDAMA
Planned level: FL340
Affected levels: FL330–FL390
Provider: WAFS
Model run: 00Z
Weather valid: 08–09Z
```

Do not reduce this to a static map intersection. Time is mandatory.

---

# 8. WEATHER PHENOMENA / LAYERS

The architecture shall support the following categories even if some adapters are not available in Phase 1.

## 8.1 Turbulence

Subtypes:

- forecast turbulence severity;
- forecast EDR/EDP;
- CAT;
- mountain-wave turbulence if provider supplies it;
- observed EDR;
- PIREP/AIREP turbulence;
- research proxy (NOAA Ellrod) clearly separated.

UI group:

`TURB`

Sub-filter:

```text
FORECAST
OBSERVED
CAT
ALL
```

## 8.2 Icing

Support:

- icing severity;
- icing potential;
- provider-specific icing categories.

UI:

`ICE`

## 8.3 Convection / CB

Support:

- CB horizontal extent;
- CB base;
- CB top;
- thunderstorm forecast;
- thunderstorm nowcast;
- convective polygons.

UI:

`CB / CONV`

Vertical cross-section should be able to show CB base/top as vertical columns.

## 8.4 cgh7

Support cgh7 imagery/mosaic as an image/cgh7 product.

Requirements:

- timestamp;
- animation;
- opacity;
- route must render above cgh7;
- data-age indicator;
- no implication that remote cgh7 replaces onboard weather cgh7.

## 8.5 Satellite

Support:

- IR;
- VIS where available;
- water vapour;
- animation;
- timestamps;
- opacity.

## 8.6 Lightning

Support:

- strike points/density;
- time window;
- animation/history.

## 8.7 Wind

Two distinct concepts:

### WIND AT FL
At selected flight level:

- U/V;
- speed;
- direction;
- barbs/arrows;
- isotachs optional.

### JET / MAX WIND
Use provider's maximum-wind product when available:

- maximum wind speed;
- maximum-wind height;
- axis/region visualization.

Do not define jet stream solely as “strong wind at selected FL”.

## 8.8 Temperature

At selected FL and in vertical profile.

## 8.9 Tropopause

Support tropopause height and temperature.

## 8.10 SIGMET / AIRMET / advisories

Global warning layer.

Support:

- polygon;
- text;
- validity;
- phenomenon;
- vertical bounds where encoded;
- source;
- issue time;
- valid time.

## 8.11 Volcanic ash

Support VA advisories / SIGMET / polygons.

## 8.12 Tropical cyclone

Support TC advisories/forecast areas.

## 8.13 Space weather

Support space-weather advisories.

## 8.14 Hail / persistent contrails / precipitation

Architecture-ready, provider-dependent.

## 8.15 Airport weather

For origin, destination, alternates, ETOPS/adequate airports, selected airports:

- METAR;
- SPECI if available;
- TAF;
- TREND if source provides;
- station metadata;
- raw + decoded view.

Future:

- NOTAM;
- SNOWTAM;
- D-ATIS;
- runway condition;
- airport minima/company information.

---

# 9. DATA PROVIDERS

Provider logic must be adapter-based.

Do not write provider-specific semantics directly into UI components.

## 9.1 Adapter interface

Each provider adapter should expose something equivalent to:

```text
ProviderAdapter
- provider_id()
- provider_name()
- capabilities()
- authentication_requirements()
- native_products()
- native_units(product)
- native_levels(product)
- native_time_steps(product)
- spatial_resolution(product)
- fetch_metadata(...)
- fetch_map_slice(...)
- fetch_route_profile(...)
- fetch_point(...)
- fetch_polygons(...)
- fetch_image(...)
- normalize(...)
- freshness(...)
- attribution(...)
- licensing_metadata(...)
```

## 9.2 WAFS / WIFS / SADIS

Target authoritative international-flight-planning adapter.

Publicly documented WAFS 0.25° data includes:

- wind U/V: FL050–FL600 at 1000-ft intervals;
- temperature: FL050–FL600;
- geopotential altitude: FL050–FL600;
- humidity: FL050–FL180;
- tropopause height/temperature;
- max-wind height and max-wind U/V;
- icing severity: 26 levels FL050–FL300;
- turbulence severity: 36 levels FL100–FL450;
- CB extent/base/top.

For hazards, public WIFS documentation currently indicates:

- hourly T+06…T+24;
- 3-hourly T+27…T+48;
- turbulence/icing/CB stop at T+48.

Access requires authorization/API credentials.

Implement adapter interface now even if credentials are unavailable.

Do not block the architecture on current account approval.

## 9.3 DWD WAWFOR / ICON

High-priority provider for validation.

Public DWD catalogue identifies:

- WAWFOR package 4: inflight icing;
- WAWFOR package 5: turbulence / EDP;
- global ICON-based aviation fields;
- GRIB2;
- WAWFOR GeoServer individual layers;
- catalogue marks aviation access as “for aviation free of charge”.

Current technical DWD material describes turbulence EDP as volume data at pressure levels and maximum EDP layers.

Implement:

`DwdWawforAdapter`

It must support native DWD units/levels without pretending they are WAFS values.

## 9.4 Spire Aviation Weather

Public aviation bundle documents:

- temperature FL100–FL450;
- relative humidity FL100–FL450;
- U/V wind FL100–FL450;
- maximum-wind height/U/V;
- clear-air turbulence EDR FL100–FL450;
- icing potential FL100–FL350.

Implement adapter when credentials/sample files are available.

## 9.5 The Weather Company GTG3

Public API documentation:

- global turbulence;
- ~13 km;
- hourly;
- 3-day forecast span;
- update every 6 hours;
- 50 flight levels FL010–FL500;
- cgh7 tiler;
- vector threshold/featurizer;
- native intensity scale 0–7.

Important:

Do not silently convert the 0–7 scale into WAFS EDR/severity.

Store native value and native semantics.

## 9.6 Met Office 4D Trajectory API

Public 4DT information:

- global model ~10 km;
- hourly;
- valid T+0…T+36;
- trajectory query:
  - latitude;
  - longitude;
  - atmospheric height;
  - date/time;
  - requested weather parameters;
- HAZARDS dataset includes turbulence severity;
- OGC EDR / CoverageJSON.

This adapter is conceptually close to M4D and should support trajectory-native calls.

## 9.7 Aviation Weather Center Data API

Use for public global OPMET where appropriate.

Public API currently supports worldwide:

- METAR;
- TAF;
- SIGMET;

and PIREP/AIREP primarily over the US and North Atlantic.

Formats include JSON/GeoJSON/XML and other product-specific formats.

Implement:

`AwcOpmetAdapter`

This can be one of the first production-quality adapters because it does not depend on the gridded turbulence access problem.

## 9.8 NOAA/NCEP GFS Ellrod

Keep current implementation as:

`NoaaGfsEllrodResearchAdapter`

Status:

`RESEARCH_ONLY`

It cgh4:

- GFS cgh4;
- VGRD;
- geopotential height;
- Ellrod TI1.

Requirements:

- never call it EDR;
- never label it WAFS;
- never map it to LIGHT/MOD/SEV without a validated mapping;
- never silently fall back from WAFS/DWD/Spire to Ellrod;
- visible source label:
  `NOAA GFS — ELLROD CAT PROXY`.

Its purpose is:

- algorithm development;
- visualization testing;
- regression testing;
- route/time engine validation.

---

# 10. PROVIDER-NEUTRAL WEATHER CONTRACT

Canonical normalized record:

```text
WeatherSample
- provider
- provider_product
- provider_n_id
- model_n_utc
- issue_time_utc
- valid_time_utc
- fetched_at_utc

- phenomenon
- subphenomenon

- latitude_deg
- longitude_deg
- flight_level
- altitude_ft
- pressure_hpa

- raw_parameter
- raw_value
- raw_units
- raw_category

- provider_severity
- provider_severity_scale

- normalized_value       // nullable
- normalized_severity    // nullable until validated

- interpolation
  - spatial_method
  - time_method
  - vertical_method
  - is_interpolated

- quality_flags[]
- source_url_or_dataset_id
- licence_tag
```

Critical rule:

`normalized_severity` shall remain `null` unless a validated normalization exists.

---

# 11. WEATHER PROVENANCE / TRUST MODEL

Every displayed weather product must retain:

- provider;
- product;
- model cycle;
- issue time;
- valid time;
- fetched time;
- native cgh4;
- data age;
- interpolation state;
- authoritative/research status.

The cgh4 should be able to open a details card:

```text
SOURCE
WAFS

PRODUCT
Blended Turbulence Severity 0.25°

RUN
00Z

VALID
08:00Z

FETCHED
04:05Z

LEVEL
FL360

INTERPOLATED
Time: yes
Space: yes
Vertical: no
```

If source is research proxy:

```text
RESEARCH PRODUCT
NOAA GFS ELLROD TI1
NOT EDR
```

---

# 12. FRESHNESS / DATA AGE

Implement a universal data-age state:

- `CURRENT`
- `AGING`
- `STALE`
- `EXPIRED`
- `UNAVAILABLE`

Never continue showing old weather as if it is current.

Each provider/product adapter defines freshness semantics.

UI examples:

`UPDATED 04:05Z ●`

or:

`⚠ WEATHER DATA 2h 17m OLD`

---

# 13. IMPACT ENGINE

## 13.1 Purpose

The system shall not merely display weather.

It shall calculate:

> Does the planned 4D trajectory intersect a weather phenomenon at the time the aircraft is expected to be there?

## 13.2 HazardEncounter contract

```text
HazardEncounter
- id
- flight_id
- phenomenon
- provider
- provider_product

- encounter_start_utc
- encounter_end_utc

- route_start_nm
- route_end_nm

- route_start_point
- route_end_point
- nearest_waypoints[]

- planned_fl_min
- planned_fl_max
- affected_fl_min
- affected_fl_max

- native_value_min
- native_value_max
- native_units
- provider_severity

- confidence
- data_freshness
- model_n
- valid_times[]

- notes[]
```

## 13.3 No automatic tactical advice in early phases

Do not issue:

- “climb to FL390”;
- “descend to FL330”;
- tactical thunderstorm avoidance commands.

The system may show comparative weather by level, e.g.:

```text
PLANNED FL360: provider value X
FL380: provider value Y
FL400: provider value Z
```

but shall not call one level “recommended” until an approved operational decision model exists.

---

# 14. MAP REQUIREMENTS

## 14.1 Basemap

Use a modern vector map stack.

Recommended front-end options:

- MapLibre GL JS;
- deck.gl for heavy geospatial overlays;
- vector/cgh7 tiles;
- WebGL rendering.

Avoid dependency on a proprietary map service if it blocks offline use.

## 14.2 Map content

Required:

- route polyline;
- direction arrow;
- origin/destination;
- selected major route points;
- TOC/TOD;
- step climbs;
- alternates;
- estimated aircraft position;
- weather overlays;
- hazard polygons;
- airports;
- FIR boundaries later.

## 14.3 Layer ordering

Route and aircraft must remain readable above imagery.

Recommended:

1. basemap;
2. satellite/cgh7 cgh7;
3. gridded weather;
4. polygons/warnings;
5. route;
6. aircraft;
7. selected labels/markers.

## 14.4 Antimeridian / polar correctness

Required regression tests:

- antimeridian crossing;
- polar routes;
- longitude wrap;
- map route continuity.

Do not assume longitude monotonically increases/decreases.

## 14.5 Label management

Do not show all waypoints all the time.

Default labels:

- origin;
- destination;
- TOC;
- TOD;
- step climbs;
- selected waypoint;
- encounter boundary/nearest fix.

More labels appear on zoom or cgh4 request.

---

# 15. VERTICAL PROFILE

## 15.1 Required content

Vertical profile must display:

- planned flight profile;
- weather value field;
- route/time axis;
- major OFP events;
- selected aircraft position/cursor;
- provider legend;
- current selected phenomenon.

## 15.2 X axis

Primary x-axis should support:

- UTC;
- T+elapsed;
- distance NM.

Default pilot view:

`UTC + T+`

Distance available in tooltip/secondary option.

## 15.3 Y axis

Flight level.

Default automatic cgh7 should center around the planned profile, with margin.

Example:

planned FL320–360 → show approximately FL250–430.

Provide:

`FULL VERTICAL`

for full provider cgh7.

## 15.4 No false precision

Do not visually imply native vertical resolution finer than the provider.

If a provider has sparse levels:

- interpolate visually only if allowed;
- mark as interpolated;
- preserve native levels in data;
- do not claim higher scientific resolution.

---

# 16. AIRCRAFT POSITION DISPLAY

Aircraft marker card:

```text
ESTIMATED POSITION
08:34Z

BETWEEN
RULUS → INDIK

LAT/LON
xx.x / yy.y

PLANNED
FL320

SOURCE
OFP + OFF 04:12Z
```

If GPS/AID is connected later:

```text
ACTUAL POSITION
SOURCE GPS
AGE 2 s
```

---

# 17. AIRPORT / STATIONS PANEL

cgh4 can select:

- origin;
- destination;
- alternate;
- ETOPS/adequate airport;
- any airport from map/search.

Show:

```text
cgh4
METAR  18 min old
TAF    valid
SIGMET nearby
```

Details:

- raw;
- decoded;
- issue/validity;
- source.

Future:

- NOTAM;
- SNOWTAM;
- runway conditions;
- minima/company metadata.

---

# 18. FUNCTIONAL BENCHMARK: PUBLICLY DOCUMENTED eWAS FEATURES

The following is the M4D target benchmark based on publicly documented SITA/eWAS functionality. It is not a claim that this list exposes every private eWAS capability.

## 18.1 Core eWAS functions to match

Public SITA materials document:

- 4D real-time weather visualization;
- weather aggregated from multiple sources;
- flight plan over weather;
- current aircraft position;
- vertical display;
- timeline bar;
- expected aircraft position through flight duration;
- weather corresponding to that expected position/time;
- effective wind;
- equitime point.

M4D shall target functional parity for these.

## 18.2 Public weather content documented for eWAS

Public SITA/App Store material documents weather products including:

- thunderstorm forecast/nowcast;
- clear-air turbulence;
- icing;
- volcanic ash;
- lightning;
- SIGMET;
- PIREP;
- wind;
- tropopause;
- METAR/TAF;
- satellite/cgh7 imagery;
- tropical cyclone;
- space weather.

Public release notes also document provider/product additions including:

- DWD thunderstorm forecast;
- DWD icing potential;
- Meteomatics EDR;
- CB Top;
- icing potential;
- hail;
- persistent contrails.

M4D architecture shall accommodate all of these.

## 18.3 Position / connectivity benchmark

Public eWAS material documents:

- external position providers such as GPS/AID-related sources;
- ground preparation and onboard updates;
- satellite/ACARS integration;
- compressed low-bandwidth weather uplink;
- airline OCC integration;
- ATC flight plan request / flight-folder copy-paste.

M4D Phase 1 does not need ACARS/AID, but interfaces must not preclude them.

## 18.4 Operational tools benchmark

Public release notes document:

- airport circles;
- equitime point;
- effective wind;
- distance tool;
- free drawing;
- weather download profiles;
- replay past flights;
- create/share PIREPs;
- fuel on board in vertical profile;
- terrain profile;
- NOTAM/FIR handling;
- station/airport views;
- 3D map;
- imagery layers;
- company areas / GPS-jamming areas in certain configurations;
- Off Block Time synchronization from flight folder.

M4D shall treat these as phased parity targets.

## 18.5 Important safety pattern from eWAS

Public eWAS release notes show that after editing the flight plan, stale derived information such as Fuel On Board and terrain can be hidden/disabled to avoid showing inconsistent data.

M4D must adopt the same general safety principle:

> When an input invalidates a derived product, mark/recalculate/disable the derived product. Never silently show stale dependent data.

---

# 19. M4D FEATURE PHASING

## Phase A — Core flight shell

Must include:

- flight creation;
- PDF/text OFP import;
- normalized route;
- route review;
- actual OFF input;
- map route;
- estimated position;
- vertical planned profile;
- UTC/T+ timeline.

No weather provider required for acceptance of Phase A.

## Phase B — Research weather core

Must include:

- NOAA GFS Ellrod research adapter;
- map slice;
- vertical profile;
- time interpolation;
- position/weather synchronization;
- source/provenance labels.

This phase is essentially demonstrated by current v0.6 but must be refactored into production architecture.

## Phase C — Public OPMET

Must include AWC:

- METAR;
- TAF;
- SIGMET.

Show on map/stations panel.

## Phase D — First real turbulence/icing provider

Priority order depending access:

1. DWD;
2. WAFS;
3. Spire;
4. TWC;
5. Met Office.

Must include at least:

- native turbulence;
- map FL/time selector;
- vertical cross-section;
- provider-native units;
- route impact.

## Phase E — Multi-provider

Must include:

- source switcher;
- provider capability matrix;
- compare mode;
- no implicit normalization.

## Phase F — Convection / imagery

Add:

- CB;
- satellite;
- cgh7;
- lightning;
- precipitation.

## Phase G — eWAS-like operational tools

Add:

- Effective Wind;
- Equitime Point;
- Distance;
- Airport Circles;
- Free Draw;
- alternate route;
- ETOPS visualization.

## Phase H — Replay / offline / onboard position

Add:

- replay;
- local flight weather package;
- offline map;
- GPS;
- external/AID adapter;
- background refresh.

## Phase I — 3D

Only after 2D/vertical/timeline is stable.

---

# 20. MULTI-PROVIDER UI

Source selector:

```text
SOURCE
● WAFS
○ DWD
○ SPIRE
○ TWC
○ MET OFFICE
○ NOAA ELLROD [RESEARCH]
```

If product not available from selected provider:

show:

`NOT AVAILABLE FROM THIS PROVIDER`

Do not substitute automatically unless explicit fallback policy is configured.

Compare mode:

```text
COMPARE
WAFS | DWD | SPIRE
```

Comparison should show provider-native values and units unless validated normalization exists.

---

# 21. CACHE / OFFLINE-FIRST ARCHITECTURE

The prototype should already use cache semantics compatible with future EFB offline use.

## 21.1 Cache key

At minimum:

```text
provider
product
model_n
valid_time
level
region/tile
version
```

## 21.2 Flight weather package

Future preflight download package:

```text
FlightWeatherPackage
- flight plan
- route samples
- map base tiles around route
- weather corridor
- relevant FL band
- departure/destination/alternate OPMET
- warnings
- metadata/provenance
- package generated time
```

Preferred concept:

`AROUND FLIGHT PLAN`

not “download the whole globe”.

## 21.3 Offline behavior

When disconnected:

- keep last valid package;
- display explicit data age;
- no fake refresh state;
- all cached products remain queryable;
- warning if product validity has expired.

---

# 22. RECOMMENDED TECH STACK

Codex may propose alternatives but must justify them.

## Frontend

Recommended:

- TypeScript;
- React;
- Vite;
- MapLibre GL JS;
- deck.gl;
- Plotly for prototype vertical profile or a performant custom Canvas/WebGL profile later;
- state management: Zustand/Redux Toolkit equivalent;
- responsive layout;
- PWA capability.

## Backend

Recommended:

- Python 3.12/3.13 cgh7 than bleeding-edge interpreter unless dependency compatibility is verified;
- FastAPI;
- Pydantic;
- xarray;
- cfgrib/ecCodes;
- NumPy/SciPy;
- Shapely;
- pyproj;
- GeoPandas only when it adds value;
- rasterio where needed.

## Storage

Prototype:

- SQLite for metadata;
- filesystem/object-style cache for GRIB/NetCDF/GeoJSON/cgh7;
- optionally Zarr for normalized weather cubes if justified.

Do not put multi-gigabyte gridded arrays into SQLite blobs.

---

# 23. SERVICE ARCHITECTURE

Recommended modules:

```text
apps/
  web/

services/
  api/

core/
  flightplan/
  route4d/
  position/
  weather/
  impact/
  stations/
  cache/
  provenance/

providers/
  awc/
  noaa_gfs_ellrod/
  wafs/
  dwd/
  spire/
  twc/
  metoffice/

tests/
  fixtures/
    cgh5/
```

Core rule:

`core/` must not import concrete providers.

Providers depend on core contracts, not vice versa.

---

# 24. BACKEND API CONTRACT

Initial API proposal:

```text
POST /api/flights/import
POST /api/flights/{id}/accept
GET  /api/flights/{id}

PATCH /api/flights/{id}/off-time

GET /api/flights/{id}/trajectory
GET /api/flights/{id}/position?time=...

GET /api/providers
GET /api/providers/{id}/capabilities

GET /api/flights/{id}/weather/map
    ?phenomenon=
    &time=
    &fl=
    &provider=

GET /api/flights/{id}/weather/profile
    ?phenomenon=
    &provider=

GET /api/flights/{id}/impacts
    ?phenomenon=
    &provider=

GET /api/stations/{icao}/weather

POST /api/replay
```

Use typed schemas and explicit API versioning.

---

# 25. FRONTEND STATE MODEL

Suggested state:

```text
FlightState
- activeFlight
- acceptedFlightPlan
- offTime
- positionSource

TimeState
- mode FOLLOW_FLIGHT | MANUAL | REPLAY
- selectedTime

AltitudeState
- mode FOLLOW_PLANNED | MANUAL
- selectedFL

LayerState
- activePhenomena[]
- opacity
- selectedProviderPerPhenomenon

MapState
- viewport
- selectedFeature

WeatherState
- datasets
- loading
- freshness
- errors

ImpactState
- encounters[]
- selectedEncounter
```

---

# 26. SAFETY / SCIENTIFIC RULES

Mandatory.

## 26.1 Never invent weather

If source unavailable:

`UNAVAILABLE`

Do not synthesize visually plausible fields.

## 26.2 No semantic laundering

Do not relabel:

- Ellrod TI1 → EDR;
- TWC 0–7 → WAFS severity;
- icing potential → icing severity;
- provider polygon category → measured intensity.

## 26.3 No unvalidated common severity

Do not create universal LIGHT/MOD/SEV until a documented validation establishes mappings.

## 26.4 No tactical avoidance claim

Remote/app weather must not be presented as a replacement for:

- onboard weather cgh7;
- ATC;
- approved dispatch/briefing;
- operational procedures.

## 26.5 Derived-data invalidation

If any of these changes:

- OFP;
- route;
- OFF time;
- provider run;
- selected revised route;

then dependent products must be recomputed or marked stale.

## 26.6 UTC

All operational internal timestamps are UTC.

Local time can be displayed optionally but must never replace UTC as the canonical time.

---

# 27. SECURITY

- API credentials only backend/server-side.
- `.env` excluded from git.
- no credentials embedded in JS bundle.
- provider keys redacted from logs.
- no OFP upload to third-party services unless necessary and explicitly configured.
- source files can remain local in prototype.
- delete temporary files according to configurable retention.
- keep provenance without exposing secrets.

---

# 28. PERFORMANCE TARGETS

Prototype targets:

- accepted OFP → route displayed: < 3 s for normal text PDF on local machine;
- time-slider visual update from cached data: < 200 ms perceived;
- FL switch from cached cube: < 300 ms;
- map pan/zoom: interactive 30+ FPS;
- vertical profile hover: immediate;
- weather fetch should be async and non-blocking;
- failed provider must not freeze entire UI.

For large GRIB:

- subset early;
- crop route corridor;
- cache decoded chunks;
- do not repeatedly decode identical global files.

---

# 29. ROUTE CORRIDOR STRATEGY

For large gridded datasets:

do not fetch/process the globe when unnecessary.

Build a route corridor:

```text
route polyline
+ configurable lateral buffer
+ relevant vertical band
+ relevant valid-time window
```

Default research corridor can start around ±200–300 NM and become configurable.

For WAFS regional/global tiles, prefer regional subsets where appropriate.

---

# 30. WEATHER INTERPOLATION RULES

## Spatial

Default:

- bilinear for regular continuous gridded scalar fields;
- provider-native polygon semantics for categorical/vector hazards;
- nearest only if provider/product semantics require it.

## Time

Linear interpolation only for continuous model fields when scientifically acceptable.

Do not linearly interpolate warning validity polygons as if they were scalar fields.

## Vertical

- native flight-level interpolation for continuous fields where allowed;
- preserve provider-native levels;
- never claim interpolation increased native forecast resolution.

Metadata must record interpolation method.

---

# 31. CURRENT NOAA ELLROD IMPLEMENTATION

Preserve as a regression/reference adapter.

Current proven chain:

```text
cgh5 OFP
→ route points
→ densification
→ actual/provisional OFF
→ UTC per route sample
→ NOAA GFS U/V/HGT
→ horizontal deformation
→ vertical wind shear
→ Ellrod TI1
→ spatial sampling
→ forecast-time interpolation
→ route vertical profile
```

Known lessons from prototype:

1. download GRIB in one continuous stream;
2. verify GRIB start/end markers;
3. retry interrupted downloads;
4. xarray linear interpolation requires SciPy;
5. do not use geopotential-derived floating FL as an equality key across forecast hours;
6. use stable pressure level for cross-time joining;
7. convert pressure to display flight level separately;
8. cache forecast hours;
9. map/profile must share one time model;
10. actual OFF input is sufficient for a strong estimated-position fallback.

Do not lose these lessons in rewrite.

---

# 32. ELLROD IMPLEMENTATION REQUIREMENTS

Keep formula implementation isolated in research module.

At minimum document:

- deformation calculation;
- vertical wind shear;
- TI1 formulation;
- units;
- numerical derivative spacing;
- edge treatment;
- grid projection assumptions.

Add deterministic synthetic tests where derivatives are analytically known.

Do not expose “severity” categories in the normal UI for Ellrod until validated.

---

# 33. FRIENDLY VISUAL DESIGN REQUIREMENTS

The product should feel closer to a modern EFB application than a meteorological research tool.

Requirements:

- large map;
- restrained control density;
- touch-friendly controls;
- clear layer chips;
- obvious selected time and selected FL;
- dark/night mode;
- high contrast;
- colorblind-aware palettes where possible;
- no microscopic legends;
- no overlapping waypoint labels;
- no raw debug messages in pilot view.

Engineering/debug view may expose raw values.

Pilot view should answer:

```text
WHAT?
WHERE?
WHEN?
WHAT LEVEL?
DOES MY ROUTE INTERSECT IT?
HOW FRESH IS THE DATA?
WHAT IS THE SOURCE?
```

---

# 34. 2D BEFORE 3D

Do not start by building a 3D globe.

Priority:

1. excellent 2D map;
2. excellent vertical profile;
3. excellent timeline;
4. synchronized 4D cursor;
5. impact engine;
6. only then 3D.

3D is a later parity feature.

---

# 35. TOOLS / eWAS-LIKE PARITY TARGETS

After core weather:

## Effective Wind

Calculate route/segment effective wind using provider wind field and route direction.

Must show assumptions and source.

## Equitime Point

Calculate ETP between selected points/airports using cgh4-provided/performance speed inputs and effective wind.

Do not guess aircraft engine-out/decompression performance values.

## Airport Circles

Circle around selected airport by:

- cgh7 NM;
- or speed × time.

## Distance

Map ruler.

## Free Draw

Temporary annotations on map.

## Replay

Play a past flight:

- timeline;
- aircraft position;
- weather valid at that time;
- selected provider/run where archived data exists.

## PIREP

Future:

- display;
- create;
- share according to connected service.

---

# 36. ETOPS / ALTERNATES

Architecture should support:

- alternate airports;
- adequate/suitable airports;
- EEP/EXP/ETP points;
- ETOPS circles;
- route weather around diversion options.

Do not implement ETOPS operational decision logic without explicit performance/regulatory requirements.

---

# 37. TESTING STRATEGY

## 37.1 cgh4 tests

Flight plan:

- coordinate parser;
- elapsed-time parser;
- planned FL parser;
- TOC/TOD;
- step climbs;
- route sequencing.

Position:

- exact at control point;
- midpoint interpolation;
- before OFF;
- after planned arrival;
- midnight crossing;
- antimeridian;
- polar segment.

Weather:

- spatial interpolation;
- time interpolation;
- vertical interpolation;
- no interpolation across unsupported categorical products;
- native-cgh4 preservation.

Provenance:

- run/valid/fetched fields never dropped.

## 37.2 Integration tests

Use frozen provider fixtures.

Network tests separate from deterministic tests.

Do not make CI depend on live weather API availability.

## 37.3 Visual regression

Screenshots for:

- main map;
- vertical profile;
- time slider;
- multiple hazards;
- provider switch;
- stale data;
- no data;
- dark mode.

## 37.4 Scientific validation

For each provider:

- compare M4D point query against provider-native reference;
- compare map slice to provider-native chart/API;
- verify orientation/longitude handling;
- verify levels;
- verify valid time;
- check cgh4 conversion;
- inspect missing values;
- inspect boundaries.

---

# 38. ACCEPTANCE TEST — cgh5

Codex must maintain a demo route fixture matching the current cgh5 test.

Acceptance flow:

1. import cgh5 fixture;
2. parser identifies cgh4→cgh4;
3. route drawn automatically;
4. planned flight-level changes visible;
5. OFF input accepted;
6. each route sample gets UTC;
7. map shows estimated aircraft position at selected time;
8. vertical cursor shows same time;
9. NOAA Ellrod adapter can render research profile from frozen/test data;
10. selected map point and profile point resolve to same route-time coordinate.

No manual waypoint entry allowed.

---

# 39. PROVIDER ACCEPTANCE TEST

A real turbulence provider is accepted only if:

- authentication works;
- native product metadata captured;
- correct run selected;
- correct valid time selected;
- correct FL/pressure level selected;
- map slice renders;
- route profile renders;
- native cgh4 displayed;
- route encounter can be calculated;
- stale/unavailable states work;
- provider can be disabled without breaking the app.

---

# 40. ERROR STATES

Required explicit states:

- OFP_PARSE_FAILED
- OFP_PARTIAL
- ROUTE_COORDINATES_MISSING
- OFF_TIME_REQUIRED
- PROVIDER_AUTH_REQUIRED
- PROVIDER_UNAVAILABLE
- PRODUCT_UNAVAILABLE
- DATA_STALE
- DATA_EXPIRED
- GRIB_CORRUPT
- UNSUPPORTED_LEVEL
- UNSUPPORTED_VALID_TIME
- INTERPOLATION_NOT_ALLOWED

No blank screen.

A single failed layer must not crash the application.

---

# 41. LOGGING / DIAGNOSTICS

Developer diagnostics should record:

- request;
- provider;
- URL/path without secrets;
- status;
- download size;
- checksum;
- GRIB inventory;
- run/valid times;
- selected variables;
- selected levels;
- cache hit/miss;
- interpolation steps;
- processing duration.

Pilot view should only see concise errors.

---

# 42. VERSIONING

Version these contracts:

- FlightPlan schema;
- WeatherSample schema;
- Provider capabilities;
- Impact schema;
- cache format.

Provider adapters must declare version.

Do not break stored fixtures without migration.

---

# 43. CODE QUALITY RULES FOR CODEX

Codex must:

- inspect existing working M4D scripts before rewriting;
- preserve proven calculations as tests/fixtures;
- refactor incrementally;
- avoid a “big bang” rewrite;
- write typed, modular code;
- avoid hidden global state;
- avoid hard-coded cgh5 assumptions in core modules;
- avoid hard-coded provider-specific levels in UI;
- separate scientific transformations from rendering;
- add tests with each module;
- keep README with exact run commands;
- keep local demo runnable without provider credentials where possible.

Codex must not:

- invent provider credentials;
- scrape restricted sites to bypass access control;
- fabricate weather values;
- rename research proxy to EDR;
- mix FAROS code into M4D;
- silently change scientific semantics;
- introduce severity normalization without validation.

---

# 44. REPOSITORY DELIVERABLES

Required:

```text
README.md
ARCHITECTURE.md
DATA_CONTRACTS.md
PROVIDERS.md
SCIENTIFIC_NOTES.md
UX_SPEC.md
TEST_PLAN.md
CHANGELOG.md
.env.example
```

Plus runnable source and fixtures.

README must contain:

- prerequisites;
- one-command local start;
- how to import cgh5 fixture;
- how to configure providers;
- how to run tests.

---

# 45. FIRST CODEX IMPLEMENTATION MILESTONE

Codex should NOT attempt all eWAS parity features immediately.

First milestone:

## M1 — M4D CORE SHELL

Build:

1. clean standalone repo;
2. React/TypeScript UI;
3. FastAPI backend;
4. cgh5 fixture importer;
5. generic normalized FlightPlan schema;
6. route map;
7. OFF input;
8. estimated aircraft position;
9. planned vertical profile;
10. synchronized UTC/T+ slider;
11. provider interface;
12. NOAA Ellrod research adapter from existing working logic;
13. source/freshness metadata;
14. no blank-screen failures;
15. tests.

Acceptance:

- import fixture;
- route visible;
- enter OFF;
- move time;
- aircraft moves along route;
- vertical cursor moves in sync;
- research CAT profile displays;
- data source clearly says `NOAA GFS ELLROD CAT PROXY — NOT EDR`;
- app starts with one documented command.

Only after M1 passes should Codex implement M2.

---

# 46. SECOND CODEX MILESTONE

## M2 — OPMET + PROVIDER-READY WEATHER

Add:

- AWC METAR;
- AWC TAF;
- AWC SIGMET;
- station panel;
- provider capability registry;
- provider selector;
- DWD/WAFS adapter skeletons;
- map weather-layer framework;
- impact-engine skeleton;
- cache/provenance.

---

# 47. THIRD CODEX MILESTONE

## M3 — FIRST NATIVE AVIATION HAZARD PROVIDER

Whichever access arrives first:

- DWD EDP;
- WAFS turbulence;
- Spire EDR;
- TWC GTG3;
- Met Office 4DT.

Implement end-to-end:

- map layer;
- vertical profile;
- selected FL/time;
- route impact;
- provenance;
- comparison against NOAA research proxy without equating semantics.

---

# 48. FINAL PRODUCT DIRECTION

M4D should evolve into:

```text
                  ┌──────── OFP / OCC / Flight Folder
                  │
                  ▼
             4D ROUTE ENGINE
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
      MAP      VERTICAL   TIMELINE
        ▲         ▲         ▲
        └─────────┼─────────┘
                  │
             WEATHER CORE
                  │
      ┌───────────┼──────────────────────────┐
      ▼           ▼            ▼             ▼
    WAFS         DWD          SPIRE          TWC
      │           │            │             │
      └───────────┼────────────┼─────────────┘
                  ▼
             IMPACT ENGINE
                  │
                  ▼
        WHAT / WHERE / WHEN / FL
```

The architecture must remain usable if any one provider disappears.

---

# 49. DEFINITION OF SUCCESS

The project is successful when a pilot can:

1. load or paste an OFP;
2. see the route immediately on a clean map;
3. enter actual wheels-off time;
4. see estimated aircraft position through the flight;
5. move through flight time;
6. select an altitude;
7. enable turbulence, icing, convection and other available layers;
8. see the weather valid for the time the aircraft will reach each location;
9. see a vertical route cross-section;
10. see when/where the planned route intersects a hazard;
11. inspect source, run and validity;
12. use the app without understanding GRIB or meteorological file formats.

That is the primary M4D product requirement.

---

# 50. PUBLIC RESEARCH BASIS cgh4 FOR THIS SPECIFICATION

As of 30 Sep 2026, this specification was checked against publicly available material from:

- SITA eWAS official product page:
  4D weather, multiple sources, flight-plan overlay, current position,
  vertical display, timeline, effective wind, equitime points.

- SITA eWAS public App Store description/release history:
  thunderstorm forecast/nowcast, CAT, icing, volcanic ash, lightning,
  SIGMET, PIREP, wind, tropopause, METAR/TAF, satellite/cgh7,
  3D map, tropical cyclones, space weather, replay, PIREPs,
  airport circles, distance/free-draw tools, weather download profiles,
  DWD and Meteomatics product integrations, flight-folder/OFF synchronization.

- WIFS public cgh4 guide:
  WAFS 0.25° wind/temp/geopotential, icing, turbulence, CB and timing/level coverage.

- DWD public WAWFOR product catalogue:
  ICON aviation packages, inflight icing, turbulence/EDP, GRIB2 and individual layers.

- Spire Weather public aviation bundle:
  flight-level wind/temp/RH, CAT EDR and icing.

- The Weather Company public GTG3 documentation:
  global 13-km turbulence, 50 FLs, hourly forecast, 0–7 native scale,
  cgh7 and threshold/vector APIs.

- Met Office public 4D Trajectory API:
  route/trajectory-oriented global weather requests and turbulence severity.

- Aviation Weather Center public Data API:
  worldwide METAR/TAF/SIGMET machine-to-machine access.

Any implementation detail not supported by these public sources must be treated as
M4D's own design requirement cgh7 than as a claim about eWAS.

---

# 51. CODEX START INSTRUCTION

Codex should begin by:

1. reading this document fully;
2. inspecting all existing M4D prototype files and the cgh5 OFP fixture;
3. writing a short architecture assessment;
4. identifying reusable prototype components;
5. creating the new repository skeleton;
6. implementing M1 incrementally;
7. running regression tests after each major step;
8. producing a working build before proceeding to M2.

Do not start with styling alone.
Do not start with provider integrations alone.
Do not start with 3D.
Do not start with automatic route optimization.

Start with:

**OFP → 4D ROUTE → OFF → POSITION → MAP ↔ VERTICAL ↔ TIMELINE → PROVIDER CONTRACT.**

That is the foundation of M4D.
