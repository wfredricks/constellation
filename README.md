# Constellation

Infrastructure, governance, and capability catalog for the twin constellation.

## What's here

| Path | Purpose |
|------|---------|
| `birthright.yaml` | The seven immutable principles every twin in this constellation is born with. |
| `infra/docker-compose.yml` | Full constellation deployment: NATS, constellation SIG, animator, commons. |
| `catalog/` | The Capability Catalog — installable extensions for personal twins. |
| `catalog/schema/capability.schema.yaml` | Schema every catalog entry must conform to. |
| `catalog/INTEGRATOR-GUIDE.md` | How to publish your capability to this catalog. |
| `catalog/capabilities/` | Published capability manifests. |

## Capability Catalog

The catalog lists capabilities that can be provisioned into personal twins. Two kinds:

- **`experience`** — adds agents, data stores, and pipelines to the Personal Twin (e.g. Dwell)
- **`domain-twin`** — registers an expert Domain Twin as a knowledge connection (e.g. AWS SA)

To publish a capability, read [`catalog/INTEGRATOR-GUIDE.md`](catalog/INTEGRATOR-GUIDE.md) and open a pull request.

## Birthright

Every twin in this constellation inherits `birthright.yaml`. These principles are immutable — they cannot be overridden, removed, or subverted by any capability or configuration.

## Published Capabilities

| ID | Kind | Version | Description |
|----|------|---------|-------------|
| [`dwell`](catalog/capabilities/dwell/manifest.yaml) | experience | 1.0.0 | Guided Learning Experience — tracks progress, connects to domain experts, detects plateaus. |
