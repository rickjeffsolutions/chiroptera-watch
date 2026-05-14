# ChiropteraWatch
> Finally, wind farm bat acoustic surveys that don't require a PhD and a prayer to file correctly

ChiropteraWatch ingests raw ultrasonic bat detector logs, auto-classifies species by echolocation call fingerprints, and maps them directly onto turbine curtailment windows per NEPA and EU Habitats Directive requirements. Wind energy developers stop paying $60k consulting fees for someone to paste CSV exports into a Word template and call it an Environmental Impact Report. The platform auto-generates curtailment schedules, tracks seasonal roost activity buffers, and pushes filing packets directly to permitting portals before your bat consultant even finishes their coffee.

## Features
- Automatic species classification from raw ultrasonic detector output using call fingerprint pattern matching
- Supports 347 distinct Chiroptera echolocation profiles across North American and European species ranges
- Native push integration with ePlanning, EEMS, and the EU NATURA 2000 digital submission gateway
- Curtailment schedule generation locked to real-time wind speed thresholds, roost buffer zones, and seasonal activity windows — zero manual entry
- Audit-ready filing packets that a permitting officer will actually open without sending back

## Supported Integrations
Anabat Swift, Wildlife Acoustics Echo Meter, ePlanning (BLM), EEMS Portal, NATURA 2000 Gateway, EchoBase Pro, WindPRO, ArcGIS Online, TurbineIQ, NeuroSync Environmental, Salesforce (for developer project tracking), VaultBase Compliance Cloud

## Architecture
ChiropteraWatch runs as a set of loosely coupled microservices behind a hardened API gateway — ingestion, classification, curtailment scheduling, and portal submission are each independently deployable and fault-isolated. Call fingerprint classification is handled by a custom signal processing pipeline that runs inference in-process, not over a network hop, because latency here actually matters. All permit filing state and audit history is persisted in MongoDB, which handles the transactional integrity requirements of a regulated compliance workflow without complaint. Redis holds the full historical species observation record across all project sites, because fast reads on range queries are what matter at reporting time.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.