# Sovereign Health Evidence Platform

**Status: architecture reference and local integration scaffold.** A multi-cloud clinical evidence design exploring Azure identity and compute, AWS evidence storage and auditable data lineage. Do not ingest real patient data or deploy this scaffold as a clinical system.

![Architecture reference](./architecture-diagram.png)

## Engineering decisions
- Separate raw evidence from validation and curated records to support traceability and replay.
- Evaluate immutable storage and managed identities in a disposable environment before relying on them.
- Multi-cloud reduces dependence on one provider but introduces identity, networking, cost and operational complexity.

## Local exploration
The Compose file starts local emulators and development identity services. It does not deploy the full multi-cloud architecture. Inspect configuration first, use only synthetic data, and stop the services when finished:

```bash
docker compose config
docker compose up -d
docker compose down
```

The backend and infrastructure directories include incomplete scaffolding. No end-to-end compliance, clinical availability, failover, or security certification is asserted. Do not run Terraform apply against real accounts without a reviewed plan, budget and authorization.

## Next validation
Implement and test ingestion and authorization, demonstrate evidence integrity, verify identity federation, and test backup/restore and access isolation. Review [security guidance](SECURITY.md).
