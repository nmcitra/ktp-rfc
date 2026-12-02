# KTP v3.0.0 — Ostrom

The full list of changes is in
[`CHANGELOG.md`](CHANGELOG.md); what a v2.1.0 implementer has to change is in
[`MIGRATION.md`](MIGRATION.md). This document is the account of why the release
exists.

---

## v2 fixed the physics; v3 fixes the constitution around it

v2.0.0 made the arithmetic agree with itself: one Base Trust, one Risk Factor,
one bound. It did not say what happens around that arithmetic, between people
and zones and over time. Who may change a rule. What happens after a breach.
What one zone owes another when an agent crosses between them. Who is
watching, and what a decision is worth when nobody confirmed it ran.

A protocol that governs agents inside a commons has to answer those questions
the way an enduring commons does, or it is a scoring function with a
constitution's vocabulary. v3.0.0 answers them in the specification, with
requirements and vectors, rather than leaving them to whoever deploys it.

## Nine principles, each with a requirement and a vector

Elinor Ostrom spent a career on why some commons last for centuries and most
do not. *Governing the Commons* (1990) names eight design principles the
lasting ones share. v3.0.0 organizes its conformance suite by them, and the tag
waited until each one had a requirement in the set and a vector suite that
tests it.

| Principle | What v3.0.0 ships |
|---|---|
| 1. Clear boundaries | A zone declares its boundary: what its authority covers, who may hold standing, who its acts may affect and the review route each is owed |
| 2. Rules fit local conditions | A conformance claim names the substrate profile it is made under; the software-substrate execution profile is the first |
| 3. Collective choice by the governed | A lineage bound by a rule may open its amendment; an amendment cites the records it answers and binds forward |
| 4. Monitoring by participants | Execution observation: a decision with no bound observation of what ran is unverified, never assumed |
| 5. Graduated sanctions | The re-entry ceiling: standing after a breach cannot exceed standing at the breach, reduced by a declared cost |
| 6. Conflict resolution | A published reconciliation route, voluntary attendance, an open record; and the hand-back: a stop cannot be expressed without its destination |
| 7. Minimal recognition of the right to organize | Recognizing a local rule creates no obligation elsewhere and never becomes a requirement by recognition |
| 8. Nested enterprises | Nested zones, the federation rule, and what crosses a link, at whose measure |
| 9. Repair as infrastructure | KTP-REPAIR: standing lost at a breach does not return without reconciliation |

The ninth is not Ostrom's. It is this specification's own, and the difference
is the one that makes it a requirement rather than a value: a grievance
invokes conflict resolution; reconciliation is required before re-entry.

KTP-CONFORMANCE Section 6.6 maps each principle to the sections that state it
and the suites that test it. A suite listed there is published. The listing
does not say that any implementation has run it.

## Why repair is the ninth

My brother, Kevin Perkins, inspired forgiveness, but after looking closer at
my familial system, I started to realize there was a distinction between forgiveness and
repair. They are separate, and forgiveness is only something the harmed can
do. A system can't ask that of anyone. A system can own the burden of repair,
however. Repair means intention, attention, and the deliberate application of
making wrongs right. Repair is maintenance.

January 2026 was his first birthday dinner after 13 years of being apart,
because he was incarcerated. On the three-hour drive up and the three-hour
drive down, I thought about two things. The drive up was all about presence:
my presence, his presence, our family's, and not the system that harmed him
or anyone. We cannot repair from the system to him, or from the system to our
family, but we can forgive, and we can repair the family system we have. On
January 13th, 2026, we did just that.

On the drive back down, forgiveness came into focus. After speaking with
several people about the topic, including Denali Wilson, I learned more about
what a system can and cannot do. This turned into work that intersects with
Ostrom, as I've been working on the Trust Force Equation, which is the
other side of repair: adaptive systems, responsive systems.

I have written about all of this along the way:

- [*The Other Exponential*](https://github.com/nmcitra/web-of-data/blob/main/essays/2026-03-27-the-other-exponential/index.md)
  (March 2026), where I first called the ninth principle forgiveness: "You only see
  the ninth principle when you study a system that doesn't have it."
- [*The Architecture of Presence*](https://github.com/nmcitra/web-of-data/blob/main/essays/2026-09-17-the-architecture-of-presence/index.md)
  (September 2026): "A system without structural repair isn't a loop. It's a
  cascade with good posture." The trust-network model behind it, which
  predicts the ninth principle, is
  [*Ostrom's Design Principles as Percolation Maintenance Specifications for Trust Networks*](https://doi.org/10.5281/zenodo.21209147).
- [*The Car Is Where You Sleep Now*](https://github.com/nmcitra/web-of-data/blob/main/essays/2026-10-10-the-car-is-where-you-sleep-now/index.md)
  (October 2026), from the essays with Denali: "Care holds the future. Repair holds
  the past."
- [*The Geometry and the Terror*](https://github.com/nmcitra/web-of-data/blob/main/essays/2026-10-17-the-geometry-and-the-terror/index.md)
  (October 2026), about my brother and what the system did to him.
- [*The Ninth Principle*](https://github.com/nmcitra/web-of-data/blob/main/essays/2026-10-26-the-ninth-principle/index.md)
  (October 2026), on KTP-REPAIR as proposed: "Forgiveness isn't soft. It's
  load-bearing. That is exactly why no system gets to require it."

## A federation moves decisions, never evaluations

The hardest question a nested system faces is whose measure applies at a
crossing. v3.0.0's answer is one rule: a zone evaluates acts inside itself, at
its own measure, and nothing that crosses a link changes that. A factor is
signed by the zone that receives. A foreign E_trust is never copied through.
A breach is exported as exposure to every zone the subject has reached; a
reconciliation is exported the same way. Forward Propagation, Backward
Propagation and Trust Path are retired; KTP-FEDERATION Section 7.4 has the
mapping.

## Repair is a document, not a footnote

KTP-REPAIR is the twenty-eighth specification. It defines Breach as a state
of a trajectory, the reconciliation record that ends it, the cost a re-entry
carries, and the route a zone must publish so the breaching party can seek
reconciliation. It also applies to the protocol itself: a rule under which a breach pattern
recurs is itself in Breach, the authority that set it is the breaching party,
and its reconciliation record is the amendment. This specification's own
repair runs under that rule.

## A person is a subject of the protocol

v2 had one kind of subject, a software agent. v3 adds the person: a person's
Base Trust is composed from signed acts and the person's root instrument,
under the same Core section as everything else, and human eligibility is a
separate, explicit check rather than a score. Eligibility binds the
authentication context and session from trusted state, and tenure, seniority
and popularity confer nothing.

## Conformance is claimed, not certified

There is no certificate, no certification body and no registry in v3.0.0. A
conformance claim states what was run, at which versions, under which
substrate profile, and how far its evidence reaches, with a status label from
`proposed` to `independently reproduced`, which moves forward only by
publication, never because time passed. A withdrawn claim is marked, never
deleted.

## What the tag holds, and what it does not

A tag fixes the text. Every document in the set is fixed at `v3.0.0`, every
generated view regenerates from its source, and every section citation
resolves to the heading it names.

A tag says nothing about an implementation. This release makes no conformance
claim of its own. Its suites are published at `specified`; whether any
implementation has run them is for that implementation's own published claim
to say, under the labels above.

Nor does it settle everything. KTP-CORE's Limits of This Specification names
twenty-three boundaries, from the undecidability of classifying an episode
before it runs (L1) to the cryptographic floors that do not yet have a single
home (L17). Four inconsistencies found in the last read before the freeze are
filed as [#238](https://github.com/nmcitra/ktp-rfc/issues/238) for the next
release. Nothing in v3.0.0 changes because of them.

## One home per term

Every term in the set is defined once, in the document that owns it. Every
other entry is a pointer. MIGRATION's definitions table maps each v2.1.0
reading to its v3.0.0 home. "Autonomy" and "environmental stability" remain
the plain glosses of A ≤ E, never the names of A and E.

## What breaks, and why now

v3.0.0 is a MAJOR release. `moment_criticality` leaves the Risk Factor and
becomes a demand-side input supplied by a declared party other than the
requester: it raises A and never lowers R. R is computed over five weighted
inputs and the Soul veto. Schemas that changed shape take v3 identifiers; the
published v2 files stay unchanged as legacy files, so a v2 proof still
validates against the schema it was issued under. The canonical Trust Proof,
the binding of each request to its proof, and the signed decision record are
each specified once.

Your v2.1.0 pin keeps working. A published tag is never moved.

## Who built it

Robin Martherus and Mike Storm are both named as contributors.

## The bar

- `scripts/check-all.sh --release` exits 0 on the tagged tree: every
  generated view in step with its source, every section citation resolving to
  the heading it names, vocabulary, declarations and hygiene clean.
- 35 conformance vector files in `specifications/conformance/`.
- Every normative change rode a published proposal on its own clock, and
  every decision is recorded in DECISIONS.md.

## Why Ostrom

Releases in this series are named for whoever proved the principle the release
rests on. v1.0.0 was Lovelace; v2.0.0 was Gödel.

I chose the Ostrom name. I mapped everything to her eight principles, and I
added the ninth.

The date came first. v1.0.0, Lovelace, was released on December 10, 2025, Ada
Lovelace's birthday, and v3.0.0 keeps the date. At that time, I wasn't really
working with Ostrom's work, but soon it became a focus. Coincidentally,
December 10 is also the day Elinor Ostrom received her Nobel Prize, in 2009.
She was the first woman to receive it in economic sciences. The release that
maps her principles tags on the anniversary of her prize.

> Her sixth principle fires when someone complains. The ninth fires when the
> snow melts.
>
> — [*The Ninth Principle*](https://github.com/nmcitra/web-of-data/blob/main/essays/2026-10-26-the-ninth-principle/index.md)
