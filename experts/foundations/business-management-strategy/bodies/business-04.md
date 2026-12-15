# Organizational design and decision rights

Section identifier: `business-04`. Independent module: `urn:seedbed-ai:rkms:business-management-strategy:business-04` version `0.1.0`. Part of `urn:seedbed-ai:rkms:business-management-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Align decision authority with relevant knowledge while controlling externalities and conflicts.

**Scope and applicability:** Functional, product, project, network and member-governed arrangements; ownership of decisions.

**Conceptual prerequisites:** `business-01`

**Supplementary cross-references:** `ai-agent-management`, `github-operations-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

### Design concerns information and interdependence
An organization is a system of decisions and coordinated contributions, not merely an organization chart. Work can be grouped by function, customer, product, geography, project or another shared dependency. Each grouping makes some coordination easier and pushes other coordination across boundaries. A functional group can deepen expertise and common standards; a product group can reduce handoffs around an outcome while duplicating capabilities. A matrix makes competing dimensions explicit but can create ambiguous priorities unless conflict resolution is clear. These comparisons are original organizational-design synthesis rather than universal causal rankings.

Jensen and Meckling analyze a core tension: decision-relevant knowledge can be costly to transfer, favoring delegation to those who hold it, while divergent objectives and control costs create reasons for oversight. The theory describes competing costs; it does not prove that every organization needs a CEO, layers of managers or centralized approval. [C-S04] Ostrom's institutional work further cautions against assuming that only centralized control or unregulated markets can coordinate collective activity. Its commons evidence supports attention to local rules and context, with limits on direct generalization to firms. [C-S03]

### Separate different rights
**Original synthesis:** distinguish the right to recommend, decide, execute, review, spend, represent the organization and amend the governing rule. One person or body may hold several rights, but their combination should be intentional. Someone who can edit a repository may lack authority to approve a release; a technical expert may recommend a supplier without authority to sign a contract. Accountability means an identifiable person or legitimate collective must answer for a decision and its consequences. It does not require assigning blame to the person who last touched an artifact.

For consequential recurring decisions, a compact record can state the decision class, accountable authority, delegated scope, consultation needs, constraints, escalation conditions and review point. A RACI-style table can help expose gaps, but its labels do not settle substantive disputes. “Accountable” without time, information, resources or a right to stop work is an empty assignment. Consensus can incorporate important knowledge and legitimacy; it can also impose delay or conceal vetoes. A single decider can move quickly while missing affected perspectives. Choose based on consequences, interdependence and the organization's actual constitution.

### Worked example
A fictional six-person cooperative has elected members retain pricing policy, while a service specialist may grant small refunds within an agreed budget. An agent may calculate eligibility and draft a refund recommendation. It cannot infer policy authority from being assigned customer support. A documented exception route lets an unusual case reach the elected body without requiring every routine refund to wait for a meeting.

The counterexample is assigning agents grand titles such as “Chief Financial Officer” and treating that title as authority to move money. Titles can be useful task descriptions, but permissions, legal representation and binding decision rights require separate establishment. **ai-agent-management** supplies technical enforcement patterns; **github-operations-strategy** shows how repository permissions and approval records can support but cannot create business authorization.

### Design signals and limitations
Repeated delays at the same interface may indicate missing decision rights, incompatible incentives or an overloaded scarce expert. Adding a coordinator is one possible response; reducing interdependence or clarifying the interface may be cheaper. A flat structure does not eliminate power, status or gatekeeping. A hierarchy does not guarantee clarity or responsible control. Review how decisions actually occur, including informal vetoes and shadow processes.

The Guide should offer design alternatives and explain their costs without installing a preferred hierarchy. Before transferring a decision, consider whether the recipient has relevant knowledge, capacity, incentives and legitimate authority, and whether others bear consequences they cannot contest. The answer can vary across decision classes within the same small organization.

## Evidence and provenance for this section

Traceable claim anchors: `C-C13`, `C-C14`, `C-C15`, `C-C16`, `C-C17`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[C-S03] Beyond Markets and States: Polycentric Governance of Complex Economic Systems** — Elinor Ostrom. 2010-06; accessed 2026-10-26. [Source](https://doi.org/10.1257/aer.100.3.641). Evidence: limited-empirical; verified passage: American Economic Review 100, pp. 641–672; opening synthesis and institutional diversity. Limits: Commons/public-service evidence does not directly establish optimal startup or agent governance. No universal institutional template.
- **[C-S04] Specific and General Knowledge, and Organizational Structure** — Michael C. Jensen and William H. Meckling. 1992; accessed 2026-10-26. [Source](https://papers.ssrn.com/abstract=6658). Evidence: heuristic; verified passage: Contract Economics pp. 251–274; author manuscript sections 1, 5–7. Limits: Economic model of information/control costs, not causal estimate. Illustrative hierarchy is an assumption of the model, not a mandatory organization design.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
