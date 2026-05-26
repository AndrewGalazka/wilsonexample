# Premortem: Bayview AVP Decision
**Date:** May 26, 2026
**Plan under review:** Accept AVP, AI IT Governance — Bayview Asset Management
**Frame:** It is November 2026. This move has failed. Here's why it died.

---

## Seven Failure Narratives

### Failure 1: The Consent Order Trap
The role was remediation theater. Created Q1 2025 as a direct artifact of a 53-state consent order ($20M fine, corrective action plan). The candidate joined in May 2026 — 16 months into an 18-month remediation cycle. The first 90 days were real work: policies built, controls documented, regulators saw her name on deliverables. By month seven, the reporting line shifted from CRO to a compliance VP two levels down. By month ten, headcount was frozen, then rescinded. The role was eliminated Q1 2027 as "program completion and transition to steady-state operations."

**Hidden assumption:** A governance role created under regulatory pressure will outlive the regulatory pressure that created it.

**Red flags (missed in diligence):**
- All resources flowed from consent order project budget, not an operating budget — no permanent headcount allocation
- Stakeholder map was entirely backward-looking: Legal, External Counsel, OCC liaison. No product owners or business lines deploying future AI
- Every success metric was artifact-based (policies drafted, controls documented, training completed) — no capability metrics

**The question that breaks the frame:** "What does this function look like in 24 months, after the consent order closes?" If the answer is vague or deferred, the role has no post-order identity.

---

### Failure 2: AVP Bait-and-Switch
The job description used "model inventory," "validation framework," "AI risk tooling." The candidate heard "build." The reality: governance policy layer between the business and the Model Risk Committee. Policy authoring. Vendor risk questionnaires. Board reporting packets. Committee attendance. The actual monitoring tooling was outsourced to a Big 4 firm. By month five the candidate was authoring board packets — the financial services version of the slide deck problem she left Protiviti to escape.

**Hidden assumption:** "AI Governance" at an asset manager implies technical implementation because implementation was underbuilt. It does. The candidate's role was to document someone else doing the building.

**Red flags (visible before signing):**
- Interview panel had zero engineers — every interviewer held a risk, compliance, or audit title
- First 90 days framed as stakeholder mapping and policy gap analysis; no tooling, no environment access, no system onboarding
- Comp structure had no engineering-adjacent benefits: no cloud budget, no lab environment, no technical learning stipend

**The questions that break the frame:** "Who is building the model inventory tooling — internal engineers or a vendor?" "What percentage of this role's deliverables are documents versus working systems?"

---

### Failure 3: Credit Cycle Blowup
Bayview's $1.3B Guild Mortgage acquisition closed into a deteriorating mortgage environment. The 10-year Treasury held above 4.5% through summer 2026. Consumer credit delinquency crept 40-60 bps above underwriting assumptions in Q3 2026. Guild integration costs ran 15-20% over estimate. By Q4 2026: margin defense mode. The AVP role — never revenue-generating — was eliminated or restructured to a vendor-managed function by Q1 2027, framed as "right-sizing corporate infrastructure during an integration period." The candidate exited holding a credential from a firm that spent their entire tenure in triage.

**Hidden assumption:** The role existed because leadership independently decided to mature their AI posture. In reality it was deal-driven — the Guild acquisition created a compliance optics need that the AVP satisfied. Once the deal turned distressed, the optics calculus inverted.

**Red flags (visible in Q3-Q4 2026):**
- Guild integration steering committee shifted to ad hoc cadence by August 2026 — crisis sprints had no seat for AI governance
- Q3 2026 investor communications dropped forward-looking "technology-enabled servicing" language from Q1-Q2 materials
- September 2026 junior analyst headcount request went unanswered for six weeks before formal deferral

**What balance sheet diligence would have caught:** Bayview's securitization trust disclosures showed consumer credit vintage deterioration in Q4 2025. Guild's 10-K filed March 2026 showed declining pull-through rates. A leverage ratio stress test against a 50-bps delinquency shock would have shown essentially no margin for integration overruns.

---

### Failure 4: Builder Gets Bureaucratized
The candidate identified a quick win in week one: a Python script to automate model inventory tracking. Simple. Deployable in a day. It required a CAB submission. The CAB met bi-weekly. The first submission was returned for missing InfoSec documentation. InfoSec flagged the script as a "data movement tool" requiring vendor-equivalent review. Legal needed to classify the data. By week fourteen the script was still in queue. By month four the role had calcified: writing policy templates, populating SharePoint by hand, attending MRR committee as a note-taker. Nothing shipped. The experience was not frustration — it was identity erosion. Builders measure themselves by what ships.

**Hidden assumption:** An AI Governance role in financial services would include a prototyping sandbox — a low-friction environment for internal tools. False. At regulated asset managers there is no sandbox outside the compliance perimeter.

**Red flags (visible in interviews and first 30 days):**
- Success metric described as "getting model inventory to 90% completeness" — a data-entry goal, not a builder goal
- Python environment access required an IT provisioning ticket: a two-week process
- First CAB submission rejected not on technical grounds but because the submitting title lacked change-initiator authorization

**The questions that break the frame:** "Walk me through the last internal tool your team deployed — from idea to production, every step and how long each took." "Is there an environment where I can run Python code without a CAB submission?"

---

### Failure 5: Operator Credential Doesn't Transfer
By late 2027 the candidate was applying to VP/Head of AI Risk roles at top-20 banks. Interviewers asked: "Walk me through a model you governed end-to-end." The candidate described policy frameworks and committee structures. Interviewers moved on. Three final-round rejections came with feedback routed through recruiters: "strong governance instincts, but we need someone who's sat inside a scaled model risk function." One informational blunter: "Bayview is a specialty finance shop. What you built there is what we already have as a baseline." The CAIO doors never cracked.

**Hidden assumption:** "AI governance at a regulated institution" transfers as a credential category. It does not. Scope transfers — number of models, transaction volume, regulatory surface area. Bayview's scope placed it outside the top-20 bank pattern.

**Signals checkable in May 2026:**
- LinkedIn reverse-engineering: identify 15 people holding VP/Head of AI Risk at target institutions, trace prior roles. If none came from sub-$50B AUM shops, Bayview breaks the pattern.
- Recruiter channel test: "Do you place people from Bayview into top-20 banks?" A direct answer is available before signing.
- OCC enforcement action language mapped to job description: 60% of the initial mandate was remediation closeout, not capability building. Remediation experience has a ceiling.

**A better entry point would have been:** Model validation VP at a top-20 bank, or Director of AI Risk at a $100B+ AUM manager with active quant infrastructure — institutional weight and production system exposure, not governance artifacts under a regulatory gun.

---

### Failure 6: Structural AI Displacement Applies to Operators Too
The original briefing assumed AI lab JVs threatened consulting firms but insulated in-house governance roles. This was wrong. By late 2026, Credo AI and Arthur AI platforms automated policy-to-model mapping, pre-deployment regulatory checklist generation, drift detection with regulatory citation, and audit trail production — collapsing three days of practitioner labor into hours. Anthropic and OpenAI forward-deployed engineers, embedded at large FS institutions, operated as governance consultants with proprietary compliance tooling and pre-negotiated SR 11-7 interpretations. The AVP role didn't disappear — it compressed. The span of judgment required narrowed. Headcount justification came under scrutiny by Q4 2026.

**Hidden assumption:** Context is the moat for in-house operators. Wrong. The briefing confused institutional context with institutional judgment. AI lab partners needed only structured access — a model registry API, a data dictionary, a policy document set — to make context machine-readable. The institutional knowledge was in a schema, not a person.

**Signals in May 2026:**
- Credo AI Series C framed around "AI governance without the governance team" — target buyer was a CFO reducing headcount, not a CISO augmenting a team
- Anthropic-Blackstone JV scope included regulatory affairs support as a named service line, selling directly into the organizational layer in-house governance occupied
- Every FS AI governance posting asking for the same certifiable stack (Credo AI, Arthur AI, SR 11-7) — roles approaching commodity certification are approaching compression

**Durable protection requires:** Either legally named on regulatory filings (a named responsible individual equivalent), or embedded in proprietary model development with contractual access restrictions that bar vendor or forward-deployed engineers from the same systems.

---

### Failure 7: Protiviti Rebounds — The Candidate Exited at the Bottom
Q3 2026: Protiviti announced an AI assurance partnership with an enterprise-focused lab, embedded into Fieldguide. The prompt governance frameworks, risk taxonomy, and client-facing AI audit methodology the candidate had built became the product skeleton. A former direct report stepped into the CoE lead role and shipped a packaged AI Assurance offering to 14 mid-market financial services clients by October. Robert Half Q3 showed margin stabilization from the workforce restructuring. The candidate learned about the Fieldguide expansion from a LinkedIn post by their former report — from an AVP seat they had accepted partly because they believed that platform was dying.

**Hidden assumption:** Confused direction with velocity. Protiviti was losing at the enterprise tier but had 18-24 months of mid-market runway the candidate didn't price. "My firm is losing" and "my specific platform is stranded" are different statements.

**Signals in May 2026:**
- Fieldguide had just released an AI workflow module targeting SOC and model risk engagements — Protiviti had first-mover integration rights the candidate was actively building toward
- Robert Half's cost restructuring was ahead of analyst projections by one quarter — the financial floor was closer than the narrative implied
- The CoE had three active client engagements and two in proposal — a pipeline that doesn't vanish in six months regardless of firm strategy

---

## Synthesis

### Most Likely Failure
**Failure 2 (Bait-and-Switch), compounded by Failure 4 (Bureaucratization).** These are not separate failures — they are the same failure from two angles. The role description uses builder language, but every structural marker points to a policy function: interview panel with zero engineers, first 90 days framed as stakeholder mapping, success metrics that are document counts. The candidate left Protiviti because building-to-documenting compression was eroding her identity. This role replicates that compression on day one, not month eighteen. The signals are present before signing.

### Most Dangerous Failure
**Failure 5 (Credential Doesn't Transfer).** This is the one with no recovery path inside the decision. Role elimination, bureaucratization, and credit cycle blowup are survivable if exit timing is correct. Failure 5 is structural: two years at a sub-$50B AUM specialty finance shop, in a remediation-scoped governance function, does not produce the credential that opens top-20 bank VP/Head of AI Risk doors. The exit opportunity cost is not just Protiviti — it is the tier-one risk function entry window, which narrows with age and with each year not spent inside a scaled model risk infrastructure. This is falsifiable now. The cost of checking is an afternoon on LinkedIn.

### Master Hidden Assumption
**"AI Governance at a regulated institution" is a category that transfers, independent of institutional scale, scope, and regulatory surface area.**

This is the load-bearing assumption under the entire accept-Bayview case. If it holds, the credential compounds into a VP role at a larger institution. If it fails, every other failure becomes simultaneously more likely — because the candidate cannot exit on terms that justify having entered. Failure 1 (role elimination) becomes unrecoverable instead of inconvenient. Failure 4 (bureaucratization) cannot be offset by external optionality. Failure 7 (Protiviti rebounds) cannot be remedied by returning. The entire case rests on this assumption, and it is falsifiable before signing.

---

## Concrete Revisions

1. **Run the LinkedIn credential audit before responding to Bayview.** Identify 15 people holding VP/Head of AI Risk at top-20 banks and $100B+ AUM managers. Map their prior roles. Determine what percentage came from sub-$50B specialty finance. If the number is zero or near-zero, the transfer assumption is false and the decision calculus changes materially.

2. **Demand a written post-order charter as a condition of offer.** Not a verbal assurance — a document with permanent headcount budget, reporting line, and mandate that survives consent order closure. If it does not exist, Failure 1 is not a risk; it is a plan.

3. **Ask explicitly who builds the tooling.** "Who built the model inventory tooling, and can I speak with them?" If the answer is a Big 4 vendor, ask what percentage of deliverables will be documents versus systems. Get a number. If it exceeds 70%, decline.

4. **Request environment access as a condition of offer.** Specifically: Python execution environment without CAB requirement, and one example of an internal tool deployed in the last 12 months with full timeline from idea to production. If neither exists, Failure 4 is not a risk; it is the job description.

5. **Check Protiviti's actual runway before treating exit as final.** Fieldguide integration status, CoE pipeline (three active engagements, two proposals), Robert Half margin trajectory — all checkable. "Firm is losing" and "my platform is stranded" are not the same statement.

6. **Call two FS executive search firms before signing.** Ask directly: "Do you place AI governance practitioners from Bayview-scale firms into VP/Head of AI Risk roles at top-20 banks?" The answer is available before signing.

7. **Stress-test the Guild acquisition.** Review Bayview securitization trust disclosures (SEC-filed, public) for Q4 2025 vintage deterioration. Review Guild's most recent 10-K for pull-through rate trends. Run a back-of-envelope leverage ratio stress test at +50 bps delinquency. If the firm has no margin for integration overruns, any non-revenue function added during the acquisition period is structurally at risk from day one.

---

## Pre-Launch Checklist

Before signing the offer, every item must be answered Yes.

- [ ] Does a written post-consent-order charter exist with permanent headcount and budget authority? (No = stop)
- [ ] Is the reporting line to CRO or equivalent — not a compliance VP — documented in the offer letter? (No = material concern)
- [ ] Can I execute Python in a non-CAB-gated environment on day one? (No = stop)
- [ ] Is the model inventory tooling built internally by engineers, not by an outside vendor? (No = clarify scope)
- [ ] Do engineers report to or partner directly with this function? (No = stop)
- [ ] Have I confirmed via LinkedIn that VP/Head of AI Risk roles at my target future employers have been filled by people from comparable institutional scope? (No = stop)
- [ ] Has an FS executive search firm confirmed they place practitioners from Bayview-scale firms into top-20 bank roles? (No = stop)
- [ ] Is Guild integration on-plan per Q1 2026 public disclosures and securitization trust remittance data? (No = revisit timing)
- [ ] Is the Protiviti CoE pipeline genuinely dead — or am I assuming it is? (Unverified = verify before signing)

---

## Verdict

**The original "Accept Bayview" recommendation does not survive the premortem as written.**

It survives conditionally — if and only if all three of the following are simultaneously true:
1. Written post-order mandate confirmed (permanent headcount, budget authority, post-remediation charter)
2. Engineer-adjacent scope confirmed (internal build team, non-CAB Python environment, <70% document deliverables)
3. Credential portability verified via LinkedIn audit (comparable-scope practitioners have accessed target roles)

If any one of these three fails, decline. Not "revisit" — decline. The baseline case (sign because the title is good and the role sounds technical) is not a case. It is a hope wearing diligence language.

If diligence fails Bayview, the right response is not defaulting back to Protiviti. It is running three parallel in-house processes at institutions where the Protiviti CoE work produces the operator credential at sufficient scale: top-regional banks ($50B–$200B assets), large insurers, and mid-large asset managers with active quant model portfolios. Those institutions exist in South Florida and remotely. The candidate's profile maps directly to them. Bayview is one option, not the only option.

---

*Premortem conducted May 26, 2026. Seven parallel failure investigators. Synthesis by lead analyst.*
*Methodology: Gary Klein premortem / Kahneman recommended technique. Frame: November 2026, plan failed, working backward.*
