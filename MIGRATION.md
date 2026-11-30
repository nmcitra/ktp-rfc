# Migrating from v1.0.1 to v2.0.0

**Proposed, unreleased native-v3 conformance-level migration (v2.1.0 baseline):**
Basic, Standard and Full remain three conformance levels, each adding deployment
assurance to the same Core. A v2.1.0 Basic deployment with three weighted inputs,
no Soul gate and a sixty-second proof retains the identity `legacy-v2.1-basic`;
it MUST NOT claim native-v3 Basic by changing its label. Native-v3 Basic requires
all five weighted inputs, the independent Soul gate, Core standing and result
semantics, and the same canonical proof with a ten-second maximum lifetime as
every other level. Follow the complete
[migration mapping](specifications/core-conformance.md#immutable-baseline-and-migration-mapping)
before making a native claim. Preserve historical signed bytes and their release
meaning; any explicitly authorized legacy verifier remains separate, with no
automatic fallback from native-v3 verification.

**Unreleased v3 PoR boundary migration (from v2.1.0):**
Use the exact intervals in [KTP-IDENTITY] Section 5.2 (Friction Categories).
GOODHART-003 now includes exact-boundary attestations: an attestation at exactly
R = 0.5 counts toward E_base above 60, and one at exactly R = 0.7 counts
toward E_base above 80. Apply these inclusive thresholds in v3 evaluations
without rewriting signed historical records.
Non-boundary categories are unchanged. At 0.5, 0.7, and 0.9 the upper category
applies; at 0.3 CALM applies and an ordinary success earns no new attestation.
Preserve every original signed historical record. For historical ordinary-success
attestations at exactly R = 0.3, a deployment MUST explicitly declare either
(a) grandfathered credit evaluated only under an identified, tagged v2
calculation profile, or (b) zero credit in its v3 evaluation. Grandfathered
credit MUST NOT be represented as credit earned under the v3 intervals. If the
tagged profile and prior credit cannot be established, v3 credit is zero.
Record the migration choice, affected records, prior profile and credit where
known, and resulting credit with authenticated authority and provenance in an
appended migration record. Do not modify signed history or silently change its
category. Reevaluate other exact-boundary records under the declared calculation
profile and record any credit change with the same provenance. The vectors
specify new ordinary successes, not retroactive issuance or automatic changes
to graceful-degradation or recovery attestations.

**Unreleased v3 sponsored-identifier migration (from v2.1.0):**
The old-to-new vocabulary mapping is in [KTP-IDENTITY] Section 9.2.3
(Old-to-new vocabulary mapping). The identifier segment formerly called
sponsor_id is now sponsor_ref; the bond field sponsor_id remains a complete
sponsor URI (agent or person). Each endpoint must identify its actual authenticated
subject: a canonical Agent URI for an agent, or a person: URI for a person under
the applicable identity contract. The opaque sponsor_ref grammar is unchanged.
Existing canonical example-form identifiers keep their bytes.
Stop deriving sponsor identity from the embedded reference. Validate the bond
and require exact equality of the evaluated subject, proof sub and bond
sponsored_id, and separately of proof sponsor and bond sponsor_id.

Preserve all legacy signed identifiers, bonds, proofs and trajectory records.
Do not normalize or rename their bytes in place. A legacy identifier outside
the v3 grammar cannot be presented as a v3 identifier. If moving
such a subject to v3, obtain a newly authenticated canonical identity
binding and a newly signed bond and proof referencing it under the applicable
identity and trajectory migration process. Explicitly record the old/new
identity relationship and the authority for it; the mapping alone grants no
sponsorship or carried standing. Retain the old artifacts as legacy history.
Never infer a complete sponsor URI from a historical segment to manufacture a
new bond. An absent or unverifiable migration binding fails closed for v3
sponsorship. Verification under an identified tagged v2 release remains
verification under that release, not v3 sponsorship.

**Native Transport migration (v2.1.0 baseline):**
The old protobuf package, abbreviated OpenAPI, flat proof/JWS envelope and
authorization enum remain legacy at the immutable
[v2.1.0 Transport source](https://github.com/nmcitra/ktp-rfc/blob/v2.1.0/rfc-src/ktp-transport.md).
Preserve original bytes and provenance. Native v3 uses the
[JSON/JWS base profile](specifications/native-transport.md), exact canonical
proofs, complete ordinary requests/associations and signed Decision Geometry
carriers across boundaries. Do not mechanically rename old messages or infer
missing gates/constraints from an old permission verb.

An explicitly enabled legacy adapter remains isolated and cannot be selected
after native validation fails. Reissue and reevaluate under the installed
native release/profile and current invocation, keys, time and prerequisites.
HTTP `/api/v1` and `/v1` routing can remain independently versioned; old `ktp.v1`
stream/package and capability tokens cannot negotiate native semantics. A future
protobuf/OpenAPI alternative needs its own versioned complete artifacts,
builder and interoperability vectors before recommendation or use.

CBOR is demoted from an optional native encoding to a separately versioned
mapping for proof, ordinary-request and decision artifacts; it cannot replace
the JSON/JWS base without that mapping. See
[native-transport.md, Retired alternatives and future profiles](specifications/native-transport.md#3-retired-alternatives-and-future-profiles).
Replay protection changes from SHOULD to MUST: implement request-ID reservation,
replay-domain uniqueness and issuer/JTI collision checks under
[request-binding.md, Replay-domain uniqueness and collisions](specifications/request-binding.md#6-replay-domain-uniqueness-and-collisions).

**Unreleased Portable Decision Geometry migration:**
Retain historical v2.1 records in their original formats, with their original
signatures and provenance. They remain historical records; do not invent missing
inputs, profile/source evidence, undefined-state metadata, associations, margin
or gates to relabel them decision-geometry-v1. Use fresh evaluations under the
installed profile and [canonical body/carrier](specifications/decision-geometry.md)
for the new format. Preserve exact request/proof association preimages from
[Request Binding](specifications/request-binding.md). Keep original producer geometry immutable if a consumer tightens it.

Move product chain/storage/retention/query/enforcement/notification metadata and
counterfactual projections outside the portable body; no ALLOW/DENY/VETO enum or
execution outcome belongs there. transaction-record.json stays a Trajectory
Chain record; do not transform it into pre-action evaluation evidence. Across
trust boundaries, authorize evaluator-role keys and verify complete typed carrier,
geometry digest, actual request/proof/profile, current validity and all existing
replay/grant/readiness constraints. Archived validity cannot restore current
permission, and a signed geometry does not prove dispatch or non-dispatch.


**Ordinary request/proof migration (v2.1.0 baseline):**
Adopt [request-binding-v1](specifications/request-binding.md) alongside the
canonical v3 Trust Proof. Build a fresh complete canonical request from the
authenticated actual invocation, explicit requester/executor, resolved resource
and parameters, installed classifier and replay context. Recompute the exact
domain-separated request and complete-proof digests; a subject/JTI/session match
or historical project-owned action hash cannot substitute. Do not insert a
request hash into the closed state proof or relabel an old proof/request pair.

The former instruction to track Trust Proof JTIs to prevent reuse is replaced:
one verified proof MAY serve distinct requests inside its ten-second validity
window. Replay is guarded by `(replay_domain, request_id)`; each verified
`(issuer, jti)` MUST still identify exactly one complete proof digest. Existing
implementations must change both state keys and collision checks, not disable
replay protection or extend proof lifetime.

Install authenticated active replay-domain bindings and accepted-domain floors,
with atomic request-ID reservations and issuer/JTI collision checks. Missing
or lost required state fails closed; do not restore legacy cached permissions.
Reissue/reevaluate pending legacy requests under fresh native request IDs and
all v3 prerequisites. Keep explicitly enabled v2.1 handling separate, with no
fallback around native checks. Preserve old signed history rather than rewriting
its hashes. Decision use across a trust boundary remains disabled unless a
reviewed signed carrier binds the complete association and evaluation context;
A separately reviewed carrier is required before that use. Readiness keeps its own signed preimages:
construct and verify both contracts against the same actual invocation/proof.
No exactly-once target effect, durable retry, queue, release-time freshness or
effect-evidence claim is added; target-execution evidence remains separate.




**Unreleased Closed External Root migration:**
Preserve published v2.1 proof bytes and signatures under their original release.
A nullable property bag, missing discriminator/reason or credit-bearing none
is not a native proof projection. Reissue from authoritative complete signed
bonds/attestations and current lifecycle/profile evidence under
[external-root-v1](specifications/external-root.md). Do not infer issuer,
terminator, exposure, cause/finding or expiry from a copied score. No root
credit implies base trust at most 70 for any subject plus every tighter ceiling;
missing evidence cannot mint an anchor. The separate person decision owns
subject eligibility. Explicit legacy handling stays isolated with no native
fallback. Canonical Trust Proof fixtures use the closed projection. Consumers
MUST preserve those exact signed bytes rather than substituting an equivalent
ECDSA signature; digest associations bind the complete proof bytes.
Persons may carry a live bond another person posts, without invented lineage
or generation. Their execution tier uses E_trust; their capacity check uses the
reviewed adapter's operational E. Count signed acts for the trajectory-length
ceiling. A person bond ends at closure, never a generation transition.


**Unreleased canonical v3 Trust Proof migration (v2.1.0 baseline):**
Adopt [Canonical Trust Proof Contract](specifications/trust-proof.md) and the
v3 trust-proof schema together. Change Core's old ktp+jwt type/media subtype to
ktp-trust-proof+jwt; use the one closed payload, explicit version and gate
state, required audience and conditional claims at every conformance level.
Old copied Basic/Standard/Full or Crypto payload shapes are not native v3.
ES256 is the base capability; other algorithms require an installed named
profile, with Ed25519 identified as EdDSA and exact key/curve/role binding.
Maintain stronger selected Crypto requirements and Oracle committed-state checks.

Select an authenticated issuer/verifier cutover, key/profile bindings and
accepted-format floor; do not let a candidate token select legacy mode. Proofs
are ephemeral: issue fresh v3 proofs at cutover, retaining the ten-second cap,
zero skew and exact expiry check. Do not re-sign or relabel old tokens as native
v3 evidence. If needed, operate an explicitly enabled, isolated v2.1 adapter
using the immutable tagged v2.1.0 schema and artifact rules; adapter output is
legacy and cannot bypass v3 checks or revive expired authority. Preserve signed
history unchanged. Invalid proof, valid veto, and valid undetermined results
must remain distinguishable; none grants execution. Coordinate the standard
ingress_path claim and receipt verification with KTP-ZONES Sections 6.6
(Ingress Path) and 7.4 (Egress Shaping); an unavailable receipt verifier
cannot cause a nested proof to be accepted.

**Unreleased demand supplier migration:**
Follow [Core L14](rfc-src/ktp-core.md#l14-the-criticality-of-the-moment-is-a-demand-side-input-and-the-specification-says-so)'s five-factor/demand-side migration, then replace the smaller demand
row with the complete [supplier contract](specifications/demand-supplier.md).
Increment the installed profile version and digest; reacquire independently
authenticated supplier values with current provenance, observation time and
exact preclassification operation binding. Do not rename an old catalogue
signal, request scalar or stale signed value into new evidence. Unavailable
values read restrictively as the most critical moment, without fabricating an
observation or changing R. Historical profiles and bytes retain their release
meaning; no active fallback to the old declaration is permitted.

**Unreleased software-substrate migration (D-009, #124 / #131):** Implementations
opting into [the software-substrate profile](specifications/software-substrate-execution-profile.md)
use `software-substrate-execution-v1` and `ktp-software-substrate-decision-v1`;
the suffix versions the identifier, not the KTP release. Install the declared
magnitudes, conditions, observation sources, supervision/repair requirements,
digest preimages and continuity state. Bind a separately signed consumption
decision to the complete ordinary proof, actual request and mandatory software
readiness decision; wire evaluation/expiration times are integer Unix seconds.
Experimental or unversioned artifacts do not become conforming by renaming them.
Implementations not declaring this profile gain no obligations from D-009 alone;
independent v3 requirements still apply. The vectors specify contract expectations,
not a runtime conformance claim.

**Unreleased Risk Domains migration:** R has one definition. Old → new: a
Risk Factor computed as the node/neighborhood/global composite of Sensors
Section 2.3 → the weighted sum of the five inputs, Core Section 5.2, with the
weights of Core Section 6.5; node, neighborhood, and global as levels of R →
sensing scopes of one input, configured as that input's feeds and aggregated
by Sensors Section 2.2; a `risk_domains` configuration block → no declaration
beyond feeds; CT-S-002 → retired. Where every scope computed the same
five-input sum with the same factor weights and nothing was clamped per scope,
the composite and Section 5.2's sum are the same number, because the two
weighted sums commute: such an implementation changes where it aggregates, not
what it reports. One that used different factor weights per scope picks one
declared set.

**Unreleased F11 human/privacy migration:** Replace general human Trust Scores,
ranked tiers and human-to-agent score inheritance with
[operation-specific eligibility](specifications/human-eligibility.md). Install
an independently approved `human_policy` binding, criteria, issuers, review route,
retention policy, durable version floor and evidence state. Legacy scores do not
convert into qualifications. Human-origin delegation preserves the actual
software executor's own readiness and every capacity/Soul gate.

The new human decision body is an unsigned prerequisite, not a human JWT or a
replacement software proof. Before execution, a reviewed integration must bind
the authenticated person and actual actor, exact operation and parameters,
current evidence and grant state, established operational capacity, and complete
short-lived authorization proof. If that adapter is absent, eligibility alone
cannot enable execution. Do not invent software scores or model fields for people.

Inventory existing personal evidence, copies and key paths. Use the new
[privacy storage envelope](specifications/privacy-evidence.md) for separately
protected exact signed bytes; wrapping does not erase old plaintext copies or
upgrade legacy signature coverage. Corrections append authenticated events and
replace active facts; they do not edit signed records. Complete or partial
erasure dispositions require independently verified inventory and method-bound
disposal evidence, including backups, recipients and retained exceptions.
Declare reconstruction limits after keys or records are gone. Preserve effective
revocation and accepted-version floors, or render old authority unusable if the
required state cannot be retained/reconstructed under applicable rules. No
permanent personal archive or automatic clean-slate enrollment is introduced.

**Unreleased person-standing migration:** A person is a subject of KTP-Core as
an account in a zone. Old → new: the External Root was a term in the E_base
composition supplied by an instrument → it is the person behind the instrument,
with an employer, a licensing body or a board as the terminator behind them;
trajectory had three shapes, all software agents → a fourth shape, a person's
signed acts; the human E_base was a six-term weighted sum (v2.1.0) and then no
score at all (unreleased) → a person's E_base is composed under Core Section
5.1 from signed acts and the person's root instrument (the terminator's
standing, or a bond another person posts); a human sponsor's bond staked no
personal balance → it stakes the person's own standing (a stake, not the v2.1.0
score inheritance), and a person may sponsor a person, the bond ending at its
closure; administrators were scored in the threat model and unscored in Core →
scored, under Core; standing portability was for agents only → persons too, by
the same federation factor and ceiling, only where an agreement exists; the
eligibility contract (above) had removed a person's Trust Tier → a person's
E_trust sets one again, and it restricts the classes of action the person
executes as a software agent's does, while a person's capacity check still
compares A with the operational E the reviewed adapter authenticates, never
with E_trust; the subject's kind was implied by which claims a proof carried →
it is declared on the proof, and the root projection names the person and the
institutional terminator. Eligibility (above) stays a separate requirement.
Legacy general human scores still do not convert into anything.

**Unreleased L11 direction-rule migration:** An implementation that carries
norm content through the carriage interface must add three things. It records
the no-norm result for each evaluation, what this specification produces with
no norm content applied, so that a void or unverifiable adjudication token has a
value to fall back to and so that no result with norm content applied can be
more permissive than it. It verifies an adjudication token's bindings, by
digest, to the action, actor, grant, evidence, zone, topology epoch and time it
judged, against the current evaluation, and treats any mismatch, failed
signature or expiry as absence, never as a denial beyond the gate the declared
schema already required. It records which rail raised each increment of
supervision, so that the normative rail can release only its own increment and
never below the environment's level. A favorable verdict is a prerequisite for
the gate it answers and is not evidence of capacity; implementations that let a
verdict lower supervision or raise capacity stop conforming. The token payload
is `schemas/adjudication-token.json`.

**Unreleased readiness migration:** Implementers adopting the current draft
must additionally install the v3 deployment profile and
[operational readiness contract](specifications/operational-readiness.md).
Replace `standing_decay_rate` with the authenticated `standing_policy` binding;
do not reinterpret or rewrite an old profile. Preserve historical PoR and its
verification limitations. Current readiness starts unestablished for each
dependent operation until the bound configuration passes the approved assessment
and the complete signed evidence is durably activated. Install the authenticated
profile/evidence acceptance floor and revocation state before dependent operation;
old profiles, tokens, backups, and missing operation entries cannot bypass it.
Use the separately authorized bounded assessment path for safe requalification.

Carry the signed readiness decision beside the complete ordinary proof and record
it in the existing signed trajectory `action.details.readiness` object. Preserve
the ten-second ordinary-proof maximum and shorten proof expiry to readiness
expiry where necessary. Assessment duration never extends ordinary authorization.
Changes that affect a protected emergency evaluation profile still require its
existing amendment process; this migration is no waiver. The original published
v2 deployment schema is archived as `schemas/deployment-profile-legacy-v2.json`.
These are unreleased format/behavior changes; the historical instructions below
continue to describe their named release only.

**Unreleased consequential-action migration (D-012, #129 / #139):** Deployments
opting into [the execution/evidence companion](specifications/consequential-action-execution-and-evidence.md)
revalidate at release and preserve replay identity, request fingerprint,
checkpoints and unresolved reservations across recovery. Declare aggregate
budget units, scope, accounting and reconciliation; budget restrictions do not
redefine E or widen the profile result. Adopt the signed evidence record and its
five states. A denial without authenticated protected-path non-dispatch evidence
is `unknown`; neither HTTP success nor a dispatch record proves an effect.
Release held reservations only on authenticated non-dispatch, preserving uncertain
state. An implementation must not map `no_effect` to dispatch or release a
reservation on it. D-012 is opt-in and does not itself change obligations
for implementations that do not declare it; independent v3 requirements remain.

**Unreleased trajectory-format migration:** The current draft additionally
introduces `ktp-trajectory-v3`, independently of the historical release guide
below. This does not publish a new release or move any tag. Implementers adopting
the draft MUST follow [complete trajectory signatures](specifications/trajectory-signatures.md):
preserve original legacy bytes; independently revalidate carried standing;
authorize a checkpoint binding the old lineage/head, preserved archive, new
chain/genesis, approved state, and profile; enforce a durable accepted-format
floor and single-use transition; then sign and uniquely anchor the new genesis.
Renaming fields, re-signing old assertions, or selecting archive mode MUST NOT
convert legacy records into evidence of fully authenticated v3 history. Failed
migration verification pauses the transition without discarding the archive.

For implementers pinned to `v1.0.1-provenance`.

v2.0.0 is a MAJOR release under [`VERSIONING.md`](VERSIONING.md). The break is
deliberate and **there is no dual-accept period**: an implementation reads v1
or it reads v2. No rename or negotiation machinery exists anywhere in the set,
so there is nothing to switch on.

Your v1.0.1 pin keeps working. A published tag is never moved, so the text you
built against stays reachable at that tag permanently, and a normative
reference that names v1.0.1 in its title stays accurate for the version it
pins — do not rewrite such a title to match v2 vocabulary, because that
misquotes the tag.

This document has three parts:

1. **[Wire-format breaks](#1-wire-format-breaks)** — a token on the wire
   changes. Your code fails, or worse, silently accepts the wrong thing.
2. **[Behavior breaks](#2-behavior-breaks)** — the shapes are unchanged and the
   numbers are not. Your code runs and computes a different answer.
3. **[Prose changes](#3-prose-changes)** — nothing to implement, but the
   document you cite may have moved or been renamed.

Full detail on what forced each change is in [`CHANGELOG.md`](CHANGELOG.md).
Two defects in v1.0.x that you should treat as live until you migrate are in
[`SECURITY-NOTES.md`](SECURITY-NOTES.md).

---


**Unreleased KTP-REPAIR migration:** A deployment adds five things. It records,
for each actor, whether its trajectory is in Breach and the anchor of the breach
record, by the three entries KTP-REPAIR enumerates; it treats no Silent Veto as
a breach. It adds the `reconciliation` Flight Recorder record type with the
fields KTP-REPAIR specifies, anchored like every other record, and refuses to
re-establish readiness or re-enter a tier at or above the breach tier until one
is anchored. It applies a ceiling on base standing at re-entry, declared per
entry class in its published profile (at least one tenth on a hard entry,
non-decreasing on repetition within a lineage), lifted only by acts recorded
after the record; an implementation that capped the tier and left standing
untouched has applied no cost and must change. It publishes the route by which
reconciliation is sought, treats seeking as a signed act, and refuses a
Sponsorship Bond to a root above its declared unreconciled count. It declares
its repair capacity per aggregation window and its criticality, measures and
publishes the reproduction of breaches from its own chain, and reports the
breach index (criticality times utilization of the declared capacity) as a
source feeding adversarial pressure, computed from the obligation and repair
signals the catalogue already carries; undeclared capacity is unknown capacity
and takes the supervision floor.
It declares its three repair tiers with the contingency each permits, caps one
lineage's share of arrival, computes capacity as the lesser of declared and
demonstrated, leaves a tier only by the recovery predicate, and declares a
repair emergency only under the emergency specification's custodians.
It declares how an affected party's declaration of unrepaired harm raises Δ,
requires the breaching party's acknowledgment on every record, and treats a
record brought to anchor within the declared repairer interval as not
demonstrating capacity.

An implementation of Relational's repair process that began at "parties agree
repair is needed" changes that phase: the breaching party seeks, the affected
party may attend. Nothing else in Relational changes.

## 1. Wire-format breaks

### 1.1 The lineage enum

Three values change. The numeric protobuf values are unchanged, so only the
symbol names move.

| v1.0.1 | v2.0.0 |
|---|---|
| `tethered` | `sponsored` |
| `divergent` | `independent` |
| `persistent` | `guarantor` |

This reaches further than a field rename. It affects:

- the `lineage` field in the Trust Proof, the transaction record, and the
  sponsorship bond;
- **agent identifier strings**, which embed the stage:
  `agent:tethered:<sponsor_id>:<agent_name>:<unique_id>` becomes
  `agent:sponsored:...`, and likewise for the other two;
- protobuf `LineageType` **member names**;
- any parser, log filter, dashboard facet, or test fixture matching on the v1
  strings.

An agent identifier re-mints on every generation advance, so existing
identifiers age out rather than needing rewriting. Persisted historical records
keep the v1 strings and should be read as v1 records.

### 1.2 The Trust Tier enum

`God Mode` is renamed `Admin Mode`.

| Surface | v1.0.1 | v2.0.0 |
|---|---|---|
| OpenAPI enum value | `god_mode` | `admin` |
| protobuf member name | `TRUST_TIER_GOD` | `TRUST_TIER_ADMIN` |
| protobuf numeric value | `5` | `5` — unchanged |

The one surviving use of the old phrase is `ktp-governance`'s quoted "God Mode"
antipattern, which is a quotation and not a tier name.

### 1.3 The environmental object: letter keys are gone

The object formerly keyed `context_tensor`, with single-letter keys inside it,
is now `risk_factors`, keyed by name. **The JSON key is the name.**

| v1 key | v1 meaning | v2.0.0 key |
|---|---|---|
| `m` | Mass | `evidence_density` |
| `p` | Momentum | `trust_trend` |
| `h` | Heat | `adversarial_pressure` |
| `t` | Time | `moment_criticality` |
| `i` | Inertia | `update_resistance` |
| `o` | Observer | `attestation_coverage` |
| `s` | Soul | `soul`, and it leaves this object — see 1.4 |

Two traps here:

- **The stray `v`.** `ktp-identity`'s v1 machine-readable examples keyed one
  entry `"v"`, a letter the six-letter scheme never defined. It stood in
  Momentum's slot. If your implementation accepted `"v"`, it was reading
  Momentum whether or not the specification said so; map it to `trust_trend`.
- **`additionalProperties: false`.** `risk-factors.json` rejects unknown keys,
  so a v1 payload does not validate — it fails loudly rather than being
  partially read. That is intended.

### 1.4 Soul leaves the weighted vector

`R` is aggregated over **six** weighted inputs. The Soul veto is evaluated
*before* aggregation and is not a term in it — six-plus-veto, not seven.

- `risk-factors.json` requires six keys, not seven.
- `soul-constraint.json` renames `s` to `soul` and keeps it as
  `integer enum [0, 1]`.
- If you were weighting Soul into `R`, stop. A weighted Soul lets a
  sufficiently good score outvote a sovereignty constraint, which is the one
  outcome a veto exists to prevent.

### 1.5 `sensor_health`

v1 published a flat object with letter-prefixed keys and a
`degraded_dimensions` array:

```json
"sensor_health": {
  "m_feeds_active": 4, "m_feeds_total": 5,
  "p_feeds_active": 3, "p_feeds_total": 3,
  "degraded_dimensions": ["m"]
}
```

v2 nests one health object per input, keyed by the input's name, and renames
the array:

```json
"sensor_health": {
  "evidence_density": { "feeds_active": 4, "feeds_total": 5 },
  "trust_trend":      { "feeds_active": 3, "feeds_total": 3 },
  "degraded_inputs":  ["evidence_density"]
}
```

This was the last place a letter appeared on the wire.

### 1.6 The Trust Proof gains four required claims

| Claim | What it carries |
|---|---|
| `peer_share` | the peer-validation share this deployment declares, in points; `0` where peer validation is not implemented |
| `applicable_ceilings` | every ceiling that applied to this evaluation |
| `advancement_floor` | the deployment's declared per-generation Resilience floor |
| `root_instrument` | the accountability instrument: status, end time, declared exposure, anchored capacity, chain terminator, chain length |

A v2 relying party cannot evaluate `E_base` without these, which is why they
are required rather than optional. In particular, **you MUST NOT compare
`E_base` magnitudes across deployments that declare different `peer_share`
values** — the shares are a declaration, not a constant.

### 1.7 The schema `$id` base moves

| | |
|---|---|
| v1.0.1 | `https://ktp.example.org/schemas/<name>.json` |
| v2.0.0 | `https://kinetic-trust-protocol.net/specs/schemas/v2/<name>.json` |

The v2 base is a versioned path on a domain the project owns and it serves
`application/json`, so the schemas resolve to themselves. If you cached or
vendored schemas by `$id`, repoint. Two of the v1 `$id`s named files that never
existed.

The published set at the new base:

| Schema | Status in v2.0.0 |
|---|---|
| `risk-factors.json` | **new** — replaces `context-tensor.json`, which is deleted |
| `trust-proof.json` | four new required claims, renamed lineage and tier enums |
| `soul-constraint.json` | `s` → `soul` |
| `sensor-config.json` | see 1.8 |
| `transaction-record.json` | **promoted** from a document appendix |
| `sponsorship-bond.json` | **promoted** from a document appendix |
| `deployment-profile.json` | **new** — see 1.9 |

The transaction record's inline letter-keyed environmental object was a
hand-copy that had drifted from the published file in four ways. It is replaced
by a `$ref`, and the field renames to `risk_factors`.

Where an Internet-Draft-formatted specification previously inlined a schema in an appendix, the
appendix now carries the canonical file's location plus a SHA-256 of its
contents. Validate against the file, not against the appendix.

### 1.8 `sensor-config.json`

Three constraints tighten. Two of them correct defects that are live in v1.0.x
— see SN-001 and SN-002 in [`SECURITY-NOTES.md`](SECURITY-NOTES.md).

- **`default_on_failure`** is floored at `0.5`, defaults to `1`, is REQUIRED on
  every dimension that is not veto-aggregated, and is pinned to `const: 1`
  where aggregation is `any_veto`. A v1 configuration setting it to `0`, or
  omitting it, does not validate. It should not have validated in v1 either:
  `0` measures perfect conditions, so a dimension defaulting to `0` on failure
  meant **turning sensors off raised the trust score**.
- **The Stale Behavior column is gone.** A feed whose most recent observation
  has passed its `stale_threshold_ms` is *unavailable*, and the §6.2 failure
  ladder governs it. Do not hold the last known value: whoever can freeze a
  feed also chooses the value it freezes at.
- **`refresh_interval_ms` and `stale_threshold_ms` now admit `0`** and the
  schema says what it means — queried on demand. In v1 the minimums were 100
  and 1000, which is why the schema's own second example never validated
  against it.

### 1.9 New: the deployment profile

`deployment-profile.json` is the surface on which a deployment declares the
parameters the set now requires it to declare. Required: `profile_id`,
`version`, `risk_factors`, `soul_veto`, `peer_share`, `external_root`,
`standing_decay_rate`.

If you ship a KTP deployment, you now publish one of these. If you consume
another deployment's Trust Proofs, its profile is how you interpret them.

### 1.10 Statistics over an empty window

`sample_count` is REQUIRED on an aggregation, and an aggregation over a window
that defines no samples **omits the statistic** rather than reporting one. Do
not emit `0` for a mean over an empty window: an empty denominator is unknown,
not zero.

---

## 2. Behavior breaks

Nothing here changes a field name. Everything here changes a number your code
produces or a branch it takes.

### 2.1 Trust Tier thresholds

| Tier | v1.0.1 | v2.0.0 |
|---|---|---|
| Admin Mode (was God Mode) | `E_trust >= 95` | `E_trust >= 85` |
| Operator Mode | `E_trust >= 85` | `E_trust >= 72` |
| Analyst Mode | `E_trust >= 70` | `E_trust >= 58` |
| Observer Mode | `E_trust >= 50` | `E_trust >= 22` |
| Hibernation | `E_trust < 50` | `E_trust < 22` |

Two values move with them:

- **Hibernation exit**: `E_trust >= 55` becomes `E_trust >= 24`.
- **Admin stable-conditions requirement**: `R < 0.05` becomes `R < 0.10`.

The **generation ceilings are unchanged** — 25 / 35 / 45 / 55 / 65 / 75 / 85
for generations 0 through 6, 100 for generation 7 and above. One table moved,
not two.

If you hardcoded the v1 thresholds, note what they meant: generations 0 through
2 were capped below the lowest threshold, so an agent was in Hibernation by
lineage rather than by environment, and the top tier was unreachable in every
zone class at the specification's own calm worked example.

### 2.2 Admin Mode is not offered everywhere

- **Admin Mode requires a zone Mass Ceiling of at least 95.** A zone with a
  lower ceiling cannot deliver the tier at any generation. Plan capability
  against the zone, not against the tier table.
- **A zone implementing `ktp-enforce` §9.5 progressive trust taxation does not
  offer Admin Mode at all.** Its taxed curve saturates at 87, which under any
  live environmental deflation sits below 85. Such a zone's highest attainable
  tier is Operator Mode, and that is the intended trade rather than an
  accident.

### 2.3 `E_base` is a hundred-point allocation, not a weighted sum

**This is the largest behavior break in the release, and it changes every
`E_base` your implementation computes.**

In v1, `ktp-identity` §5.3 stated Proof of Resilience as a *contribution*
capped at 70, and `ktp-core` §5.1 then multiplied that contribution by a 70%
weight. The same 70, spent twice: a maxed-out Proof of Resilience was worth 49,
and the External Root's 30 was worth 9.

In v2, the weights are gone. Each term contributes at most its declared share,
and the shares MUST sum to 100:

| Component | Share |
|---|---|
| Proof of Resilience | 70 |
| External Root | 30 |
| Peer Signals | declared, and taken proportionally from the other two |

`E_base` is then the minimum of the raw allocation and every applicable
ceiling. If you published a rate, a stake, or a decay parameter calibrated
against the weighted reading, it is wrong by a constant factor — recalibrate
against the allocation.

### 2.4 Ceilings

- Ceilings compose under `min()`. Each states an independent reason to withhold
  trust, and reasons to withhold do not average.
- The **Identity Assurance Level ceilings (40 / 80 / 95) are now in the
  table**. They existed in v1's `ktp-identity` §7.1 and the composition never
  consulted them.
- **Every ceiling applicable to an evaluation MUST be declared** in the Trust
  Proof's `applicable_ceilings`.
- **No grant lifts a ceiling.** Standing issued by fiat — a genesis grant, an
  inheritance bonus — is bounded by the same minimum as standing that was
  earned. Concretely, `ktp-zones` §9.3.6's genesis grant of `E_base` 50 is now
  the generation-0 ceiling of **25**. If you bootstrap zones, this changes what
  a first agent can do: at a ceiling of 25 it clears the Observer floor of 22
  only while `R` stays below 0.12.

### 2.5 The per-tier `Max A` matrix is deleted

v1 published a Capability Matrix mapping each tier to a maximum action risk
(God 100, Operator 85, Analyst 60, Observer 30, Hibernation 5). **It is gone.**

A tier permits action *classes*. `A <= E_trust` is the numeric bound, and it is
the only one. Delete the second check; it was the mechanism that generated the
drift between the two ladders.

A per-phase Trust Tier cap is likewise no longer stated. A phase bounds
`E_base` through the generation ceiling, and the environmental deflator sits
between that and any tier.

### 2.6 Lineage advancement: the 30-day gate is gone

v1 ran two advancement gate families over one lineage, and they disagreed. An
agent at Resilience Score 1,001 on day 31 was Divergent under §8.1 and Tethered
under §8.4.

**The §8.1 and §8.2 `Duration:` gates are deleted.** Delete these conditions
from your implementation:

- *"Until agent accumulates Resilience Score > 1000 AND has operated for > 30
  days"*
- *"Until agent accumulates Resilience Score > 10,000 AND has operated for >
  180 days AND intrinsic E_base > 60"*

§8.4 is the sole advancement rule, and **phase derives from generation**:

| Generations | Phase |
|---|---|
| 0–2 | `sponsored` |
| 3–6 | `independent` |
| 7 and above | `guarantor` |

No agent is in two phases at once.

Generation advances on three conditions, all of which MUST hold:

1. **Time** — a seven-step widening clock replaces the flat 60 days per step:

   | Step | Minimum elapsed | |
   |---|---|---|
   | 0 → 1 | 90 days | |
   | 1 → 2 | 90 days | |
   | 2 → 3 | 365 days | tether release |
   | 3 → 4 | 180 days | |
   | 4 → 5 | 180 days | |
   | 5 → 6 | 180 days | |
   | 6 → 7 | 2,555 days | terminal ceiling |
   | **Total** | **3,640 days** | |

2. **Resilience** — the per-generation quota is now a **declared floor on
   evidence, not the gate**. Time is the primary gate. A deployment MUST
   declare the floor and carry it in the Trust Proof as `advancement_floor`; a
   deployment whose environment produces no attestable friction declares zero,
   and a relying party can then see that this lineage advanced on time alone.
   The published default is recorded as owed work — deriving it needs the
   evidence curve, and a default nobody can derive is not checkable.

3. **Survival** — no CRITICAL violations in the current generation.

### 2.7 A sponsorship bond closes without releasing

v1 released the sponsor's bond on entry to stage 2. **It no longer releases at
any point.**

- The taper holds at a permanent floor of `0.1^depth × stake_amount`. The
  retained share is named **Ancestral Liability**.
- Its collateral **matches the residual permanently**, so the anti-botnet bound
  is cumulative as well as concurrent. An `E_base` 87 sponsor at 10% stake
  exhausts after 100 matured descendants, however well each of them behaved.
- A bond's declared `duration` **binds staked capital only**, not the
  liability. Without this, a one-day bond defeated the taper at creation.
- Ancestral Liability discharges **only** on a for-cause claim surviving
  adjudication. Decommissioning passes the residual **up** the lineage at its
  current value.

The mechanism invents no constant. `0.1^depth` was already the published decay
on Ancestral *Authority*, the credit side. Credit and liability now travel the
same lineage at the same decay.

Two v1 defects go with it: the published stake taper returned **negative** above
`intrinsic_E_base` 80, crediting a sponsor for a descendant's standing; and the
stage-3 threshold was stated twice, twenty points apart, in adjacent
subsections. No phase turns on it now, since phase derives from generation
(Section 2.6); `intrinsic_E_base` 80 stays as one of the bond's closure
conditions (KTP-IDENTITY Section 6.4).

Note also that the bond halving and the stake taper are **not inputs to the
`E_base` composition**. They are bond accounting. If your implementation fed
either into `E_base`, remove it.

### 2.8 Standing decays

`E_base` no longer only ratchets up. A deployment MUST declare
`standing_decay_rate` in **points of Proof of Resilience lost per year of
inactivity**, within `[2, 20]`, RECOMMENDED `16`. Evaluation is lazy: the
declared rate plus the record's timestamps reproduce any value
deterministically, so there is no sweep to run.

### 2.9 Unobserved means maximum stress, everywhere

- Every weighted Risk Factor term is a **stress term** in [0, 1]. 1 is maximum
  stress, 0 is its absence, whatever the term is named. A term whose name reads
  as a desirable quantity is still a stress term.
- **A deployment MUST NOT substitute 0 for an unobserved term.** The
  conservative substitute is **1.0**. Zero measures perfect conditions, not
  unknown ones.
- Unobservability is checked at **three layers — feed, signal, term — and the
  rule applies at each**. They do not collapse into one another: a signal can
  be unavailable while every feed populating it is healthy. A rate whose set of
  eligible events is empty is unknown, not zero.
- **Undefined fails closed as a class.** An unknown environment reads as low
  capacity, not high. `ktp-recovery`'s "when in doubt, deny" is amended as too
  strong; silence and absence do not separate.
- **An unanswered sovereignty query is not clearance.** `ktp-federation` §4.3
  now has a branch for silence.

### 2.10 `moment_criticality` is supplied, not measured

Five of the six weighted inputs are aggregations over the Context Signals
catalogue. `moment_criticality` is **supplied by the action request**. The
asymmetry is stated at the input's definition and recorded as limit L14. If you
built it as a catalogue aggregation, it is not one.

### 2.11 Normative content enters through a fixed interface

Normative judgment — *ought this happen* — enters the calculation as a **veto**,
a **supplied input**, or a **gate**, and **MUST NOT rewrite the aggregation**.
If you implemented a norm by adjusting weights, move it to one of the three.

---

## 3. Prose changes

No code changes here, but a citation or a link may have moved.

### 3.1 Three specifications are renamed

| v1.0.1 | v2.0.0 |
|---|---|
| `ktp-gravity` | `ktp-attenuation` |
| `ktp-tensors` | `ktp-signals` |
| `ktp-signal` | `ktp-information` |

Each was named for a retired object. No published documentation URL moves — the
summary layer in `rfcs/` is unchanged in location.

### 3.2 Retired vocabulary

"Context Tensor," "Digital Physics," "physics-derived," and the physics claim
itself are out of the normative set. Nothing in the set transforms tensorially.
The catalogue is **Context Signals**; the scoring layer is the **Risk
Factors**.

If your document cites KTP normatively and uses the retired vocabulary in its
own prose, that prose is now describing something the specification does not
call by that name. A normative *reference title* naming v1.0.1 is a different
case and is correct as written — see the note at the top of this document.

### 3.3 The Context Signals catalogue grew

1,627 signals across six domains becomes **1,644 across seven**. The new domain
is **Meta** — 17 signals measuring the quality of the measurement itself, which
previously had no home and was being read out of the Time domain.

Two rules arrive with it:

- **Scope**: the catalogue measures the environment's *present*. The agent's
  trajectory lives in `ktp-identity`.
- **Declared derivatives**: a derivative MUST declare its base signal, its
  form, and the window it is computed over. A derivative is undefined without
  its window, is marked as derived, and is never counted as a new observation
  of the environment.

### 3.4 `ktp-core` section 10: Limits of This Specification

Fourteen entries, L1 through L14, ordered hardest to softest. These are
boundaries fixed in advance rather than answers invented late; several of them
name obligations the specification declares and does not yet mechanize.
Sections 10 through 12 renumber to 11 through 13.

If you are profiling KTP or citing it normatively, read L11 (there are two
SHOULD rails, and only one of them is this specification's) and L14
(`moment_criticality` is externally supplied) first — those two are the ones
most likely to sit under a downstream document's own claims.

### 3.5 Requirements language

Seven documents acquire the BCP 14 requirements-language paragraph:
`ktp-conformance`, `ktp-human`, `ktp-privacy`, `ktp-problems`, `ktp-recovery`,
`ktp-sensors`, `ktp-threat-model`. Their capitalized keywords are keywords now;
in v1 they were capitalized English words.

**`ktp-migration` is informative in full.** It states no normative requirement
and uses no BCP 14 keyword, and where a value in it differs from the normative
set, the normative set governs. Its §5.1.1 role table also loses its Trust Tier
column: no static column can name the tier a given `E_base` produces, because
the deflator is neither in the table nor constant.

### 3.6 The prudence rail has a name

`ktp-enforce`'s graduated mechanisms — throttling, downgrading, deferral,
promotion hysteresis, the risk floor, deautomation, the §9.5 taxation trade —
are one rail answering one amoral question, and the specification now names it.
It stays amoral only while its parameters are declared. An undeclared prudence
constant is a smuggled norm.

### 3.7 Where the text lives

`rfc-src/` is now the single source for all 27 specifications, authored as
kramdown-rfc markdown. Only five ship a `.txt` — `ktp-core`, `ktp-identity`,
`ktp-problems`, `ktp-enforce`, `ktp-conformance` — because generating one
asserts Internet-Draft status, which the other 22 disclaim. The 22 render as
markdown. The summary layer in `rfcs/` is unchanged and **no published URL
moves**.

**Unreleased federation-rule migration:** A federated deployment checks its
agreements against the required and forbidden cells. A clause that delegates
a veto, requires acceptance of a foreign evaluation, coordinates evaluation
inputs, sets a factor above one or one the receiver did not sign, or binds an
act inside the other zone is void on the day the rule lands; the agreement
stands without it. A factor the deployment applied because the other side
applied the same one is not signed and is not applied: each direction is
re-signed by the zone that receives. A hub stops issuing evaluations for its
spokes and stops setting their inbound factors. Arbitration awards that
directed a zone to permit an act are reread as awards on standing in the
federation or on evidence. Severance procedures that isolated or directed
agents inside the other zone are rewritten to end the severing zone's own
acceptance. A deployment whose evaluation stopped when a federation link
dropped must evaluate without it. Every federation decision is signed by the
body that made it, and a subject whose standing a federation decision changed
has the zone's review route.

**Unreleased charter-amendment migration:** A deployment publishes, in its
charter, the route by which a lineage bound by a rule opens the amendment
process, the deadline by which the governing authority attends a filing, and,
in its profile, the recurrence at which the route opens. Its amendment
procedure gains three checks it did not have: that the amendment cites the
records it answers and, for a constant, the measurements; that making it is
evaluated as the governor's own act before it is in force; and that it touches
nothing on the floor, which now names the route, the recurrence, a veto, and
what no repair tier may change beside the immutable elements. An amendment in
flight on the day this lands is evaluated under these checks at ratification.
No wire change.

**Unreleased execution-observation migration:** A deployment that reported a
denial as "not executed" reports it as unverified until an execution
observation bound to the decision says otherwise. A recorder that carried an
executed flag on the decision record moves it to the bound observation. A
monitor that saw a denied action dispatch records a conformance failure and
opens a breach record. No change to the Trust Proof. Vocabulary: *Execution
Observation* is a new term with no predecessor; the record it names is the
observation of specifications/consequential-action-execution-and-evidence.md
or a declared equivalent.

**Unreleased boundary migration:** Every deployment profile adds the `boundary`
object: the resources the zone's authority covers, the subjects entitled to
hold standing, the outside parties its acts may affect with the review route
each is owed, the jurisdictions, and the limits of its authority. A profile
without it is not a conformant v3 profile, and a zone without it makes no
conformance claim. Zone Gateways deny acts on undeclared resources and standing
to unentitled subjects. No wire change to the Trust Proof.

## 4. Unreleased v3 changes

### 4.1 `moment_criticality` leaves the Risk Factor

The criticality of the moment is no longer a weighted term in `R`. It is a
demand-side input: it raises the demand an action presents (`A`) and never
lowers `R` or raises `E`. Section 2.10 above described the v2 state, in which
the value was supplied by the action request; that state is replaced.

| v2.1.0 | v3 |
|---|---|
| `moment_criticality`, a weighted Risk Factor input | `moment_criticality`, a demand input declared under `demand_inputs` |
| six weights summing to 1.0 | five weights summing to 1.0, renormalized proportionally to two decimals with the rounding residual on the largest remaining weight |
| supplied by the action request's context | supplied by a declared party that is not the requester |
| `risk_factors.moment_criticality` required on the wire | absent from `risk_factors`; carried nowhere in the Trust Proof |

An implementation computes `R` over five inputs, declares a supplier for the
demand input in the deployment profile, and reads an absent, stale,
unverifiable or differently bound value as the most critical moment.

Three schemas change shape, so they take v3 identifiers:
`https://kinetic-trust-protocol.net/specs/schemas/v3/risk-factors.json`;
`https://kinetic-trust-protocol.net/specs/schemas/v3/trust-proof.json`, whose
`context` is that object; and
`https://kinetic-trust-protocol.net/specs/schemas/v3/sensor-config.json`, whose
`dimension` no longer lists `moment_criticality`. The published v2 files stay
unchanged at their v2 identifiers and are kept as
`schemas/risk-factors-legacy-v2.json`, `schemas/trust-proof-legacy-v2.json` and
`schemas/sensor-config-legacy-v2.json`, so a v2 proof, record or configuration
still validates against the schema it was issued under.

### 4.2 Missing evidence and fixed aggregation slots

Remove `default_on_failure` from active sensor configurations, including veto
configurations, and the old fraction-of-feeds dimension fallback. Adopt the
[explicit layer states](specifications/missing-evidence.md) and their per-layer
`undefined_inputs` entries. Continuity requires declared independently current
redundant evidence filling fixed-weight aggregation slots and satisfying the
same signal's complete population rule;
there is no estimator alternative. Any required unknown signal makes the
factor unobservable with a separate maximum-stress decision reading, not a
measurement. Increment configuration/profile versions and digests, reacquire
current observations, and preserve historical v2.1 records under their original
release. Do not rename old fallback numbers or cached data into current
observations; legacy handling cannot weaken active missing-evidence rules.

Backup continuity requires independently established equivalent coverage, not only
a current source in another failure domain. Cooler subsets do not replace a
missing population. Reject mappings that reuse one observation across slots,
including primary/backup aliases. A changed reading alone is not evidence of
invalidity and does not authorize replay of the last current value.

---

# Toward 3.0.0 (unreleased)

Entries here pair each v2.1.0 term with its unreleased replacement. They move into
the 3.0.0 migration guide when that version is tagged.

## Conformance claims (#163)

| v2.1.0 | 3.0.0 |
|---|---|
| Certification | Conformance Claim, carrying a Status Label |
| Self-Certification | a claim labelled `tested` |
| Third-Party Certification | a claim labelled `independently reproduced` |
| certification body, registry, revocation | none; a withdrawn claim is marked, never deleted |
| "conforms to … self-certified on" | "claims … : <label>, <n> of <m> specified test IDs passed, <k> proposed test IDs not run; evidence at <URL>" |
| 87 test IDs, unlabelled | 5 `specified`, 82 `proposed`; a proposed ID cannot be counted toward a claim |
| Full: third-party certification | Full: independent reproduction of its specified test IDs |

**Unreleased substrate-profile migration:** A conformance claim adds the
substrate profile it is made under, by its versioned identifier, after the
level. A published claim that names no substrate profile is restated with one
or withdrawn; a claim on a substrate the set carries no profile for waits for
that profile to enter the set. No wire change. Vocabulary: *Substrate Profile*
is a new term with no predecessor; the software-substrate execution profile
(#124) is its first instance.

## 4. Toward 3.0.0 (unreleased)

### 4.1 The composition limit

Core gains L15: composition across requests is not yet required, and no
conformant implementation may present a per-request limit as a bound on the
combined consequence of several requests. Nothing in the evaluation changes.
What changes is a claim: an implementation that has said its per-request limits
bound combined consequence stops saying so, or composes consequences across
requests and says that under its own status label. The published case set is
the test, cited by name and tag.

**Unreleased federation-crossing migration:** A federated deployment applies
each signed factor to the Base Trust the sending zone attests, not to the
foreign proof's E_trust, and computes its own Risk Factor; a gateway that
copied a foreign E_trust through the factor changes its arithmetic. Any
implementation of the forward or backward propagation formulas stops writing
deltas into another zone's measure: it exports breach records and withdrawn
attestations as exposure to every zone the subject has reached, exports a
record that a reconciliation was anchored to the same zones, and admits
positive attestations under a policy it declares. A zone attests for a subject
only the standing earned within it, so a deployment keeps what it admitted at
ingress apart from what the subject earned after. The terms *Forward
Propagation*, *Backward Propagation* and *Trust Path* are retired; the mapping
is in KTP-FEDERATION Section 7.4. A deployment that
sponsors across a link records every such bond in the sponsor's home zone or
the bond is void. No wire change to the Trust Proof; the trust-proof exchange
response gains the attested and local quantities as shown in Transport.

**Unreleased recognition migration:** A federation that conditions membership
on a recognized local rule removes the condition or carries the rule into the
agreement by amendment. A charter whose amendments have narrowed any class's
standing to open, contest, or object restores it; the narrowing clauses are
void. No wire change.

**Unreleased hand-back migration:** Nothing changes for an implementation that
does not declare the hand-back. A declarer adds the `hand_back` section to its
deployment profile, naming each recipient's capacity binding, registers a hand-back template for each (subject,
consequence class) before minting, and answers identities with no standing
with one code and one body. Vocabulary: Hand-Back, Clearance, Lease,
Consequence Class, Managed Identity, Unmanaged Identity, Delegator, Recourse
and Hysteresis Ledger are new terms with no predecessors; `specifications/hand-back.md`
is their home.

**Unreleased Celestial degradation migration:** An implementation that offers
KTP-CELESTIAL's exponential degradation curve computes its constant as `ln(2) /
half_life`, so an Extended Trust Proof's e_trust halves every half-life. One
coded to the text of v1.0.0 through v2.1.0, `ln(0.5) / half_life`, raised
e_trust with time out of contact; its curve now falls. The linear and step
curves are unchanged. No wire change.

**Unreleased definitions migration (#182 §2):** Nothing on the wire changes.
A document that cites a KTP term cites its home, the one Terminology entry
that defines it, as the table below names it; an entry for the same term in
any other document is a pointer and defines nothing. Read "autonomy" and
"environmental stability" as the plain glosses of A ≤ E, never as the names
of A and E. Count the Risk Factors as five weighted inputs and the Soul veto.
Read a Green, Cyan, Blue or Deep Blue Zone as a Blue Zone at that Enforcement
Class, with the requirements its section of KTP-ZONES sets. A change to the
specification that affects privacy goes through the process in DECISIONS.md;
there is no Privacy Working Group or Technical Committee to approve it.

| v2.1.0 | 3.0.0 |
|---|---|
| Hibernation Mode, Enforce's head for the fifth tier | Hibernation (KTP-ENFORCE); "Hibernation Mode" points to it |
| Blue Zone: "a network segment where KTP is fully enforced, including all seven Constitutional Laws" (Zones); "a network segment where KTP is enforced" (Core) | Blue Zone (KTP-ZONES): a zone in which KTP is enforced at a declared Enforcement Class; Blue also names one of the four classes |
| Green Zone, Cyan Zone, Deep Blue Zone, each its own head (Zones; Green Zone also in Migration) | a Blue Zone at that Enforcement Class, with the requirements of its section of KTP-ZONES; each old head points to Blue Zone |
| Constitutional Laws ("all seven", in the Deep Blue and Blue requirements) | the class profile; HISTORICAL |
| Autonomy (A), Attenuation's head | Action Risk (A) (KTP-CORE); "autonomy" stays the law's plain gloss |
| Environmental Stability (E), Attenuation's head | Effective Trust Score (E_trust) (KTP-CORE); "environmental stability" stays the law's plain gloss |
| E_base, Attenuation's head | Base Trust (E_base) (KTP-CORE) |
| "seven inputs"; Soul as "the seventh named measurement" | the Risk Factors (KTP-CORE): five weighted inputs and the Soul veto; Soul is never weighted |
| Lineage: one agent's evolutionary history, Sponsored → Independent → Guarantor | Lineage (KTP-IDENTITY): a line of agents linked by sponsorship descent, each agent's stage in it, and the party a rule binds |
| "the Guarantor threshold", intrinsic E_base 80 (KTP-IDENTITY Section 6.4); a stage-3 threshold of `intrinsic_E_base > 80` (Section 2.7 above) | one of the bond's closure conditions and no stage boundary: the stage derives from generation alone (KTP-IDENTITY Section 8.4) |
| Proof of Resilience: an agent's successful transactions, weighted by the friction encountered | Proof of Resilience (KTP-IDENTITY): a subject's conduct under friction (successful acts, graceful degradation and correct recovery), each weighted by the friction under which it was made; routine operation under calm conditions (R <= 0.3) earns no Proof of Resilience attestation |
| Attestation: issued by the Trust Oracle after a successful transaction (Audit), or confirming some fact about an agent or transaction (Oracle) | Attestation (KTP-ORACLE): a signed statement about a subject, an act or a crossing, by a party that witnessed it or, at the External Root, by the accountable party that stands behind the subject |
| Legacy System: "predating KTP" (Legacy); "operating before KTP adoption" (Migration) | Legacy System (KTP-LEGACY): in use before this deployment adopted KTP |
| Silent Veto: denial when A > E_trust (Core; Enforce adds "without human intervention or appeal"); "generates no appeal" and "no explanation beyond the numbers" (constitution, Article IV) | Silent Veto (KTP-ENFORCE): denial when A > E, for any subject; a correctly evaluated veto cannot be overridden, and explanation, review and factual correction remain available |
| Soul Veto: denial when sovereignty constraints are violated (Core, Enforce) | Soul Veto (KTP-CORE): the denial when a declared framework finds a constraint violated or cannot answer, as KTP-SENSORS already required; Enforce's entry points to it |
| Action Risk (A), Effective Trust Score (E_trust), Risk Factor (R), Trust Tier, Trajectory Chain, Sponsorship Bond, Adaptive Dormancy, Zeroth Law, Policy Decision Point (PDP), Policy Enforcement Point (PEP), Trust Proof and Threshold Signature, each defined in two documents | one definition each: Trust Tier, Adaptive Dormancy, PDP and PEP in KTP-ENFORCE, Sponsorship Bond in KTP-IDENTITY, Threshold Signature in KTP-CRYPTO, the rest in KTP-CORE; the other entry points to it |
| Privacy Working Group reviews all changes (PBD-001); Technical Committee approval of a new purpose | the DECISIONS.md process; neither body was ever constituted |
| no entry | Terminology entries for Trajectory, Risk Factors, Sponsorship, Mass, Context Signals, Kinetic Envelope, Episode, Admin Mode, Operator Mode, Analyst Mode and Observer Mode |
