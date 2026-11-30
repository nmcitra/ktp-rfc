# Glossary

**A ≤ E** — The Zeroth Law. Autonomy cannot exceed environmental stability.

**Base Trust (E_base)** — A numeric value (0-100) representing a subject's intrinsic capability in one zone, composed from its Proof of Resilience, computed over its trajectory, from its External Root term and, where the zone declares a peer share, from Peer Signals (KTP-Core Section 5.1), and bounded by its lineage where it has one. A person has no lineage; a person's trajectory is the ledger of acts the person signed under this protocol, and a person's E_base is composed from those acts and from the person's root instrument (KTP-Core Section 5.1.1). It is one zone's measure of its subject, never a general score for a person. Defined in KTP-Core.

**Blue Zone** — A zone in which KTP is enforced at a declared Enforcement Class: Green, Cyan, Blue or Deep Blue, each with the requirements its section of KTP-Zones sets. The Wild enforces no KTP and is not a Blue Zone. Blue also names one of the four classes; a class is written with the word class or by its section. Defined in KTP-Zones.

**Context Tensor** — Retired at v2.0.0. Split into Context Signals (the measurement catalogue, `catalog/`) and the Risk Factors (five weighted inputs plus the Soul veto). See KTP-Core Section 6.

**Effective Trust Score (E_trust)** — The standing of the subject-environment relationship at the moment of the act, measured by the zone the subject is in and calculated as E_base × (1 - R). It supplies E for a software agent's capacity check. A person's operational E is established separately under the reviewed adapter, and eligibility is a separate requirement (KTP-Human). Trust Score is its short form. Defined in KTP-Core.

**Genesis Problem** — The bootstrap challenge: how does a new agent earn trust?

**Guarantor** — Lineage stage 3, generation 7 and above. An agent that may sponsor others, and is liable for the ones it does.

**Heat** — Adversarial pressure in the environment.

**Independent** — Lineage stage 2, generations 3-6. The agent's intrinsic standing grows while its sponsor's liability tapers to a permanent floor.

**Lineage** — A line of agents linked by sponsorship descent, and each agent's stage in it, which derives from its generation alone: Sponsored at generations 0-2, Independent at 3-6, and Guarantor at 7 and above. A lineage is also the party a rule binds (KTP-Governance) and the scope over which Ancestral Authority and Ancestral Liability run. A person has no lineage. Defined in KTP-Identity.

**Onyx Recorder** — The flight recorder of the Blue Net. Captures decision geometry.

**Risk Factor (R)** — A normalized value (0-1) representing aggregated environmental stress. Derived from Context Signals. Defined in KTP-Core.

**Silent Veto** — The automatic denial of an action when A > E, executed without requiring human intervention, for any subject of this specification. A correctly evaluated veto cannot be overridden; explanation, review, and factual correction remain available. For a person, operation eligibility and operational capacity remain separate requirements beside standing, under the reviewed adapter. Defined in KTP-Enforce.

**Soul (Sovereignty Veto)** — The named measurement of the ethical, legal and spiritual constraints of data or location, queried from the sovereignty frameworks a deployment declares. It is a binary veto evaluated before aggregation and never a weighted input to the Risk Factor. Defined in KTP-Core.

**Sponsored** — Lineage stage 1, generations 0-2. A new agent whose only admissible root instrument is its sponsor's bond; while the bond is live, its sponsor is fully liable for it.

**Sponsorship** — Liability, not recommendation: a sponsor stakes part of its own standing on an agent or a person through a Sponsorship Bond and is penalized if the sponsored subject misbehaves. Where a Federation Agreement provides for it, a sponsor can vouch for a subject entering another zone (KTP-Federation Section 5.4). Defined in KTP-Identity.

**Trajectory** — A subject's ledger of acts under this protocol: its transactions for a software agent, the acts the person signed for a person. For a software agent, the Trajectory Chain is its cryptographically linked form, and a trajectory record is one signed entry in it (specifications/trajectory-signatures.md). Defined in KTP-Core.

**Trust Equation** — E_trust = E_base × (1 - R)
