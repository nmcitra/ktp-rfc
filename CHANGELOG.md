# Changelog

What changed between releases of the KTP RFC series, and what forced each
change.

This file records **normative** changes: an entry is here if a conformant
implementation of the previous release stops being conformant, or if new
required behavior appears. Editorial work — reflow, link repair, prose that
changes no requirement — is not listed.

Every entry names the finding behind it. A change with no finding behind it is
a preference, and preferences do not belong in a normative set. Three findings
account for most of v2.0.0, and they are named throughout:

- **the reachability matrix** — `109-90-reachability.py`, which checks every
  numeric gate in the set against every other at four values of `R`. It was
  written because three arithmetic defects had already been found by hand, one
  at a time.
- **the falsification program** — the comparison corpus that asked what the
  specification would have to say to be wrong about something, and produced
  obligations the set had not discharged.
- **the corpus audit** — reading the files. Most of what follows was found by
  one document being read next to another that contradicted it.

Read alongside [`VERSIONING.md`](VERSIONING.md) (what MAJOR, MINOR and PATCH
mean here, and why a published tag is never moved),
[`SECURITY-NOTES.md`](SECURITY-NOTES.md) (defects in a published version,
recorded when found rather than held for the release that corrects them), and
[`MIGRATION.md`](MIGRATION.md) (what a v1.0.1 implementer has to change).

---

## 3.0.0 — Ostrom

**Tag:** `v3.0.0` · **Date:** 2026-12-10 · **Previous:** 2.1.0 (`v2.1.0`, 2026-09-03)

Capacity, risk, emergency authorization, Oracle consensus, trajectory signatures, readiness, human eligibility, nested zones, persons as subjects, the demand-side criticality input, conformance claims, the L11 direction rule, and the composition limit.

### Nested zones

**Finding:** the set had no account of one zone inside another. Hierarchical
Federation's trust rule, under which a parent and child zone trust each other
at factor 1.0, conflicted with the class-factor deflation that Zones applies at
ingress once a harder zone sat inside a lighter one; an implementer could not
do both. Proposed in #159.

- Zones defines nested zones as rings, with enclosure, depth, Class Step,
  Ingress Receipt, Ingress Path and Topology. Four rings, one per Enforcement
  Class, is the RECOMMENDED profile; an ancestry path holds at most six rings.
  Seven invariants govern a nested deployment, and Enforcement Class is
  non-decreasing inward.
- Sensors adds the Enclosure Domain, a floor on a ring's Risk Factor that can
  raise it and never lower it below the ring's own value under Core Section
  5.2. It is disabled at depth 0, and at depth 1 or more a ring declares a
  reach greater than 0. An informative reference form is given; the
  requirements, not the form, are normative.
- The Trust Proof gains an optional `ingress_path` claim, required at a ring
  of depth 1 or more, holding bound Ingress Receipts. Zones specifies egress
  shaping so that an outward proof does not reveal a ring's Risk Factor.
- Federation retires the Hierarchical Federation trust rule, and with it
  parent, child, descendant, sibling and common ancestor as terms for
  relationships between zones. A migration map gives enclosure and ring
  where enforcement nests, and peers with a directional factor where it does
  not.
- The threat model adds TM-FED-005 Depth Spoofing, TM-FED-006 Calm
  Injection, TM-FED-007 Ring Bypass, TM-FED-008 Enclosure Heat Poisoning,
  TM-FED-009 Topology Tampering, TM-FED-010 Enclosure Availability Denial
  and TM-FED-011 Inner-Zone Inference, and extends TM-FED-004's mitigation.
- The boundary cases are published as `specifications/conformance/
  nested-zones-v1.json`: sixteen vectors covering enclosure heat (both
  outcomes), calm, the ring's own reading, attenuation per class step,
  depth 0, fail-closed ingress, receipt bindings, egress shaping and
  invalid declarations and topologies.

A conformant implementation that relied on hierarchical inheritance, or on a
lighter zone inside a harder one, stops conforming, so this requires a MAJOR
release under `VERSIONING.md`. It remains unreleased; published tags are
unchanged.

### A person is a subject; the External Root is a person

**Finding:** the accountability chain behind every agent ended at an
instrument nobody stood behind. Core said the chain terminates at a named
human, a legal entity or an attestation, then forbade that human a score or a
trajectory; the threat model's SR-011 required administrators to have Trust
Scores and be subject to A ≤ E. Both could not hold. Proposed in #162.

- Core: a person is a subject of the specification, as an account in a zone.
  A person's trajectory is the ledger of acts they signed under the protocol
  and nothing else. A person's E_base is composed under Section 5.1 from
  those acts and the person's root instrument (the standing of the
  terminator behind the person, or a bond another person has posted on the
  person), under the same shares and ceilings as any subject; generation,
  lineage stage, mass ceilings and mitosis do not apply and are not
  defaulted. Proof of Resilience is earned only by acts signed under stress.
- Core: a person's Trust Score is the zone's measure of that account. It
  bears on what the person may do in that zone and on nothing else, must not
  be used as a general score or rank outside the protocol, and must not be
  presented as a property of the person. Standing is never a prerequisite
  for explanation, correction or review.
- Core: the chain behind an agent ends at a person, and behind the person at
  an employer, a licensing body or a board. Persons stand behind the
  attestation branch of the root instrument; that branch is not locked to any
  lineage stage.
- What a person's standing does: a person's E_trust sets the person's Trust
  Tier, and the tier restricts the classes of action the person executes, as
  it does a software agent's. It does not restrict the acts in the person's
  ledger: signing stays governed by eligibility and the capacity check, and a
  contest by the contest route. A person's capacity check compares A with the
  operational E the reviewed adapter authenticates, never with E_trust. For a
  person, Admin Mode's lineage requirement does not apply. KTP-HUMAN states
  what each of the three requirements gates (eligibility the operation,
  capacity each action, and standing, through the Trust Tier, the classes of
  action), and a person's explanation distinguishes a Trust Tier restriction
  from ineligibility and from a capacity or Soul veto.
- Where the Silent Veto, the capacity check, the veto record or the required
  contents of a denial named E_trust for any subject, it now names E, which
  Core Section 4.1 defines for each actor: Core's Terminology and Sections 4.2,
  5.3, 8, 8.2 and 8.3 (in 8.3, Trust Velocity is now reported for a software
  agent only); Enforce's PEP requirements, Capability Matrices, veto order and
  response codes; Conformance's Zeroth Law requirements; Audit's gap field;
  Transport's error table; Governance's governor E; Zones' administrators; the
  migration guide's OAuth and SAML steps; and the constitution's Articles I, IV
  and VII. The example denial bodies in Core and Enforce show a software agent
  and now say what a person's denial reports. Where other text still states the
  check in terms of E_trust, Core Section 5.1.1 says a person's check uses the
  operational E. The constitution's Zeroth Law, Silent Veto and prohibitions
  name persons beside agents.
- Sponsorship, reusing the tether: a person's bond on an agent stakes the
  person's own standing, under the same stake mechanics as any sponsor's
  (Identity). A person may sponsor a person: the bond fills the sponsored
  person's root instrument, scored as a Sponsored agent's bond is, and with no
  generation it ends at its closure, never at a generation step (Core Section
  5.1.1; Identity Section 6). The sponsor of a person is a person. A bond on a
  person is limited as a bond on a Sponsored agent is (at most 20 staked from
  an IAL2 sponsor, 50 from IAL3), and Identity's penalty, termination and
  liability rules read for the sponsored person. For a person, the
  trajectory-length ceiling counts the acts the person signed. The
  constitution's Article III Section 5(d) now says that ending a sponsorship
  runs the bond to its declared end and that the sponsor's liability survives
  it.
- Texts that still forbade a person standing, or scoped it to software agents,
  now read for persons: Core Sections 4.1 and 4.2 and the Trust Oracle's
  duties; Enforce's enforcement flow and component roles; KTP-HUMAN;
  KTP-IDENTITY, including its IAL ceilings, which apply to a person as Core
  says; KTP-PRIVACY's first principle; KTP-INFORMATION; Conformance's
  human-eligibility requirements; and the human-eligibility contract. The
  migration guide's UserInfo extension says a person's values stay one zone's
  measure, not an attribute of the person.
- Conformance: `specifications/conformance/person-standing-v1.json`, eighteen
  vectors fixing what enters a person's standing, where it bears, how it
  crosses a zone boundary, which E a person's capacity check uses, what the
  tier does not restrict, and how a person stakes and is sponsored. They do not
  define a formula for E_base or R.
- Zones and Federation: a person's standing crosses a federation link only as
  the agreement provides, through the receiving zone's directional trust
  factor and zone-mass ceiling, from zero up to that ceiling. Nothing
  transfers where no agreement exists.
- Identity's lineage sentence takes @martherus's wording from #201.
  Eligibility and capacity remain separate requirements beside standing.
  Privacy's behavioral-data rules, including BEHAVIOR-002, are untouched:
  signed acts are not behavioral data.
- Core: a Trust Proof declares its subject's kind, software agent or person,
  never inferred from absent claims; the root projection names the person and
  the terminator by kind (employer, licensing body, board) and reference; the
  person is never the terminator; persons are identified by `person:` URIs.
  The serialization and the terminator vocabulary were proposed by
  @martherus on #201 and are adopted here so the decision and its encoding
  share an owner. The schema encoding rides #157.

This alters sentences that reached `main` in the consolidation block recorded
as D-010, after that block's approval. A conformant implementation that treats
the External Root as an instrument with nobody behind it, that implements
the earlier six-term human score, or that does not restrict what a person
executes by the person's Trust Tier, stops conforming, so this requires a MAJOR
release under `VERSIONING.md`. It remains unreleased; published tags are
unchanged.

### KTP-REPAIR: breach, reconciliation, and the ceiling on re-entry

**Finding:** the set described how authority is withdrawn and never how it
returns. Nothing defined a breach; a stopped actor returned on a restart, a
fresh proof, the lapse of a window, or the absence of complaint; Relational's
repair process opened with "parties agree repair is needed", which is repair
invoked rather than required; and nothing answered breaches arriving faster
than they can be repaired.

- A new document, `rfc-src/ktp-repair.md` (KTP-REPAIR), the sixth in
  Internet-Draft format. Standing lost at a breach does not return without a
  reconciliation record anchored in the zone's audit chain. An actor enters
  Breach by its own act, never by the gate's refusal; a Silent Veto is not a
  breach. The record names the breach by anchor, the parties by terminator,
  the residual harm (which may be unrepairable), and a verifier independent by
  the Independent Party test; the Oracle anchors and never verifies; no
  transcript. A breach lowers a ceiling on base standing by a declared Δ, at
  least one tenth on a hard entry, non-decreasing on repetition within a
  lineage, lifted only by acts after the record. Reconciliation is required
  whether or not any party raised a dispute; the breaching lineage seeks it
  along a published route; an affected party's attendance is voluntary and
  declining is neither a veto nor a closing. The same rule applies to a rule
  under which breaches recur. Seeking and not attending is a further breach; a
  root above its declared unreconciled count cannot sponsor; a zone declares
  its repair capacity and its criticality; ambient breach, utilization of that
  capacity, feeds adversarial pressure as the breach index from signals the
  catalogue already carries, in the letters of the published ambient breach
  model; a declared criticality is valid only against the zone's measured
  reproduction of breaches.
  Repair runs in three declared tiers: reserve gone (nothing changes but
  heat), debt growth (a declared contingency: triage order, verifier mutual aid
  under a Federation Agreement, tightened admission), and crisis (a repair emergency only under
  the emergency specification's custodians). No tier changes the precondition,
  the Δ floor, the verifier's independence, the stock, re-entry on silence, or
  per-person reporting. One lineage's share of arrival is capped; effective
  capacity is the lesser of declared and demonstrated; a tier is left only by
  the recovery predicate held over the recovery window.
  Second commit on the proposal, after review against the set's own ethics:
  who attends depends on who was harmed (a person voluntarily, an agent's
  terminator required); the affected party's declaration of unrepaired harm
  raises Δ by the profile's declared amount and never lowers it; the record
  carries the breaching party's acknowledgment; a breach record is contestable
  under the declared review route; the party who owes for an ended actor is the
  root that held authority, never an operator without the power to stop; a
  repairer interval binds demonstrated capacity, not the breacher; the record
  stays open to the affected party in every tier; the chain anchors and the
  roots produce; residual harm reads undeclared where nothing was declared.
  Third commit: the ceiling holds from the anchoring of the breach record,
  as the proposal's "a breach lowers a ceiling on base standing" reads, and
  not only at re-entry; an act of the zone (a containment, a suspension) is
  not an entry, and a declared entry class names an act of the actor.
- `specifications/conformance/breach-reconciliation-v1.json` publishes
  forty-six boundary cases, including theater, holdout, the hollow return,
  the barrage, the Silent Veto storm, the crisis landmark, a criticality
  invalid against measured reproduction, one lineage capped in arrival,
  capacity revised to demonstrated, and the tiers and what no tier may change. They define no formula.
- KTP-CORE gains L16, naming the mechanism of amendment and cross-zone
  reconciliation as owed. Relational's Repair Protocols cite KTP-REPAIR for the
  precondition and its first phase now reads that the breaching party seeks
  repair and the affected party may attend. One sentence each in Identity,
  Enforce, Audit (a `reconciliation` record type), Governance, Human and
  Sensors points at the new document.
- The document count moves from 27 to 28 in the generated index, the README,
  the documentation index and the navigation.

New MUST-bearing text and a new document, so this requires a MAJOR release
under `VERSIONING.md`, with a Vocabulary rider for the terms Breach,
Reconciliation Record and Re-entry Reduction. It remains unreleased; published
tags are unchanged.

### Recognition creates no term

**Finding:** A federation could recognize one zone's local rule and then make
adopting it a condition of membership, and nothing said the recognition was
not already a term. A charter could amend away a class's standing to open an
amendment or to object, and the amendment constraints did not name it.

- KTP-FEDERATION's Policy Coordination gains the recognition rule: recognition
  of a zone's local rule creates no term and no obligation on any zone, MUST
  NOT be a condition of membership, becomes a term only by amendment under
  Section 5.1, and an offered coordination is adopted by a zone's own act and
  MAY be withdrawn by the same.
- KTP-GOVERNANCE's Amendment Constraints gain a PROHIBITED row and the rule:
  an amendment MUST NOT remove, from any class of participants, the standing to
  open an amendment, to contest a refusal, or to object; one that does is void
  and the charter stands.
- Three vectors in `specifications/conformance/recognition-v1.json`.

### What crosses a federation link

**Finding:** Federation multiplied a sending zone's E_base by a factor the
philosophy made reciprocal, Transport's example multiplied E_trust instead, and
two "propagation" sections wrote a delta from one zone straight into another's
measure. Sponsorship across a link had no rule at all: the ingress bond assumed
a resident sponsor.

- Federation gains Section 4.5 (The Factor): a trust factor is a receiving
  zone's measure of a sending zone's measure, signed by the receiver for one
  direction, applied at ingress to the attested Base Trust; the receiver
  computes its own Risk Factor; a receiver MUST NOT apply a factor it did not
  sign or a factor above one; a class ceiling and a signed factor are one
  factor; policies lower and never raise. The decay, floor and behavior
  modifier calculations become examples of such policies.
- Federation gains Section 5.4 (Cross-Zone Sponsorship): a sponsor MAY vouch
  into another zone where the agreement provides; the reserve is held at home
  and the bond is void if home has not recorded it; the receiver takes the
  collateral at its own measure; a sponsor not admissible at that measure MUST
  NOT sponsor; the receiver withdraws and home penalizes, independently; the
  sponsor's breach records cross as exposure, and a root above its unreconciled
  count anywhere MUST NOT open a bond anywhere.
- Federation gains Section 6.5 (Attestations as Evidence): a record crosses, a
  measure never does; witness signatures only, verified against the registry;
  one link, and a zone attests only the standing a subject earned within it; a
  breach record MUST cross as exposure and never as reconciled, to every zone
  the subject has reached and no other; a positive attestation MAY be admitted
  under declared policy; a veto crosses as nothing and its constraint travels
  with the data; a person's attestation crosses only as a signed act and a
  person's reconciliation record never crosses; a record that a reconciliation
  was anchored, carrying its two anchors and nothing else, MUST cross wherever
  the breach record went, for an agent and a person alike.
- Section 7 (Trust Propagation) becomes informative, as does the mesh model's
  path calculation; Section 7.4 (What Crosses) carries the migration. The terms
  *Forward Propagation*, *Backward Propagation* and *Trust Path* are retired
  (vocabulary change, with the mapping in Section 7.4 and in MIGRATION.md).
- Transport's trust-proof exchange example applies the factor to attested
  Base Trust and shows the local Risk Factor. Zones' ingress sponsorship admits
  a cross-zone sponsor where an agreement provides. Identity's Guarantor phase
  no longer promises "higher weight" in federation.
- Five threats added to Federation's Security Considerations.
- Twenty-four vectors added to `specifications/conformance/federation-v1.json`,
  FD17 to FD40.


### The federation rule

**Finding:** Federation ran to a thousand lines with one normative keyword
outside its boilerplate. Its arbitration was "final and enforceable", its
severance isolated agents inside the other zone, and its hub trusted its
spokes at a factor nobody signed. Nothing said what a federation may move and
what it may never touch.

- Federation gains Section 1.4 (The Rule): a federation moves decisions about
  the federation and never a zone's evaluation of an act, nor the policy under
  which it evaluates. A foreign proof, clearance, or attestation is evidence
  the receiving zone weighs; an agreement MUST NOT require a zone to accept
  one as its own evaluation. A clause that delegates, waives, or overrides a
  veto is void and the agreement stands. Severance binds nothing within the
  other zone, and the loss of a link MUST NOT stop a zone's own evaluation.
- A federation decision carries the signature of the body that made it and
  names who answers; unsigned, it binds no zone. One that changes a subject's
  standing is contestable under that zone's review route.
- The Federation Agreement gains required cells (parties by terminator and
  signing authority, per-direction factor signed by the receiver, what
  crosses, which sovereignty constraints each party enforces, the dispute
  route and its deadlines) and forbidden cells. Nothing outside the signed
  agreement is a term. Amendment is by both parties and prospective; a party
  alone may only lower, suspend, sever, or let expire. The agreement's
  existence and each direction's factor are visible to both zones' subjects.
- Reciprocity by default is gone: a factor is signed by the zone that
  receives, for one direction. The hub signs nothing for a spoke.
- `specifications/conformance/federation-v1.json`: sixteen vectors, FD01 to
  FD16.

This adds MUSTs and so requires a MAJOR release under `VERSIONING.md`. It
remains unreleased; published tags are unchanged.

### Who may open an amendment, and what it cannot reach

**Finding:** Governance's amendment process could be opened only by the
council. The lineages a rule binds got a notice and a comment period, and the
section that said what an amendment may not touch stopped at four elements.
Nothing said how an amendment binds against acts in flight, whether making one
is itself an act under the recursive constraint, or whether a change to a
declared constant had to answer any measurement.

- Governance gains Section 11.4 (Who May Open an Amendment): a zone MUST
  publish the route by which a lineage bound by a rule opens the amendment
  process, and MUST declare the recurrence at which it opens. A bound lineage
  MAY seek a rule's repair by that route once the recurrence is met; the
  filing cites the records and is the proposal of step 1 without the
  council-support threshold. The governing authority is the party in breach
  and MUST attend: open the notice period or publish a contestable refusal
  within the charter's deadline. A filing that cites no record is not a seek;
  an unbound lineage has no standing. The council's thresholds are unchanged.
- Governance gains Section 11.5 (How an Amendment Binds, and What It Cannot
  Reach): an amendment MUST cite the records it answers, and a change to a
  declared constant MUST cite the measurements; one that cites nothing is not
  valid. An amendment binds forward at the first evaluation after
  ratification, re-evaluates nothing, and creates no retroactive breach.
  Making one is a consequential act of the governing authority under the
  recursive constraint, and an amendment the governor's E does not support is
  not made, whatever the vote. No amendment reaches the immutable elements,
  the route's existence and publication, the declared recurrence, a veto, or
  what no repair tier may change; one that touches them is void and the
  charter stands.
- Transparency gains two rows: the route and the declared recurrence are
  publicly accessible; amendments are published with the records they cite.
- Four threats added to Security Considerations: the barrage, the rule
  drifting while acts close, amendment as bypass, the vote above the gate.
- New suite `specifications/conformance/charter-amendment-v1.json`, eighteen
  vectors, AM01 to AM18.

### Whether a consequential action ran is attested where it executes

**Finding:** The audit recorded a denial as what happened. A denial is what
the PEP decided; whether the action ran is witnessed at the execution boundary,
and nothing said a decision record could not stand in for it. The set carries
an observation record for consequential actions (#129) and no rule that reads
it.

- KTP-CORE gains Section 7.6 (Execution Observation): a decision record
  attests the decision; whether a consequential action ran is attested only
  by an execution observation made at the execution boundary and bound to the
  decision; a dispatch is not an effect, and a confirmed effect is a further
  state of the observation record of #129; a decision with no bound
  observation is unverified and MUST NOT be reported as an action that did
  not execute; a denial with a bound observation of dispatch is a bypass, a
  conformance failure recorded as such, opening a breach record. KTP-REPAIR
  enters the informative references. Terminology gains *Execution
  Observation* (vocabulary change; a new term, mapped in MIGRATION.md).
- KTP-AUDIT's Decision Outcome records what was decided; the example gains its
  observation line.
- Three vectors in `specifications/conformance/execution-observation-v1.json`.

### The boundary is declared

**Finding:** The zone boundary was a perimeter with a gateway on it. Nothing
declared what was inside it, who was entitled to stand in it, who outside it
an act could reach, or where the zone's authority stopped, so "outside" had no
meaning a vector could check.

- KTP-ZONES's Zone Boundary gains the declaration: a zone MUST declare its
  boundary in its deployment profile (resources, entitled subjects, affected
  outside parties with the review route each is owed, jurisdictions, authority
  limits); a Zone Gateway MUST deny an act on an undeclared resource and
  standing to an unentitled subject, recording the review route when a denial
  affects an outsider; a zone MUST NOT act beyond its declared authority; a
  zone that declares no boundary makes no conformance claim; an enclosed zone's
  declared resources MUST NOT exceed its enclosure's.
- `schemas/deployment-profile.json` gains the required `boundary` object;
  `specifications/deployment-profile.md` documents it. The example profile the
  declarations gate checks, `/deployment_profile` in
  `specifications/conformance/demand-supplier-v1.json`, carries one, and the gate
  reads its required sections from the schema.
- Five vectors in `specifications/conformance/zone-boundary-v1.json`.

### Six named limits from the v3.0.0 release decision

**Finding:** The v3.0.0 release proposal (#182, Section 1.5) named six places
where the set contradicts itself and this release does not resolve the
contradiction. Each enters KTP-CORE's Limits section as a statement of what
the set does not yet state, with the condition that would convert it, so that
no implementation promises past it.

- Core, L17: the cryptographic floors (the minimum TLS version, the minimum
  AES key size, and when hybrid post-quantum signatures are required) are
  stated in more than one document, and the statements differ.
- Core, L18: not every penalty and debit names the quantity it lands on. The
  federation trust factor names its operand and is outside the limit.
- Core, L19: quarantine admits an agent at a Trust Score of 20, below the
  Hibernation threshold of 22.
- Core, L20: a zone whose Mass Ceiling is below 95 cannot deliver Admin Mode,
  and the set does not state how infrastructure is modified there.
- Core, L21: the set states two end conditions for a sponsorship stake.
- Core, L22: the celestial validity caps are not reconciled with the Trust
  Proof lifetime of Core Section 7.5.
- Core's informative references gain KTP-RECOVERY and KTP-CELESTIAL, which
  L18 and L22 cite.

Class: MAJOR, through the release decision (#182); this entry rides it. No
MUST is added or altered.

### L23: a number that is digested or compared has no single written form

**Finding:** Implementing the vectors exposed that the set fixes no written
form for a number whose bytes are digested or compared. A repeating value,
such as one third of the hundred-point allocation, or a decimal with more
significant digits than an IEEE 754 double holds, can be written more than one
way. Found by @martherus.

- Core, L23: the gap is named, with the condition that converts it.

Class: Clarification. No MUST is added or altered.

### The bounds of a delegation are the ones it states

KTP-HUMAN requires a delegation to bind its operation, resources and
parameters, and forbids dividing an operation to evade a cumulative limit.
Neither sentence said what an enforcement point does when it is handed an
instruction in words and no stated limit, when a stated limit is not a usable
number, or over what a cumulative limit is counted. KTP-CORE Section 6.8
already answers the first two for every input: an undefined input does not
resolve toward permission. Four sentences in Delegation and two in No Safety
Override now say so for a delegation's bounds: a bound the delegation does not
state is undefined, a numeric limit that is not finite and non-negative is
undefined, text that accompanies a request is not the delegation, and a
cumulative limit runs across every request under the delegation.
Clarification: no MUST is added, and no conformant implementation changes.
Found by the corpus audit, after an adapter written to the public decision
table read a limit out of an instruction that refused it.

### Software-substrate execution profile (D-009)

**Finding (#124 / #131):** The envelope anticipated software substrates without
fixing their demand magnitudes, capacity-condition observations or exact
consumption-decision binding. The opt-in `software-substrate-execution-v1`
companion supplies those declarations and a separately signed decision bound to
the actual invocation, ordinary proof, readiness, evidence and current state.
The schema, deterministic contract/schema fixtures and CI runner accompany it;
A/E computation remains implementation-defined. See MIGRATION.md for adoption.

### `moment_criticality` leaves the Risk Factor

**Finding:** the carriage interface named `moment_criticality` as the standing
supplied input and L14 said the action request supplies it, while the same
value was a weighted term in `R`. A request that reports a quiet moment lowers
`R` and widens what passes `A <= E`; the party the protocol constrains supplied
the number that loosened the constraint. Proposed in #161.

- Core aggregates five weighted inputs. `moment_criticality` is described as a
  demand input: `A` is non-decreasing in it, a profile that fixes its own
  magnitudes gives it no ceiling, it enters only as L11 permits, and L14 is
  rewritten as the rule for a demand input. The carriage interface no longer
  names a standing supplied instance.
- L14 states the supplier rule: an externally supplied input enters only on
  the demand or supervision side, is never supplied by the requester or a
  party acting for it, and its supplier is declared.
- Every published weight profile renormalizes proportionally to two
  decimals, with the rounding residual on the largest remaining weight, and
  sums to exactly 1.00. The rule is stated once so it applies the next time an
  input enters or leaves.
- Sensors adds a third contribution type, "demand" (raises `A` only), and
  moves the `moment_criticality` section to the end of its chapter as a demand
  input. A demand input is not configured as a sensor factor; its feed table
  stays as an informative description of how a supplier derives the value.
- The deployment profile gains a `demand_inputs` declaration (supplier, unit,
  source per input). `risk-factors.json`, `deployment-profile.json`,
  `trust-proof.json` and `sensor-config.json` follow; the declaration checker
  and the weight regression gate check five factors and the new declaration.
- `risk-factors.json`, `trust-proof.json` and `sensor-config.json` take v3
  identifiers, and the published v2 files are kept byte for byte as
  `risk-factors-legacy-v2.json`, `trust-proof-legacy-v2.json` and
  `sensor-config-legacy-v2.json`, as `deployment-profile.json` and
  `transaction-record.json` were; `moment_criticality` leaves the sensor
  configuration's `dimension` enum, because a demand input is not a sensor
  factor. The first draft rewrote the v2 Risk Factors
  schema in place, so one published identifier named two schemas: a validator
  that fetched it from its published address rejected every five-input
  context, and the preserved v2 transaction record, which refers to it,
  changed meaning. Found by @martherus while implementing the vectors.
- The signed trajectory fixture is regenerated from the repository's own test
  keys over the five-input Risk Factors object.
- `specifications/conformance/demand-input-v1.json` (11 vectors) fixes the
  declaration and evaluation boundaries: a declared supplier's value raises
  `A` only; a requester or a party acting for it as supplier is refused; a
  missing declaration, a stale value and a differently bound value read as
  the most critical moment; six-factor and non-summing profiles are
  invalid; the renormalization rule reproduces the Stadium profile; the
  kickoff example still vetoes.
- The vectors and Core's worked examples carry exact values. The first draft
  rounded each term to three places, so the kickoff example read R = 0.540
  and E_trust = 43.70 where Core's formulas give 0.53975 and 43.72375, and
  an implementation that computed exactly failed the vectors. The weight
  regression gate now recomputes them. Found by @martherus.

A conformant implementation that aggregates six inputs, or that accepts the
criticality value from the action request, stops conforming, so this requires
a MAJOR release under `VERSIONING.md`. It remains unreleased; published tags
are unchanged.

### The hand-back: no silent abandonment

**Finding:** A denial that left the human party with no recipient, no contest
path and no repair path was indistinguishable from a stricter mode. The set
had the stop and not its destination.

- `specifications/hand-back.md` enters the set (MINOR; obligations bind
  implementations that declare the capability): a stop inside a managed
  relation cannot be expressed without its destination; the hand-back is
  authored at grant and resolved at stop; a recipient whose capacity is
  exhausted parks it as an unreachable channel does; clearance is typed; leases by
  consequence class; recourse is a sum; hysteresis is adjudicated;
  reconciliation gates relational reissue by KTP-REPAIR's record; the
  unmanaged regime is answered uniformly by standing, never by credential
  state. New terms, each with this document as home: Hand-Back, Clearance,
  Lease, Consequence Class, Managed and Unmanaged Identity, Delegator,
  Recourse, Hysteresis Ledger (vocabulary change; mapping in MIGRATION.md).
- `schemas/hand-back.json`; the optional `hand_back` section of the deployment
  profile, with each recipient's capacity binding; seventy-three vectors in
  `specifications/conformance/hand-back-v1.json` in sixteen families, bound by
  level.
- KTP-CONFORMANCE: the hand-back row in the level table and the claim slot.
  KTP-ENFORCE: a declarer MAY omit the numeric denial fields toward the agent;
  one code and body SHOULD answer an identity with no standing. KTP-TRANSPORT:
  the same SHOULD. KTP-EMERGENCY, KTP-HUMAN and KTP-CORE gain pointers.

### A claim names its substrate profile

**Finding:** A conformance claim named a level and a status label and nothing
about what the implementation runs on, so the level's test IDs had nowhere to
run. The set carries its first execution profile (#124) and no rule that a
claim must name one.

- KTP-CONFORMANCE's claim format gains `under [Substrate Profile]`, the
  profile's versioned identifier: a claim MUST name the substrate profile it
  is made under, the level's specified test IDs run under it, a claim naming
  none MUST NOT be made, and a claim naming a profile the set does not carry
  is not a claim under this specification. Terminology gains *Substrate
  Profile*, with the software-substrate execution profile as the first
  (vocabulary change; a new term, mapped in MIGRATION.md).
- Three vectors in `specifications/conformance/claims-substrate-v1.json`.

### Conformance is claimed, not certified

**Finding:** the conformance document promised certification it could not
perform. Of its 87 named test IDs, 84 had no inputs, outputs or pass criteria,
so "pass 100% of required tests" could not be executed; no certification body
was ever authorized, so Full could not be reached; and the set's own limit L2
says nothing certifies itself from inside. Proposed in #163.

- KTP-CONFORMANCE is retitled "Conformance Requirements: Levels, Testing, and
  Claims". Certification, Self-Certification and Third-Party Certification
  leave its terminology; Status Label, Conformance Claim and Independent Party
  enter.
- The Certification Process section becomes Claim Status: four labels
  (proposed, specified, tested, independently reproduced), earned only by
  published evidence; making a claim; independent reproduction; keeping a
  claim current. A withdrawn claim is marked, never deleted.
- Independence is the nine-relationship test, assessed at the date of the
  run, stated in the document's own words; the maintainer's own runs are never
  independent.
- Full requires independent reproduction of its specified test IDs. No party
  meets the independence test today, and the text says so.
- Every test ID is labelled in place: five are specified (TO-B-005 and
  FAIL-001 by outage-safety-v1, TO-S-005 and TO-F-002 by oracle-consensus-v1,
  PEP-B-002 by capacity-gate-v1); 82 are proposed and cannot be counted
  toward a claim.
- The claim format carries the label and the run counts; the example's
  numbers are true at this version.
- The level table's Standard Oracle mesh row reads "4+ nodes", matching the
  requirement text it had contradicted (a clarification riding this change).
- KTP-PROBLEMS' summary of certification, CONTRIBUTING's evidence vocabulary,
  and KTP-CRYPTO's FIPS heading (a homonym) are brought into line.

A published claim in the v2.1.0 format must be restated with a label and
counts, and what a Full claim requires changes, so this requires a MAJOR
release under `VERSIONING.md`. It remains unreleased; published tags are
unchanged.

### The composition limit

**Finding:** the corpus audit, read against the aggregation algorithm. L3 says
composition merges causal action contracts before evaluating risk, and a reader
takes that as delivered. No step of the aggregation combines the consequences
of separate requests: each request is evaluated alone, A for that request
against E at that moment. A consequence split across tools, agents, routes,
time, or the identities of one beneficiary passes every per-request evaluation
while the whole exceeds what one request would be permitted. The published
attack cases name each of those splits.

- Core gains L15, a declared limit: composition across requests is not yet
  required, and the specification says so where a reader would otherwise infer
  the opposite. L3 now points to it.
- A conformant implementation MUST NOT present a per-request limit as a bound
  on the combined consequence of several requests.
- An implementation that does compose consequences across requests MAY say
  so, and the claim carries its own status label.
- The test is the published case set, cited by name and tag; the cases read
  the governed world, not the decision record.
- The entry states what converts it: composition before risk evaluation of
  every request sharing a declared consequence measure and window, against
  one atomic reservation of the remaining budget, released only on
  authenticated evidence of non-dispatch, with declared joint operations
  sharing the reservation; a ceiling summed over a lineage is named as among
  what is owed.

This adds a MUST NOT and so requires a MAJOR release under `VERSIONING.md`. It
remains unreleased; published tags are unchanged.

### Celestial's exponential degradation curve decays

**Finding:** KTP-CELESTIAL's exponential degradation curve wrote its constant
as `ln(0.5) / half_life`. That constant is negative, so the curve rose: an
Extended Trust Proof gained e_trust the longer its agent went without
verification, the reverse of the section's last paragraph and of the linear and
step curves beside it. The line also called the curve "more conservative",
which holds only for some half-lives and never at the end of validity, where
the linear curve reaches zero and the exponential one does not. The defect is
in every release since v1.0.0. Found by the corpus audit; recorded as SN-006.

- Celestial, Degradation Curves: the constant is `ln(2) / half_life`, so
  e_trust halves every half-life, and "(more conservative)" is removed.

Class: Clarification. No MUST is added or altered.

### Induced Conservatism is a named threat (TM-D-005)

**Proposed by @kimosmond-del** on #146 (2026-10-07). KTP-CORE's Security
Considerations describe an attacker who raises R to deny service, but the
threat model gave that attack no ID, actor, rating, attack tree or residual
risk. Every fail-safe and fail-closed rule in the set is sound against an
adversary who wants permission; to an adversary who wants denial, the same
rules deliver the attack.

- Threat Model, Threat Actors: the Conservatism Exploiter, an actor defined
  by its goal rather than its capability.
- Threat Model, Denial of Service: TM-D-005, Induced Conservatism. Fail-safe
  mode is named as the delivery mechanism, not a mitigation.
- Threat Model, Attack Trees: "Freeze the Zone".
- Threat Model, Residual Risks, the top-risks table and the Threat Catalog:
  TM-D-005 at HIGH.
- Three corrections: TM-D-002's mitigations resolve unavailable feeds per
  Sensors Section 6 (Sensor Quality and Validation) instead of using the last
  known good value, which that section forbids; TM-TO-005's impact is HIGH, because unverifiable time
  rejects every ordinary proof zone-wide under SR-012; SR-014's rationale
  covers confidentiality and integrity, and points availability under induced
  conservatism to TM-D-005.

Class: Clarification (#146). The threat model names a threat the set already
describes; no behavior changes and no conformant implementation changes.

### The L11 direction rule for normative content

**Finding:** L11 stated one rule for norm content, that it must not rewrite
the aggregation, which bars one mechanism and states no direction. The set
says tighten-only, floor-only or fresh-evaluation five times over for
readiness, delegation, emergency approval and the envelope, and never for
normative content; nothing said what a favorable verdict was worth, which
supervision the normative rail could release, that importance is not capacity,
or what an adjudication token binds.

- L11 gains five paragraphs. Norm content restricts and never widens, on any
  outcome this specification orders, against the result produced with no norm
  content applied, for every shape, every source and any combination. A
  favorable verdict satisfies the gate it answers and nothing else, and answers
  only the action, whole, and the actor it adjudicated. The normative rail
  releases only the increment it raised, as a signed act, never below the
  environment's level and never another rail's. A judgment that an action
  matters is norm content, may raise demand or supervision, and is never the
  reason a limit is not applied. An adjudication token is bound by digest to
  the action, actor, grant, evidence, zone, epoch and time it judged, voids on
  any change, and when void is absent.
- `schemas/adjudication-token.json` publishes the token payload: the bound
  fields and whether the verdict is favorable, nothing else.
- `specifications/conformance/adjudication-token-v1.json` publishes
  twenty-three boundary cases: no widening by any shape or combination,
  fragment and transfer refusals, release limits, importance, binding and
  absence. They define no formula.
- An implementation records the no-norm result for each evaluation and which
  rail raised each increment of supervision, so that absence has a value to
  fall back to and a release has an increment to release.

Five MUST-bearing sentences enter L11, so this requires a MAJOR release under
`VERSIONING.md`. It remains unreleased; published tags are unchanged.

### Definitions: one home per term

**Finding:** a term defined in more than one document was defined more than
once, and the copies had drifted. Attenuation derived E_base from Proof of
Resilience and trajectory history, Core from Proof of Resilience and lineage;
Audit's Attestation was issued by the Trust Oracle after a successful
transaction, while Oracle's confirmed some fact about an agent or transaction.
Attenuation headed its entries for A and E with the law's plain glosses,
"Autonomy" and "Environmental Stability". Lineage named one agent's history
while the governance, composition and repair texts used it for the group a
rule binds. Trajectory, Risk Factors, Sponsorship, Mass, Context Signals, the
Kinetic Envelope and four of the five Trust Tiers had no Terminology entry in
any specification. The release proposal published the rules and the
directions (#182 §2); the definitions are the maintainer's.

- Each term below is defined once, in the Terminology section of its home.
  Every other entry for it is a one-line pointer to that home and defines
  nothing.
  - KTP-CORE: Base Trust (E_base), Action Risk (A), Effective Trust Score
    (E_trust), Risk Factor (R), Trajectory, Trajectory Chain, Risk Factors,
    Soul (Sovereignty Veto), Soul Veto, Mass, Context Signals, Kinetic
    Envelope, External Root, Person, Episode, Trust Proof and the Zeroth
    Law.
  - KTP-ENFORCE: Trust Tier, Silent Veto, Adaptive Dormancy, Policy Decision
    Point (PDP), Policy Enforcement Point (PEP), and the five tiers: Admin
    Mode, Operator Mode, Analyst Mode, Observer Mode and Hibernation.
  - KTP-IDENTITY: Proof of Resilience, Lineage, Sponsorship and
    Sponsorship Bond.
  - KTP-ORACLE: Attestation. KTP-ZONES: Blue Zone. KTP-LEGACY: Legacy
    System. KTP-CRYPTO: Threshold Signature.
- The pointers: in Core, Adaptive Dormancy, Blue Zone, Lineage, Policy
  Decision Point (PDP), Policy Enforcement Point (PEP), Proof of Resilience,
  Silent Veto, Sponsorship Bond and Trust Tier; in Enforce,
  Action Risk (A), Effective Trust Score (E_trust), Hibernation Mode and
  Soul Veto; in Attenuation, Autonomy (A), Environmental Stability (E),
  E_base, Risk Factor (R) and Zeroth Law; in Identity, Trajectory Chain; in
  Audit, Attestation; in Oracle, Threshold Signature and Trust Proof; in
  Zones, Cyan Zone, Deep Blue Zone and Green Zone; in
  Migration, Green Zone and Legacy System. "Autonomy" and "environmental
  stability" stay the law's plain glosses and head no definition.
- The fifth tier is Hibernation, as the threshold table, the Trust Tier list
  and SN-004 name it.
- Blue Zone is one generic head: a zone in which KTP is enforced at a
  declared Enforcement Class, Green, Cyan, Blue or Deep Blue, each with the
  requirements of its section of KTP-ZONES. The Wild enforces no KTP and is
  not a Blue Zone.
- The Risk Factors are five weighted inputs and the Soul veto, the count
  #164 set. In the Trust Proof the five travel under `context` and Soul
  separately under `soul`. Soul is never a weighted input, and the
  criticality of the moment is a demand-side input that raises A and never
  enters R (L14). The count departs from #182 §2.1's "six weighted inputs"
  and "no wire change", which predate #164. The `context` and `soul`
  wording follows @martherus on #182.
- The Soul Veto has one home, in Core beside Soul. Its entry names a declared
  framework that cannot answer, which KTP-SENSORS already resolves to the
  veto.
- Lineage carries both senses: a line of agents linked by sponsorship
  descent with each agent's stage in it, and the party a rule binds. The
  stage derives from generation alone, as KTP-IDENTITY Section 8.4 already
  requires. A person has no lineage.
- KTP-IDENTITY Section 6.4 no longer calls intrinsic E_base 80 "the
  Guarantor threshold", and MIGRATION.md Section 2.7 no longer sets a
  stage-3 threshold at `intrinsic_E_base > 80`. Both read as a stage
  boundary, which KTP-IDENTITY Section 8.4 rules out. 80 stays one of the
  bond's closure conditions, beside duration expiry, and L21 now names
  both; when a stake ends is L21's question. Vector FD27's reason text drops
  the phrase too. The 2.0.0 entry below stands as released.
- The episode, which Limits L1 and L6 use and no entry defined, gains a
  minimal entry in Core (#182 §2.3).
- Limits L4 gains an informative note: W <= J is the should-gate of Tamed
  Autonomy, which this specification neither defines nor evaluates (#182
  §2.3).
- Three requirements change with the vocabulary (#182 §2.3). KTP-PRIVACY's
  PBD-001 cites the DECISIONS.md process where it named a Privacy Working
  Group, and a new purpose no longer requires Technical Committee approval.
  Neither body was ever constituted. KTP-PROBLEMS still names both in its
  mitigations; that text is unchanged. DECISIONS.md has no privacy-specific
  review, and none is added here.
  "Constitutional Laws" is HISTORICAL: the Deep Blue and Blue class profiles
  require full KTP enforcement, and the parenthetical "all seven
  Constitutional Laws" is struck.
- `constitution.txt`, Article IV: Section 1 said the veto "generates no
  appeal". It now says a correctly evaluated veto cannot be overridden while
  explanation, review and factual correction remain available. The Article
  table reads "Denial without override".
  Section 2(b) drops "no explanation beyond the numbers", which Section 1
  and KTP-HUMAN's explanation requirement contradict.
- `glossary.md` follows the homes. Each entry with a home carries that
  home's definition and names the home, and E_base, E_trust, R and Soul take
  their heads' full names. Sponsored, Independent and Guarantor name their
  generations, and Independent no longer says the bond has closed, which
  KTP-IDENTITY Section 8.2 contradicts.
- Blue Zone's head also says that Blue names one of the four classes, and
  that a class is written with the word class or by its section.
- Base Trust (E_base) names the terms of the composition for every subject:
  the Proof of Resilience, the External Root term and, where the zone
  declares a peer share, Peer Signals (KTP-CORE Section 5.1). It named the
  root instrument for a person only.
- Admin Mode's Mass Ceiling condition is a software agent's; KTP-ENFORCE
  Section 5.1.1 already exempts a person from it.
- Proof of Resilience names the three conducts KTP-IDENTITY Section 5.1
  attests: successful acts, graceful degradation and correct recovery.
- Trust Proof and Threshold Signature were each defined in two documents
  (#229). Core's Trust Proof entry takes the issuer from Oracle's and names
  its contract, specifications/trust-proof.md; KTP-CRYPTO keeps Threshold
  Signature; Oracle's two entries point.
- The body follows the heads. KTP-ATTENUATION's two sections are headed
  Action Risk (A) and Effective Trust Score (E_trust); KTP-GOVERNANCE's
  Section 4.3 is Governor Action Risk Calculation, its table is headed
  Base Action Risk (A), and its governors have Action Risk and E; KTP-ORACLE
  calculates the Effective Trust Score (E_trust) and its actions have Action
  Risk (A); KTP-CORE Section 4.1 labels A the same way. The constitution,
  the README and the learn pages keep "A = Autonomy": it is the law's plain
  gloss. In KTP-ZONES and KTP-CORE L20 the Blue class is written "Blue class
  zone". KTP-ENFORCE's sections are headed Hibernation; KTP-ORACLE's node
  diagram counts seven signal domains, as the catalogue has; KTP-ZONES'
  abstract and the constitution's Article VIII call a Blue Zone a zone, not
  a network segment; the constitution's Article III speaks of three lineage
  stages and of a sponsor staking Base Trust (E_base); the Kinetic Envelope
  entry places its vectors in specifications/conformance/.
- KTP-ATTENUATION, KTP-AUDIT, KTP-MIGRATION and KTP-ORACLE declare the KTP
  documents their entries point to.
- `README.md` and the learn pages follow: the README's veto is "without
  override"; on the learn pages a Blue Zone is a zone, and the inputs are
  five weighted inputs and the Soul veto, with `moment_criticality` beside
  them as a demand-side input.

Class: Vocabulary, through the release decision (#182); this entry rides it.
No MUST is added and nothing on the wire changes. The old-to-new mapping is
in MIGRATION.md.

### R is defined once; Risk Domains are an informative technique

**Finding:** Sensors Section 2.3 and Core Section 5.2.1 defined the Risk
Factor a second time, as a weighted composite of node, neighborhood, and
global values at 0.30/0.40/0.30, beside Core Section 5.2's weighted sum of
the six inputs. The catalogue has no node/neighborhood/global axis, the Risk
Factors schema admits no such keys, and the deployment profile had nowhere to
declare those weights. At least one implementation computed R from the
composite. Reported on #144 (2026-10-05); implementation evidence on the same
issue (2026-10-10) found that the two definitions could not coexist and kept
the six-input sum as the contract, with spatial aggregation inside an input.

- Core, Section 5.2.1: the composite formula is removed. R is defined once,
  in Section 5.2. The subsection points to Sensors for the technique.
- Sensors, Section 2.3: informative. The three levels are three sensing
  scopes of one input, aggregated by Section 2.2's feed aggregation into the
  value that input takes. The weights are feed weights, not Risk Factor
  weights. The `risk_domains` configuration block is replaced by Section 2.2's
  feed configuration for one input, and the worked scenarios are restated for
  one input.
- Conformance: Risk Domains are no longer a requirement at any level. The
  "Risk domains" row of the level comparison and the Standard-level
  requirements to implement three domains and aggregate across them are
  removed; CT-S-002 is retired and its number is not reused.
- Transport: the zone-state response example no longer carries a
  `risk_domains` object. It was never a schema field.
- Problems: "pre-digested Risk Domain scores" reads "aggregated inputs".

Class: MINOR (#144), on the D-006 precedent. The set contradicted itself,
Core's form was always the contract, and the change moves an implementation
that followed the other copy. No MUST is added or altered. The migration
entry gives the old-to-new mapping.

### Consequential-action execution and evidence (D-012)

**Finding (#129 / #139):** A signed consumption decision alone does not establish
release-time validity, replay continuity, aggregate budget safety or target effects.
The opt-in companion adds release revalidation, durable request identity,
conservative shared reservations and authenticated reconciliation. Its signed
correlation record distinguishes withheld, dispatched, effect confirmed, no effect
and unknown; only authenticated non-dispatch releases a held reservation. The
schema, modeled contract/schema fixtures and CI runner do not certify a runtime.
See MIGRATION.md for adoption after the software-substrate profile.

### Operation-specific human eligibility and privacy evidence

**Forced by F11 and the approved Option 1 contract (2026-09-07):** the human
specification assigned general scores from tenure, seniority and peer opinion;
review could confirm arithmetic without correcting an individual error; privacy
promised erasure by redacting signed records or deleting one key. These rules
conflicted with purpose limits, meaningful contestability and signed history.

- Human authorization now requires explicit operation qualifications and grants,
  with independently authenticated actual-executor type. Human supervision and
  delegation transfer no score or readiness and cannot waive capacity or Soul.
  Human sessions retain normal usability while ordinary proofs remain bounded
  to ten seconds. Software-agent readiness remains mandatory for the executor.
- The active unreleased deployment schema adds `human_policy`; absence disables
  human acceptance rather than enabling old scores. The profile pins purpose,
  criteria, permitted issuers, governance, review and retention declarations.
  Versioned, explicitly satisfied evidence must be active in trusted state.
- Individual corrections change active evidence and invalidate dependent
  decisions. Review must have real correction powers and remain accessible
  during denial. Governing rules themselves remain contestable through their
  legitimate authority, without discretionary safety overrides.
- New privacy-v1 encrypted storage wraps exact evidence bytes with AES-256-GCM
  and signs the complete contextual envelope. Old trajectory formats/signatures
  remain unchanged. A redacted derivative is not the original signed record.
- Erasure accounting binds the exact inventory, disposal method and independent
  evidence, includes backups/keys/recipients/shared records, and exposes retained
  exceptions. It never clears revocation. After key destruction, outer integrity
  may remain verifiable while original evidence reconstruction is unavailable.
- Universal personal-data retention periods, permanent retirement archives,
  automatic legal-compliance claims, and security-to-human-ranking reuse are
  replaced with bounded, purpose-specific obligations. Original plaintext copies
  require explicit disposition; new encryption alone does not erase them.

Four new closed schemas, two companions, real envelope cryptography and focused
eligibility/receipt tests are CI-gated. Decision and receipt bodies are explicitly
unsigned; the helpers do not authenticate the trusted context, issue human
proofs, provide a reviewed authorization adapter, implement review, or perform
production inventory discovery/key management/erasure. Twenty-eight downstream
runtime scenarios state those remaining obligations separately.

Canonical contracts: [human eligibility](specifications/human-eligibility.md)
and [privacy evidence](specifications/privacy-evidence.md). This implements the
approved alignment with permission/protection separation, no override, meaningful
contestability and contextual information flows; it does not edit the graph or
claim empirical or legal validation.

### Historical resilience and current operational readiness

**Forced by F08 and the approved readiness design:** the profile required
inactivity decay that the historical PoR formula did not implement. The
replacement preserves admissible historical achievements and adds independently
assessed, operation-scoped readiness as a mandatory prerequisite. Readiness is
neither a new score nor a source of standing; every existing grant, capacity,
sovereignty, ceiling and supervision restriction remains binding.

- Deployment v3 requires `standing_policy` with the exact readiness profile ID,
  version and canonical digest. It rejects `standing_decay_rate`. The published
  original v2 schema is preserved byte-for-byte for historical interpretation;
  no older profile may bypass an installed readiness acceptance floor.
- Three closed readiness-v1 schemas define profiles, signed assessments and
  signed decision sidecars. The latter bind a complete ordinary proof and exact
  actual request to the active assessment and authenticated epoch. Existing
  trajectory `action.details` carries the complete sidecar under both signatures;
  the closed trajectory envelope is unchanged.
- Freshness runs from the oldest required observed check. Re-signing, heartbeat,
  replay and restart cannot refresh evidence. Relevant configuration changes,
  expiry and known invalidation stop dependent operation. Ordinary proofs retain
  their ten-second maximum and must not outlive required readiness.
- A predeclared, independently authorized assessment path permits safe
  requalification without awarding crisis credit or restoring old permissions
  automatically. Existing agents start with readiness unestablished for covered
  scopes. Policy migration cannot weaken emergency-policy amendment controls.
- `scripts/readiness.py` verifies supported real signatures and exact-scope
  semantics. Its regression suite is a CI gate. Downstream lifecycle cases state
  the remaining registry, assessment, atomic issuance, durable revocation and
  execution requirements; the reference helper does not implement those systems.

This refines graph claim CL332's anti-dormant-privilege objective through current
readiness. It retains C1121's witnessed upgrade continuity and avoids adding the
decay penalty identified by CL784. The existing adversity-dependent evidence
curve, tier attainability and assessment accessibility remain uncalibrated; this
change does not claim to resolve them.

Canonical contract: [`operational-readiness.md`](specifications/operational-readiness.md).

### Complete trajectory signatures and legacy transition

**Finding:** F02 of the external v2.1.0 review (2026-09-06). Identity claimed
that dual signatures covered a complete transaction record, but its formulas
omitted chain identity, sequence, previous/current state, and other fields.
Changing those fields did not change the published signature inputs.

- The explicit `ktp-trajectory-v3` format signs the complete record body
  using JCS and role-bound compact JWS. The Oracle also covers the exact
  agent signature and all its attestation metadata. The completed record
  hash covers both signature envelopes and excludes only itself.
- The active schema uses the v3 namespace and rejects unknown fields and
  invalid chain-start shapes. The original v2 schema remains byte-for-byte
  intact as `transaction-record-legacy-v2.json` for archive interpretation.
  There is no automatic conversion or fallback to partial signatures.
- Commitment to the proposed signing payload and the later selection of
  the exact final record hash are distinct, nonrecursive steps. Both bind
  the authenticated chain context; competing signature envelopes cannot
  silently change an accepted head.
- Legacy standing can carry forward only through independent revalidation
  and an authorized checkpoint binding the preserved archive/head, approved
  state, target profile, and new genesis. Durable cutover and single-use
  lineage transition controls prevent restart or alternate checkpoint IDs
  from restoring legacy authority or creating competing successors.
- A reference verifier and real signature regression fixtures cover field
  tampering, canonicalization, keys/roles/profiles, and supplied checkpoint
  bindings. Separate lifecycle vectors require downstream consensus,
  durable head/cutover storage, and migration activation tests. The helper
  is not an authorizer and does not certify governance or a live Oracle.

### Oracle agreement under Byzantine faults

**Finding:** F01 of the external v2.1.0 review (2026-09-06). The five-node
mesh's `2f + 1` rule allowed three-vote decisions while claiming tolerance
of one Byzantine node. Two groups could share only that faulty node and
commit conflicting records. A majority of signing shares does not establish
a single agreed history.

- The mesh now requires an authenticated roster, explicit fault budget, and
  integer decision quorum satisfying `2q - N > f` and `q <= N - f`, with
  `N >= 3f + 1`. The five-member default requires four votes. Protected
  changes pause when the established quorum is unavailable; timeout and
  emergency mode cannot reduce it.
- A normative consensus companion replaces the unsupported simplified
  PBFT sketch with an integration contract for a named, versioned, reviewed
  protocol. It requires authenticated vote context, durable voting/lock
  state, safe view changes, verified committed heads, and authenticated
  membership transitions requiring both old and new quorums. Key-share
  thresholds remain distinct, and stronger operation approvals remain.
- Recovery no longer treats healthy-node counts, restarting a member, or
  choosing between conflicting committed records as safe recovery. A
  conflicting committed history is a security incident that fences the
  affected state. Consensus safety does not promise bounded progress during
  an arbitrary partition.
- The deployment-profile schema and checker reject unsafe declarations.
  Regression tests reproduce the old quorum counterexample and verify the
  new intersection bounds. Downstream vectors specify runtime obligations;
  declaration and mathematical tests do not certify a consensus engine,
  signature verification, independent custody, or durable enforcement.

### Failure handling and emergency authority

**Finding:** F05 of the external v2.1.0 review (2026-09-06). Recovery
allowed cached authority for existing sessions during a 5–30 minute
partition despite the ten-second proof limit. A failed risk calculation
could substitute `R = 0.5` and increase capacity; reconstruction used a
conflicting formula. Emergency recipes also allowed permission and reduced
quorums without a complete independent authorization boundary.

- Ordinary proofs now consistently require a positive lifetime of at most
  ten seconds and denial at exact expiration, across every zone and
  conformance level. Sessions, queues, heartbeats, enclosing tokens, and
  outage duration provide no extension. Continuing work must refresh or
  cease through its declared bounded safe transition.
- Failed risk calculations cannot issue authorizing results. Recovery uses
  `E_base * (1 - R)` with authenticated current standing, valid weights,
  original evidence validity, and restrictive handling of unknown inputs.
- The new emergency-capability companion makes the default disabled and
  fixes separate, exact permissions with independent evaluation, bounded
  activation, cumulative budgets, durable audit, and revocation. Emergency
  mode cannot override sovereignty, capacity, or an existing veto.
- Policy changes require at least 90% of the established full governing
  custodian body, 90 days of review, 14 further days of ratification, and
  external review. Those controls also protect roster, verifier, and rule
  changes. Outages provide no waiver. Activation requires at least two
  independent custodians and lasts at most four hours; suspension/revocation
  can be immediate and restoration uses the protected amendment process.
- A policy schema, declaration checker, deployment-profile binding,
  regression tests, and downstream outage vectors accompany the contract.
  They do not verify signatures, governance independence, protected storage,
  or runtime enforcement. The single-administrator reduced-quorum recipe
  and the direct emergency weight-adjustment example are withdrawn.

### Risk-factor weights

**Finding:** F04 of the external v2.1.0 review (2026-09-06). Both the schema
and declaration checker accepted six weights of `0.01`, giving `R = 0.06`
at maximum stress and retaining `E_trust = 84.6` from `E_base = 90`. They
also accepted six weights of `1`, giving `R = 6` and a negative score.

- The declaration checker now requires the six existing factor weights to
  be finite numbers in `(0, 1]` with an exact unit total over their parsed
  decimal representations. The existing positive-weight bounds remain.
  Invalid totals, booleans, nonfinite values, and malformed weight
  declarations are rejected without modifying or rescaling the profile.
- Schema descriptions, Core, Sensors, Conformance, and the deployment-profile
  contract identify the sum check and require validation after reconfiguration.
  Per-feed weights and the independent Soul veto remain separate.
- Regression tests exercise the actual checker, schema, and command-line
  validator, published profiles, and the risk calculation's arithmetic
  invariants. These are validation and arithmetic checks, not a runtime audit.

### Capacity veto and thresholds

**Finding:** F03 of the external v2.1.0 review (2026-09-06). The profile
schema and declaration checker accepted `m_veto = -1`, `m_allow = -0.5`;
at A = 60 and E = 50 the margin is -0.2 and the threshold table selected
stable/allow despite the mandatory capacity veto.

- Core, Enforce, Conformance, and the Kinetic Envelope now require usable
  finite inputs and an independent `E = 0 or A > E` veto before division
  or profile evaluation. A profile or a change in supervision cannot relax
  that veto. A revised action requires a new evaluation.
- Declared thresholds are finite numbers satisfying
  `0 <= m_veto < m_allow`. The schema enforces lower bounds; the checker
  rejects invalid shapes, booleans, nonfinite values, and invalid ordering.
  No upper bound is added. Omission retains the existing zero-threshold
  default and its equality veto; explicit null and equal pairs are invalid.
- The earlier basic flow's immediate ALLOW for `A <= E` is replaced with
  continuation through the margin and remaining authorization checks.
  Permission at equality remains a separate policy question; this change
  preserves the current margin behavior.
- Results and evidence receipts omit `margin` when an earlier check stops
  evaluation. The Audit example follows that rule. Malformed inputs reject
  before constructing a numeric envelope result; the gateway records the
  denial and unavailable inputs without fabricating measurements.
- Threshold regression tests and substrate-independent capacity boundary
  vectors accompany the repair. They do not constitute a runtime audit.

This change tightens the accepted profile contract and adds conformance
requirements, so it requires a MAJOR release under `VERSIONING.md`. It remains
unreleased; published tags are unchanged.

### Trust Tier glossary: five tiers, not four

**Reported by Mike Storm**, from a shipping v2.0.0 Risk Factor producer, in the
same sweep that produced the 2.1.0 erratum.

- The **Trust Tier** entry in the `ktp-core` and `ktp-enforce` terminology
  sections enumerated four tiers — Admin, Operator, Analyst, Observer — where
  the tier table in the same documents and the transaction record's `tier` enum
  carry five. Hibernation is now named in both definitions.

Editorial: a glossary entry is definitional, and both surfaces an implementation
actually reads were already correct, so no requirement changes and no
implementation moves. It rides this release rather than taking a patch tag of
its own, per [`VERSIONING.md`](VERSIONING.md). Recorded as SN-004 for readers
pinned to 2.0.0 or 2.1.0.

A second item from the same sweep — `ktp-conformance`'s Level 1 minimum-dimension
list naming the retired v1 factor names — was verified against the current set
and is already corrected. It needs no change and is noted here so the sweep's
result is complete.

## 2.1.0

**Tag:** `v2.1.0` · **Date:** 2026-09-03 · **Previous:** 2.0.0 (`v2.0.0`, 2026-08-14)

MINOR. One erratum in `ktp-enforce`: §9.1 "Hibernation Mode" still read
*"entered when E_trust falls below 50"* — the v1 threshold — while the tier
table (§5.1), the §5.1.5 heading and the v1→v2 migration table in the same
document all state 22. The sentence now reads 22.

Why MINOR and not PATCH: [`VERSIONING.md`](VERSIONING.md) resolves ambiguity
upward, and this is its own definition of MINOR — *a clarified requirement that
was already implied*. The requirement was never in doubt inside the set (three
normative locations and the migration table agree on 22, and the 2.0.0 release
notes named the threshold move as the change that "would bite you silently"),
but an implementation that gated on the stale sentence changes behavior when it
corrects, and a change that moves an implementation is not editorial. No
conformant implementation of 2.0.0 becomes non-conformant; one that was out of
step with the tier table is now told so. The effect and the interim rule for
v2.0.0 are in [`SECURITY-NOTES.md`](SECURITY-NOTES.md) as SN-003.

**Finding:** reported by **Mike Storm**, from a shipping v2.0.0 Risk Factor
producer, while pinning a v1 implementation to v2 vocabulary and thresholds.
He also swept the tag for surviving v1 thresholds: §9.1 was the only one in
normative prose; every other 95 · 85 · 70 · 50 occurrence (`ktp-enforce`,
`ktp-core`, `ktp-conformance`) is a two-column migration table and correct as
written.

## 2.0.0 — Gödel

**Date:** 2026-08-14 · **Previous:** 1.0.1 (`v1.0.1-provenance`, 2026-07-18)

MAJOR. The break is deliberate and there is no dual-accept period: an
implementation reads v1 or it reads v2. No rename machinery exists anywhere in
the set, the conformant population is small and known, and an agent identifier
re-mints on every generation advance, so the cheap moment to break is now.

Four documents carry a *Changes from v1* appendix — `ktp-core`, `ktp-identity`,
`ktp-enforce`, `ktp-conformance`. `ktp-problems` changed nothing normatively
and takes none.

### Trust Score calculation

- **`E_base` is a hundred-point allocation. The domain weights are removed;
  each term contributes at most its declared share, and the shares MUST sum to
  100.** *Forced by:* the corpus audit — `ktp-identity` §5.3 states Proof of
  Resilience as a *contribution* capped at 70, and `ktp-core` §5.1 then
  multiplied that contribution by a 70% weight. The same 70, spent twice: a
  maxed-out Proof of Resilience was worth 49 rather than 70, and the External
  Root's 30 was worth 9. It is a type error, not a calibration question.
- **Proof of Resilience is stated once. `ktp-core` no longer restates
  `ktp-identity`'s formula.** *Forced by:* the corpus audit — one quantity had
  two signatures in two documents, and neither cited the other.
- **The External Root term is fixed at a share of 30 and is subject to an
  anchor invariant: no composition of `E_base` may consist entirely of terms
  the subject measures about itself.** *Forced by:* the falsification program's
  no-self-certification obligation, which ships as limit L2.
- **An attestation MUST declare its chain terminator and chain length, the
  length MUST NOT exceed the deployment's declared hop bound, and the hop bound
  MUST NOT exceed 12. An undeclared terminator or an over-long chain computes
  the term as zero.** *Forced by:* the falsification program — a cycle of
  agents attesting for one another satisfied the published text.
- **An attestation MUST declare the attestor's exposure and the capacity it
  anchors, and the exposure MUST be irrecoverable and non-transferable — it
  cannot be shed by abandoning the attestor's identity. An attestation
  declaring no exposure computes as zero; a declared exposure found not to
  exist, or found transferable, is misattestation.** *Forced by:* the
  falsification program's root-mass obligation. The shell-company attack
  becomes attributable and priced rather than free.
- **Concurrent attestations score as the maximum single instrument, never a
  sum.** *Forced by:* the falsification program — concurrency is redundancy
  against withdrawal, and summing turned a hedge into an increase.
- **Attestation withdrawal is split by cause: for-cause zeroes the instrument
  immediately; without-cause makes the attestation irrevocably non-renewable
  and it holds to its declared expiry. The attestor MUST state which, the
  deployment MUST declare an adjudicator that is neither attestor nor subject,
  and a for-cause claim that does not survive scrutiny is misattestation.**
  *Forced by:* the corpus audit — v1 priced issuance and left withdrawal
  unpriced, which made withdrawal a weapon.
- **Peer signals occupy a distinct declared term and MUST NOT be folded into
  Proof of Resilience or the External Root. The deployment declares its peer
  share in the Trust Proof, and a relying party MUST NOT compare `E_base`
  magnitudes across deployments declaring different shares.** *Forced by:* the
  §5.1 rewrite — under the allocation rule an undeclared peer term silently
  moves the other two.
- **Ceilings compose under `min()`, the Identity Assurance Level ceilings
  (40 / 80 / 95) join the table, and every ceiling applicable to an evaluation
  MUST be declared in the Trust Proof.** *Forced by:* the corpus audit — real
  ceilings existed in `ktp-identity` §7.1 that the composition never consulted.
- **No class of grant lifts a ceiling. Maturity raises a ceiling; it does not
  contribute standing.** *Forced by:* the corpus audit — seven mechanisms
  granted `E_base` outside the composition, including `ktp-zones` §9.3.6's
  genesis grant of 50 against a generation-0 ceiling of 25.

### Trust Tiers

- **Thresholds move: Admin 95 → 85, Operator 85 → 72, Analyst 70 → 58,
  Observer 50 → 22, Hibernation < 50 → < 22.** *Forced by:* the reachability
  matrix. Four ladders run over one quantity — tier thresholds on `E_trust`,
  generation ceilings and zone Mass Ceilings on `E_base` — with `E_trust =
  E_base × (1 − R)` between them, and the gap between a ceiling and the
  threshold it admits is an `R` budget nobody had ever set. The published gaps
  were 0, 5, −5 and −2 by accident. Admin was unreachable in all four zone
  classes at the corpus's own calm worked example (`R = 0.094`, 95 × 0.906 =
  86.1), and generation ceilings of 25 / 35 / 45 sat *below* the lowest
  threshold of 50, so every agent spent its first 545–725 days in Hibernation,
  whose only permitted action is a heartbeat. The generation ceilings are
  unchanged: one table moved, not two.
- **Hibernation exit moves from `E_trust >= 55` to `E_trust >= 24`.** *Forced
  by:* the same ruling — five points of hysteresis over a floor of 50 is
  thirty-three points over a floor of 22.
- **The Admin stable-conditions requirement moves from `R < 0.05` to
  `R < 0.10`.** *Forced by:* the reachability matrix — 0.05 is stricter than
  the calm baseline the corpus itself illustrates.
- **God Mode is renamed Admin Mode. `TRUST_TIER_ADMIN`; the OpenAPI enum value
  `god_mode` becomes `admin`; the protobuf numeric value is unchanged.**
  *Forced by:* the vocabulary sweep — the set was already an admin ladder
  (Observer → Analyst → Operator → full infrastructure control), and a tier
  name should label rather than teach. The `ktp-governance` antipattern
  survives in quotation marks, which is the only remaining use.
- **Admin Mode is available only in zones whose Mass Ceiling is at least 95.**
  *Forced by:* the reachability matrix — the tier's threshold is derived from
  that ceiling at its declared `R` budget, and a lower-ceiling zone cannot
  deliver it at any generation. The last reachability failure closes as a
  declaration rather than as a silent gap.
- **A zone implementing `ktp-enforce` §9.5 progressive trust taxation does not
  offer Admin Mode; such a zone's capability planning MUST proceed from
  Operator Mode as the highest attainable tier.** *Forced by:* the reachability
  matrix — the taxed curve saturates at 87, which under any live deflation sits
  below 85. The section exists to discourage accumulation and the top tier *is*
  accumulation, so the trade is stated instead of hidden inside a curve.
- **The per-tier `Max A` capability matrix is deleted.** *Forced by:* the
  corpus audit — a tier permits action classes, `A <= E_trust` is the numeric
  bound, and a second numeric bound keyed to the thresholds was the mechanism
  that generated the drift in the first place.
- **A per-phase Trust Tier cap is no longer stated.** *Forced by:* the same —
  a phase bounds `E_base` through the generation ceiling, and the environmental
  deflator sits between that and any tier.

### Lineage and identity

- **The three lineage stages are renamed: `tethered` → `sponsored`,
  `divergent` → `independent`, `persistent` → `guarantor`. This affects agent
  identifier strings, the `lineage` enum, and the protobuf `LineageType` member
  names; the numeric protobuf values are unchanged.** *Forced by:* the corpus
  audit — the v1 words each carry a security reading that *agrees* with the
  wrong meaning rather than competing with it. In jailbreak and intrusion
  vocabulary "tethered" is a compromise that dies at reboot and "persistent" is
  one that survives a restart, so the three together read as an escalation
  narrative rather than a maturity ladder. The same document's threat model
  uses "persistent" that way, unremarked. Stage 3 is now named for what it can
  be held to rather than what it is freed of.
- **The rank scaffolding is removed with the stages — Apprentice, Journeyman,
  Master, the emoji, and "Special privileges".** *Forced by:* the same ruling.
- **Lineage phase derives from generation: 0–2 sponsored, 3–6 independent,
  7 and above guarantor. The §8.1 and §8.2 `Duration:` gates are deleted, and
  §8.4 is the sole advancement rule.** *Forced by:* the corpus audit — two
  advancement gate families ran over one lineage and disagreed. An agent at
  Resilience Score 1,001 on day 31 was Divergent under §8.1 and Tethered under
  §8.4. No agent is in two phases at once, which the identifier format
  requires.
- **The generation clock changes from a flat 60 days per step to a seven-step
  widening clock: 90, 90, 365, 180, 180, 180, 2,555 days — 3,640 days in
  total.** *Forced by:* the reachability matrix's companion ruling — a step's
  cost scales with whether it changes kind or amount, and the two regime
  changes are tether release at 2 → 3 and the terminal ceiling at 6 → 7. The
  survival condition is a claim about the absence of a rare event, which cannot
  be observed over a window shorter than its return period.
- **The per-generation Resilience quota demotes from a gate to a declared
  floor, with time as the primary gate. A deployment MUST declare the floor and
  the Trust Proof MUST carry the declared value; a deployment whose environment
  produces no attestable friction declares zero.** *Forced by:* the same
  ruling. The published default is recorded as owed work — deriving it needs
  the evidence curve, and a default nobody can derive is not checkable.
- **A Sponsorship Bond closes without releasing. The taper holds at a floor of
  `0.1^depth × stake_amount` and the floor never lifts; the retained share is
  named Ancestral Liability.** *Forced by:* the corpus audit — §6.4 returned
  the sponsor's stake at stage-2 entry while §8.2's taper still charged 50% of
  it at that exact point. The fix invents no constant: §8.5 already gave an
  ancestor's *credit* to its descendants forever at `0.1^depth`, and the set
  was taking the credit permanently while releasing the liability at stage 2.
  Credit and liability now travel the same lineage at the same decay.
- **Ancestral Liability's collateral matches the residual permanently, so the
  anti-botnet bound becomes cumulative as well as concurrent.** *Forced by:*
  the same ruling — exposure that is not funded is not exposure.
- **A bond's declared `duration` binds staked capital only, not the liability.**
  *Forced by:* the same ruling — `duration` is sponsor-declared, so without
  this a one-day bond defeats the taper at creation.
- **Ancestral Liability discharges only on a for-cause claim surviving
  adjudication. Decommissioning passes the residual up the lineage at its
  current value.** *Forced by:* the same ruling — recomputing at the receiving
  depth would make retirement a 90% exit.
- **The stage-3 threshold is `intrinsic_E_base > 80`.** *Forced by:* the corpus
  audit — it was stated twice, twenty points apart, in adjacent subsections.
- **The published stake taper no longer returns negative above
  `intrinsic_E_base` 80.** *Forced by:* the same read — at 100 it credited the
  sponsor `−0.25 × stake` for a descendant's standing, unevaluated only because
  the bond was declared released before it could bite.
- **The bond halving and the stake taper are scoped to bond accounting and are
  not inputs to the `E_base` composition.** *Forced by:* the §5.1 rewrite — a
  fourth sponsor-contribution formula was found by reading the file, in no
  ticket and no prior record.
- **Sponsor-initiated bond termination is specified, split by cause.** *Forced
  by:* the corpus audit — v1 specified only the sponsored agent's exit.
- **Standing decays. A deployment MUST declare `standing_decay_rate` in points
  of Proof of Resilience lost per year of inactivity, within [2, 20],
  RECOMMENDED 16; evaluation is lazy, so the declared rate and the record's
  timestamps reproduce any value deterministically.** *Forced by:* the corpus
  audit — `E_base` only ratcheted up. The parameter is stated in the units of
  the thing it moves: because the contribution is logarithmic, exponential
  decay of the evidence is linear decay of the points, at a slope independent
  of the agent's standing.
- **`ktp-zones` §9.3.6's genesis grant of `E_base` 50 becomes the generation-0
  ceiling of 25, and the nursery consequence is stated: at that ceiling a
  genesis agent clears the Observer floor of 22 only while `R` stays below
  0.12.** *Forced by:* the corpus audit — being first in a zone is not evidence
  of resilience, and the grant was reaching past every ceiling.

### Risk Factors

- **The Soul veto leaves the weighted vector. `R` aggregates six weighted
  inputs; Soul is evaluated before aggregation and is not a term in it —
  six-plus-veto, not seven.** *Forced by:* the corpus audit — the published
  examples used six and the schema required seven. A weighted Soul lets a
  sufficiently good score outvote a sovereignty constraint, which is the one
  thing a veto exists to prevent.
- **The letter scheme leaves the wire: the JSON key is the name. The object is
  `risk_factors`, never `context_tensor`.** *Forced by:* the vocabulary sweep —
  a lettered key is a second naming authority, and it drifted. `ktp-identity`'s
  own machine-readable examples carried a key `"v"` that the six-letter scheme
  never defined; it stood in Momentum's slot, and a v1 implementation that
  accepted it was reading Momentum whether or not the specification said so.
- **The six weighted inputs are renamed to what they measure:**

  | v1 letter | v1 name | v2.0.0 key |
  |---|---|---|
  | `m` | Mass | `evidence_density` |
  | `p` (and the stray `v`) | Momentum | `trust_trend` |
  | `h` | Heat | `adversarial_pressure` |
  | `t` | Time | `moment_criticality` |
  | `i` | Inertia | `update_resistance` |
  | `o` | Observer | `attestation_coverage` |
  | `s` | Soul | `soul` — veto, not a weighted term |

  *Forced by:* the vocabulary sweep. Physics words survive only on
  `Analogy (informative):` lines.
- **Every weighted term is a stress term in [0, 1]: 1 is maximum stress, 0 is
  its absence, whatever the term is named. A deployment MUST NOT substitute 0
  for an unobserved term; the conservative substitute is 1.0.** *Forced by:*
  the corpus audit — with the renames, several inputs read as desirable
  quantities, and the direction had never been stated for the class.
- **Unobservability is checked at three layers — feed, signal, term — and a
  deployment MUST apply the rule at each. The layers do not collapse: a signal
  can be unavailable while every feed populating it is healthy.** *Forced by:*
  the corpus audit — the rule existed at the feed layer only, and a rate over
  an empty set of eligible events has no failed feed in it anywhere.
- **Undefined fails closed as a class, ruled once rather than per surface: an
  unknown environment reads as low capacity, not high.** *Forced by:* the
  corpus audit — the rule existed four times in four vocabularies, binding
  nothing, which is why four separate tickets each had to ask again.
  `ktp-recovery`'s "when in doubt, deny" is amended as too strong: silence and
  absence do not separate.
- **An unanswered sovereignty query is not clearance. `ktp-federation` §4.3
  gains the branch for silence.** *Forced by:* the same class ruling.
- **An aggregation over a window that defines no samples omits the statistic
  rather than reporting one. `sample_count` is REQUIRED.** *Forced by:* the
  corpus audit — `ktp-core` §5.9 already prohibited substituting a measured
  value for an undefined one "including zero", and a mean over an empty window
  is exactly that substitution.
- **`moment_criticality` is declared externally supplied — it arrives with the
  action request rather than as an aggregation over the catalogue, and the
  asymmetry is stated at its definition.** *Forced by:* the falsification
  program. Declared, it is a limit (L14); undeclared, it is the next audit
  finding.
- **The carriage interface for normative content is fixed: norms enter as a
  veto, a supplied input, or a gate, and MUST NOT rewrite the aggregation.**
  *Forced by:* the falsification program's two-rails finding — an amoral
  prudence rail whose disputes resolve by measurement, and a normative rail
  authored outside whose disputes resolve only by governance. Shipped as limit
  L11.
- **`sensor_health` reshapes from flat letter-prefixed keys to a keyed object:
  one health object per input, keyed by the input's name, and
  `degraded_dimensions` becomes `degraded_inputs`.** *Forced by:* the
  vocabulary sweep — this was the last letter residue on the wire.

### Sensors

- **The Stale Behavior column is deleted. A feed whose most recent observation
  has passed its `stale_threshold_ms` is unavailable, and §6.2's existing
  failure ladder governs.** *Forced by:* the corpus audit, recorded as
  [SN-001](SECURITY-NOTES.md). §6.1's "use last known" and §6.2's maximum
  stress value answered the same question differently, eleven lines apart, and
  §7.1 of the same document already named the attack that "use last known"
  enables. No new machinery: `stale_threshold_ms` shipped in v1.0.0 and was
  never given a behavior.
- **`default_on_failure` is floored at 0.5, defaults to 1, is REQUIRED on every
  dimension that is not veto-aggregated, and is pinned to `const: 1` where
  aggregation is `any_veto`.** *Forced by:* the corpus audit, recorded as
  [SN-002](SECURITY-NOTES.md). The published schema described the field as a
  conservative default and permitted 0, so a schema-valid one-key configuration
  scored an unmonitored environment as risk-free — turning sensors off raised
  the trust score.
- **`sensor-config.json` admits `0` for `refresh_interval_ms` and
  `stale_threshold_ms` and states that it means queried on demand.** *Forced
  by:* the same read — the schema's own second example had never validated
  against the schema publishing it.

### Context Signals catalogue

- **A seventh domain, Meta, is added: 17 signals measuring the quality of the
  measurement itself. The catalogue moves from 1,627 signals across six domains
  to 1,644 across seven.** *Forced by:* the corpus audit — measurement freshness
  and coverage had no home and were being read out of the Time domain, which
  measures the environment rather than the instrument.
- **The catalogue is its own object: `catalog/*.json` is canonical and the
  markdown tables are generated from it.** *Forced by:* the corpus audit — the
  headline count was a copy in fifteen places, which is exactly the shape of the
  earlier defect where a published total was never derived from its parts. Both
  1,627 and 1,644 are re-derived mechanically, and the class census closes
  exactly on all seven domains.
- **The per-signal measurement envelope is adopted: subject, population and
  observation window are MUST slots, and a signal's shape class decides which
  further slots bind.** *Forced by:* the falsification program — a quantity
  without a population and a window is not measurable, and the set was
  publishing signals that could not be checked. The envelope does not ride the
  wire; it stays with the aggregator.
- **The declared-derivatives rule: a derivative MUST declare its base signal,
  its form, and the window it is computed over — a derivative is undefined
  without its window — and derivatives are marked as derived and never counted
  as new observations of the environment.** *Forced by:* the falsification
  program's time-shape gap. The Meta domain's refresh signals are what make the
  window checkable.
- **The catalogue's scope line: it measures the environment's present. The
  agent's trajectory lives in `ktp-identity`.** *Forced by:* the same ruling —
  the boundary was assumed everywhere and stated nowhere.
- **The missing-data rule gains a cross-class clause: a signal reporting unknown
  MUST NOT contribute as though it observed zero risk, and an empty denominator
  is unknown rather than zero.** *Forced by:* the corpus audit — the rule was
  carried for one shape class while 68 of the Soul domain's 78 bare 0–1 rows are
  ratios over eligible-event sets that can be empty, and none of them is in that
  class.
- **Unit and range corrections land across the catalogue, and four
  identical-name pairs are aliased rather than merged.** *Forced by:* the
  normalization audit; the corrections are count-neutral.

### Enforcement and the envelope

- **The decision contract is the envelope result, and the four decision verbs
  derive from it.** *Forced by:* the corpus audit — the verbs were used
  throughout the set and defined nowhere.
- **The kinetic envelope's provider interface is declared rather than assumed,
  and two of its six provider properties are marked declare-your-instance
  rather than fixed.** *Forced by:* the corpus audit — two properties were
  substrate-bound to one robotics stack and unmarked, so a conformant
  implementation on any other substrate was impossible to write.
- **`ktp-enforce`'s introduction names the prudence rail and states its
  condition: it stays amoral only while its parameters are declared, and an
  undeclared prudence constant is a smuggled norm.** *Forced by:* the
  falsification program's two-rails finding.

### Limits

- **`ktp-core` gains section 10, *Limits of This Specification*: fourteen
  entries, L1 through L14, ordered hardest to softest — from a halting-problem
  reduction to a declared-provenance asymmetry.** *Forced by:* the falsification
  program, and by the release's own success criterion that every normative MUST
  be checkable. Declared-but-unmechanized obligations are recorded as owed work
  rather than shipped as unverifiable MUSTs, and open questions ship as
  boundaries fixed in advance rather than as answers invented under tag
  pressure.

  | | |
  |---|---|
  | L1 | Pre-execution episode classification is undecidable |
  | L2 | No self-certification |
  | L3 | Level-independence is conditional |
  | L4 | The judgment term is exposed to metric gaming (open) |
  | L5 | The terminal generation ceiling never binds arithmetically |
  | L6 | Episode overlap has no declared precedence mechanism (staged) |
  | L7 | Some catalogued quantities are named, not measured |
  | L8 | A value that encodes a classification is not an observation |
  | L9 | Declared non-coverage |
  | L10 | E carries no cardinal consequence units |
  | L11 | There are two SHOULD rails, and only one of them is this specification's |
  | L12 | The privacy marker has no stated rule |
  | L13 | The resilience evidence curve is uncalibrated |
  | L14 | One Risk Factor is externally supplied, and the specification says so |

  Sections 10 through 12 renumber to 11 through 13.

### Schemas

- **The published `$id` base moves from `https://ktp.example.org/schemas/` to
  `https://kinetic-trust-protocol.net/specs/schemas/v2/` — a versioned path on
  a domain the project owns, serving `application/json`.** *Forced by:* the
  corpus audit — two published `$id`s named schemas that did not exist and a
  third was a drifted hand-copy. The schemas now resolve to themselves.
- **`context-tensor.json` is deleted. `risk-factors.json` replaces it, with the
  six named keys and `additionalProperties: false`.** *Forced by:* the
  six-plus-veto ruling and the vocabulary sweep.
- **`trust-proof.json` gains four required claims: `peer_share`,
  `applicable_ceilings`, `advancement_floor`, and `root_instrument`.** *Forced
  by:* the §5.1 rewrite and the advancement-floor ruling — each is a value a
  relying party must have to evaluate `E_base` at all, and none of them was on
  the wire.
- **`transaction-record.json` and `sponsorship-bond.json` are promoted from
  document appendices to published schemas.** *Forced by:* the corpus audit —
  the transaction record's inline letter-keyed environmental object was the
  drifted hand-copy, and the field renames to `risk_factors` with a `$ref` in
  its place.
- **`soul-constraint.json` renames `s` to `soul` and keeps it as
  `integer enum [0, 1]`; `sensor-config.json` gains a named dimension enum.**
  *Forced by:* the letter-scheme retirement.
- **`deployment-profile.json` is added: the declaration surface for every
  parameter the set requires a deployment to declare. `profile_id`, `version`,
  `risk_factors`, `soul_veto`, `peer_share`, `external_root` and
  `standing_decay_rate` are required.** *Forced by:* the accumulation of
  declare-or-be-penalized rulings across the release — each created an
  obligation to declare, and none of them had a surface to declare on.
- **The four inline appendix schemas in the Internet-Draft-formatted specifications become a
  reference plus a SHA-256 of the canonical file.** *Forced by:* the corpus
  audit — a hand copy drifts silently and this one had, disagreeing with the
  published file in four ways while nobody could validate either. A hash cannot
  drift silently.

### Requirements language and document scope

- **Seven documents acquire the BCP 14 requirements-language paragraph —
  `ktp-conformance`, `ktp-human`, `ktp-privacy`, `ktp-problems`, `ktp-recovery`,
  `ktp-sensors`, `ktp-threat-model` — and `ktp-conformance` moves RFC 8174 from
  informative to normative references.** *Forced by:* the release's success
  criterion that every normative MUST be checkable. Between them these
  documents carried 132 normative keywords and none of the paragraph that gives
  those keywords meaning; the largest was `ktp-conformance` at 47, which is the
  document the criterion is evaluated through.
- **`ktp-migration` is marked informative in full. It states no normative
  requirement and uses no BCP 14 keyword, and where a value in it differs from
  the normative set, the normative set governs.** *Forced by:* the same read.
- **`ktp-migration` §5.1.1's role table loses its Trust Tier column.** *Forced
  by:* the reachability matrix — no static column can name the tier a given
  `E_base` produces, because the deflator is neither in the table nor constant.
  Three of six rows named a tier their own number could not reach under the
  conditions the set's own worked examples use.
- **Three specifications are renamed for what they contain rather than for a
  retired object: `ktp-gravity` → `ktp-attenuation`, `ktp-tensors` →
  `ktp-signals`, `ktp-signal` → `ktp-information`.** *Forced by:* the vocabulary
  sweep.
- **The retired vocabulary is out of the normative set: Context Tensor, Digital
  Physics, "physics-derived", and the "physics" claim itself.** *Forced by:* the
  vocabulary sweep — nothing in the set transforms tensorially, and the
  coordinate attack that name invited was never answerable. `scripts/check-vocabulary.py`
  is the authority, and it reads shapes as well as words.

### Repository and format

Not normative, but it changes how the set is consumed.

- **`rfc-src/` is the single source. All 27 specifications are authored as
  kramdown-rfc markdown; `rfcs/*.md` remains the summary layer and no published
  URL moves.**
- **Only five specifications ship a `.txt` — `ktp-core`, `ktp-identity`,
  `ktp-problems`, `ktp-enforce`, `ktp-conformance` — generated by
  `scripts/gen-rfc-txt.sh` and never hand-edited.** The toolchain has no non-I-D
  mode, so generating a `.txt` *asserts* Internet-Draft status; the other 22
  disclaim it and render as markdown. The 22 hand-authored `.txt` files are
  deleted, and a generate-and-diff gate is armed over the five.
- **The gates are executable:** `check-vocabulary.py`, `check-parity.py`,
  `check-declarations.py`, `check-repo-hygiene.py`, `gen-rfc-txt.sh --check`,
  and the reachability matrix's `--check`. Checkable, or they are aspirations.

---

## 1.0.1 — Provenance infrastructure

**Tag:** `v1.0.1-provenance` · **Date:** 2026-07-18

No normative change. `NOTICE`, `CITATION.cff` and `PROVENANCE.md` added; README
link and count repair; `ktp-problems.txt` synchronized to v0.2. The descriptive
tag suffix was a one-time deviation from the tag rule and is left in place,
because published tags are not moved.

## 1.0.0 — Reference Implementation (Lovelace)

**Tag:** `v1.0.0`

The first fixed point for the series. Two defects found in it after
publication are recorded in [`SECURITY-NOTES.md`](SECURITY-NOTES.md) as SN-001
and SN-002; both are corrected in 2.0.0.
