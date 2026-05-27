# CortègeNav
> Finally, someone fixed funeral procession routing and it was me, this weekend.

CortègeNav orchestrates multi-vehicle hearse convoys in real time, handling police escort scheduling, traffic signal preemption requests, and interment appointment synchronization across cemetery booking APIs. It ingests live municipal traffic feeds and reroutes processions mid-convoy when road conditions change, because nothing is worse than a hearse stuck in construction. This is the operations backbone that every funeral home chain in a 50-mile radius is about to desperately need.

## Features
- Real-time convoy position tracking with sub-second vehicle state reconciliation
- Supports processions of up to 47 vehicles with dynamic lead/follow gap enforcement
- Native integration with LifeLink Cemetery Scheduling API and MortSoft funeral home ERP
- Traffic signal preemption request submission to municipal traffic management systems
- Automatic rerouting engine that respects active interment appointment windows. No delays. No exceptions.

## Supported Integrations
HERE Traffic, TomTom Routing API, LifeLink Scheduling, MortSoft ERP, ProcessionIQ, Salesforce Service Cloud, CivicSignal Municipal API, GraveReserve, Twilio, CortegeSync Pro, PagerDuty, EscortOps

## Architecture

CortègeNav runs as a set of loosely coupled microservices — convoy orchestration, signal preemption, route arbitration, and cemetery sync each own their lane. Vehicle telemetry is written to MongoDB for its flexible document model, which handles the inconsistent shape of municipal traffic feed payloads better than anything else I evaluated. Redis handles long-term convoy session state between legs of a multi-day repatriation route. The whole thing sits behind a thin API gateway that funeral home dispatchers hit from a hardened React dashboard I built in the same weekend.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.