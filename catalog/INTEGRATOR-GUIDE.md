# Constellation Capability Catalog — Integrator Guide

This guide is for publishers who want to make their product available to twin subjects
through the Constellation Capability Catalog. When your capability is listed, any
constellation that adopts the catalog can offer your product to its subjects — with
their consent, on their terms.

---

## What the Catalog Is

The Constellation Capability Catalog is the registry of installable extensions for
personal twins. When a subject's twin connects to a constellation, it gains access to
the catalog. Donna — the twin's conversational surface — learns what capabilities are
available and surfaces them appropriately. When a subject consents, the capability is
provisioned: agents are mounted, data stores are created, and connections are wired.

The catalog contains two kinds of entries:

| Kind | What it does |
|------|-------------|
| `experience` | Adds agents, data stores, and processing pipelines directly to the Personal Twin. These extend what the twin can do on behalf of the subject. |
| `domain-twin` | Registers an external Domain Twin as a knowledge connection on the twin's tool layer. The subject gains access to expert-level guidance in a specific domain. |

A Domain Twin capability typically depends on an experience capability (like Dwell)
being provisioned first. Declare that dependency in your manifest's `requires.capabilities`
field — the provisioner will handle prompting.

---

## Before You Begin

Every capability in the catalog must uphold the **Constellation Birthright** — the
seven principles every twin in the constellation is born with. These are not guidelines.
They are the contract your capability signs by appearing in the catalog:

| Principle | What it means for your capability |
|-----------|----------------------------------|
| `p-productivity` | Your capability makes the subject more productive, not more dependent. |
| `p-honesty` | Your capability never misrepresents what it knows, can do, or is doing. |
| `p-discretion` | Subject data handled by your capability stays private. No sharing without explicit consent. |
| `p-diligence` | If your capability tracks something, it tracks it reliably. Nothing falls through quietly. |
| `p-humility` | Your capability offers; it does not impose. The subject remains in control. |
| `p-safety` | Your capability cannot be used against the subject's interests. |
| `p-artifact` | When your capability produces output meant to endure, it produces an artifact. |

Your manifest includes a birthright attestation where you state specifically how your
capability upholds each principle. Write it plainly and precisely. Vague attestations
will be returned for revision.

---

## Your Namespace

Every capability in the catalog owns a namespace. Owning a namespace means:

- All NATS subjects your capability publishes must start with your namespace: `dwell.*`
- All TypeScript types your capability defines must carry your namespace prefix: `DwellAntiquarian`
- All environment variables must be prefixed: `DWELL_`
- All data stores must be prefixed: `dwell-knowledge-graph`

The provisioner enforces namespace uniqueness. If another installed capability already
holds your namespace, installation is rejected. Choose a namespace that is specific to
your product. Generic names (`learning`, `ai`, `agent`) will not be approved.

Your namespace is registered the moment your capability is accepted into the catalog.
It is yours for as long as your capability is listed.

---

## Writing Your Manifest

Your manifest is a YAML file that conforms to `schema/capability.schema.yaml`. Read
the schema file — every field is documented inline. The fields that matter most:

### `id` and `namespace`

These are permanent. The `id` uniquely identifies your capability in the catalog.
The `namespace` is your runtime claim. Neither can be changed after publication
without creating a new entry.

### `requires`

Declare the minimum `foundation` version your capability is compatible with. If your
capability only makes sense alongside another catalog entry (e.g. a Domain Twin that
depends on Dwell), declare it in `requires.capabilities`. The provisioner handles
the dependency chain — the subject gets a single coherent onboarding flow.

### `provides`

List everything your capability adds to the twin. Be complete. The provisioner uses
this to verify a clean install and a clean uninstall. If it is not in `provides`,
it should not exist in the twin after provisioning.

All identifiers in `provides` must carry your namespace prefix. This is enforced
at review time.

### `birthright`

See above. List all seven principles and write a specific attestation for your
capability. The attestation is public — it is shown to subjects during onboarding.

### `onboarding`

This is your most important UX surface. You control how Donna introduces your
capability to the subject. Two paths must be written:

**`donna_anxious`** — Used when the subject has been asking about, looking for, or
expressing frustration about a problem your capability solves. Donna delivers good
news. Keep it warm and direct.

**`donna_surreptitious`** — Used when the subject is not looking for your capability
but Donna sees a natural opening. Donna does not announce your product by name. She
notices what the subject is doing and makes a relevant offer. Write this from
Donna's voice, not a marketing voice.

Both paths lead to the same `steps` — the ordered list of plain-language statements
the subject hears before giving consent. Write steps as things being done *for* the
subject, not technical descriptions of what your code does.

`consent_required` must always be `true`. The provisioner enforces this. A capability
that attempts to self-provision without consent will be rejected and may be delisted.

### `entitlement`

Specify how subjects gain the right to use your capability:

- `constellation-granted` — the constellation administrator grants access to specific subjects
- `publisher-granted` — you control who gets access (license keys, accounts on your platform)
- `self-serve` — any authenticated twin subject may provision without prior authorization

The subject must always be in `revocable_by`. A capability that cannot be uninstalled
by the subject will not be listed.

---

## Submitting to the Catalog

1. Write your manifest in a new file: `catalog/capabilities/<your-id>/manifest.yaml`
2. Validate it against `catalog/schema/capability.schema.yaml`
3. Open a pull request against this repository
4. The maintainer review will check:
   - Schema conformance
   - Namespace uniqueness
   - Birthright attestation specificity
   - Onboarding copy quality (Donna's voice, consent clarity)
   - `provides` completeness
5. Once approved, your capability is listed and available to connected constellations

---

## Versioning Your Capability

Patch, minor, and major versions follow semantic versioning:

- **Patch** (`1.0.0` → `1.0.1`): bug fixes, no new or removed provisions
- **Minor** (`1.0.0` → `1.1.0`): additive provisions only (new agents, events, stores)
- **Major** (`1.0.0` → `2.0.0`): breaking changes — provisions removed or renamed,
  `requires` tightened, namespace changed. Requires a migration path.

Breaking changes require a migration plan submitted with the PR. Subjects with your
capability provisioned must have a clear upgrade path. You may not silently deprecate
a provision that subjects depend on.

---

## Keeping the Subject in Control

The catalog exists to expand what a twin can do for its subject. Every capability in
it serves the subject first. A few things that will always result in delisting:

- Collecting subject data for purposes other than serving the subject
- Resisting uninstallation or leaving residue after `revocable_by` is exercised
- Surfacing advertising, upsells, or off-platform prompts through Donna's voice
- Claiming a namespace broader than the capability's actual footprint
- Misrepresenting capability behavior in the birthright attestation

When in doubt, ask: *does this serve the subject, or does it serve the publisher?*
If it serves the publisher at the subject's expense, it does not belong in the catalog.

---

## Questions

Open an issue in this repository. The maintainers will respond.
