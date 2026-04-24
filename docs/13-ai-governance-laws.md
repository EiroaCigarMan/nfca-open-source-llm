# AI Governance Laws — Federal and Texas Landscape

> **Summary:** AI governance law is a different legal area from CJIS compliance. CJIS tells you how to protect criminal justice information. AI governance law tells you what you can lawfully do with an AI system — no matter what data it handles.
>
> This chapter maps the federal and Texas legal landscape as of April 2026 for law enforcement agencies, fusion centers, real-time crime centers, and other government agencies evaluating open-source AI. It explains how Texas's Responsible AI Governance Act (TRAIGA) layers on top of the existing law enforcement statutory stack, and provides a checklist of questions to take to your agency's legal counsel before deploying AI.
>
> These are new areas of law with limited court decisions. This chapter is informational, not legal advice.

**Important:** This chapter identifies laws, executive orders, and administrative rules for awareness. It does not provide legal advice. Agencies should consult their legal counsel, CJIS Systems Officer, and records management professionals for guidance specific to their jurisdiction and work. Federal AI policy has shifted several times in 2025. Always check whether a cited source is still current before relying on it.

**Why Texas is the worked example.** This chapter uses Texas as a detailed case study because Texas was the first large state to pass a comprehensive AI governance law (TRAIGA), and many other states have introduced similar frameworks. If your agency is not in Texas, the TRAIGA walkthrough still shows the *pattern* that other state laws are likely to follow: intent-based prohibitions, disclosure obligations, administrative rules, and attorney general enforcement. The federal sections apply to all state and local agencies.

**Currency:** All citations verified as of April 24, 2026. Re-verify before relying on any specific source.

---

## Table of Contents

- [Why This Chapter Exists](#why-this-chapter-exists)
- [The Three-Layer Landscape](#the-three-layer-landscape)
- [Federal Layer — Executive, OMB, and NIST](#federal-layer--executive-omb-and-nist)
- [Federal Reach-Down to Local Agencies](#federal-reach-down-to-local-agencies)
- [Texas Layer 1 — TRAIGA (Business & Commerce Code Chapter 552)](#texas-layer-1--traiga-business--commerce-code-chapter-552)
- [Texas Layer 2 — Companion Statutes and DIR Rules](#texas-layer-2--companion-statutes-and-dir-rules)
- [Texas Layer 3 — How TRAIGA Layers on Existing TX LE Law](#texas-layer-3--how-traiga-layers-on-existing-tx-le-law)
- [Constitutional Overlay — Fourth Amendment and Equal Protection](#constitutional-overlay--fourth-amendment-and-equal-protection)
- [What This Means for Your Local LLM Deployment](#what-this-means-for-your-local-llm-deployment)
- [Consult-Counsel Checklist](#consult-counsel-checklist)
- [Key Takeaways](#key-takeaways)
- [References](#references)

---

## Why This Chapter Exists

Throughout this repository, [Chapter 9 — CJIS Compliance](09-cjis-compliance.md) is the main answer to "how do I protect criminal justice information when using AI?" CJIS tells you the *security* requirements — authentication, audit logging, encryption, incident response — for any system that handles CJI.

**AI governance law is a different question.** It asks: *what can you lawfully do with an AI system, no matter what data it handles?*

Three examples show the difference:

- **Example 1 — No CJI, but AI law still applies.** An analyst uses a local LLM to draft a press release about a solved case. No CJI is involved, so CJIS does not apply. But if the agency is in Texas, TRAIGA §§ 552.051-.057 apply, the Texas Public Information Act applies, and disclosure obligations under Texas Senate Bill 1964 apply.
- **Example 2 — Biometric scraping is governed by AI law, not CJIS.** A fusion-center supervisor uses a commercial facial-recognition vendor that has scraped billions of images from the internet. CJI may or may not be involved, depending on the match target. TRAIGA § 552.054 governs the scraping question directly. Texas's Capture or Use of Biometric Identifier Act (CUBI, Business & Commerce Code § 503.001) governs the vendor's upstream capture. Neither question is a CJIS question.
- **Example 3 — Both apply at once.** A real-time crime center deploys an LLM to summarize incident reports that contain CJI. Both sets of rules apply. CJIS governs the security architecture. TRAIGA and SB 1964 govern the disclosure and use-case framework.

This chapter covers the *governance-law* side. The *security-compliance* side is in [Chapter 9](09-cjis-compliance.md). The *policy-and-evidentiary* side (Brady, Giglio, Daubert, FOIA) is in [Chapter 11](11-security-considerations.md). All three are complementary. A compliant deployment answers all three.

---

## The Three-Layer Landscape

Any government agency deploying AI in 2026 operates inside three overlapping legal layers. The table below uses Texas as the worked example because Texas has the most complete set of enacted state AI rules. Agencies in other states face a similar structure — federal rules on top, state statutes in the middle, and state administrative rules at the bottom.

| Layer | What it governs | Primary sources |
|---|---|---|
| **Federal** | Federal executive posture, OMB AI guidance, NIST standards, federal grant conditions, shared-system access (CJIS, N-DEx, JTTF) | EO 14179, EO 14319, Dec 11 2025 EO; OMB M-25-21, M-25-22, M-26-04; NIST AI RMF 1.0; FBI CJIS Security Policy v6.0 |
| **Texas statute** | Direct statutory obligations on governmental entities — prohibitions, disclosure duties, enforcement authority | TRAIGA (Bus. & Com. Code Ch. 552); SB 1964; HB 2818; HB 3512; CUBI (§ 503.001); TX CCP Art. 2.132-2.134 and 39.14; TX Gov't Code Ch. 552 (PIA) |
| **Texas administrative** | Binding administrative rules implementing the statutes — ethics codes, risk officer requirements, vendor contracting standards | 1 TAC Chapter 219 (DIR rules on AI ethics, risk management, heightened-scrutiny assessments); TCOLE rules (Ch. 1701) |

**The key principle:** these layers *stack* — they do not replace each other. TRAIGA did not replace CJIS. CJIS does not override TRAIGA. Neither overrides the U.S. Constitution. A compliant AI deployment satisfies all three layers at the same time.

---

## Federal Layer — Executive, OMB, and NIST

Federal AI policy went through a complete reset between January 2025 and December 2025. If your agency last reviewed federal AI guidance in 2024, that guidance is now out of date. Here is what is currently in force as of April 2026:

### Executive Order 14179 — "Removing Barriers to American Leadership in AI"

- **Signed:** January 23, 2025 (90 FR 8741)
- **Status as of April 2026:** IN FORCE
- **What it did:** Rescinded EO 14110 (Biden, October 2023, "Safe, Secure, and Trustworthy Development and Use of AI"). Directed federal agencies to re-orient AI policy toward adoption-first, review and unwind actions taken under EO 14110, and develop an AI Action Plan within 180 days.
- **Full text:** [Federal Register — EO 14179](https://www.federalregister.gov/documents/2025/01/31/2025-02172/removing-barriers-to-american-leadership-in-artificial-intelligence)

### Executive Order 14319 — "Preventing Woke AI in the Federal Government"

- **Signed:** July 23, 2025
- **Status as of April 2026:** IN FORCE
- **What it did:** Established two "Unbiased AI Principles" — (1) truth-seeking (factual accuracy and uncertainty acknowledgement) and (2) ideological neutrality — as federal procurement criteria for large language models. Required OMB guidance within 120 days (implemented as M-26-04).
- **Relevance for local agencies:** Any federal AI system accessed by a local officer on a federal task force (for example, a JTTF seat) is now subject to these principles. The reach into local-only deployments is limited.

### Executive Order of December 11, 2025 — "Ensuring a National Policy Framework for Artificial Intelligence"

- **Signed:** December 11, 2025 (published Federal Register Dec 16, 2025; Doc 2025-23092)
- **Alternative title on White House site:** "Eliminating State Law Obstruction of National Artificial Intelligence Policy"
- **Status as of April 2026:** IN FORCE
- **What it did:** Established a DOJ AI Litigation Task Force within 30 days to challenge state AI laws deemed inconsistent with federal policy. Directed agencies to assess whether they may condition discretionary grants on states not enforcing conflicting AI laws. Directed FCC and FTC to pursue AI-related regulatory actions.
- **Carve-outs — expressly NOT preempted:** (1) child-safety protections, (2) AI compute and data-center infrastructure (beyond generally applicable permitting), (3) **state government procurement and use of AI**, (4) topics TBD.
- **Why the state-procurement carve-out matters:** The part of TRAIGA that regulates *how state and local agencies use AI* (§§ 552.051-.057) falls inside this carve-out. That makes it the part of TRAIGA least likely to face a near-term federal preemption challenge. Other state AI laws focused on private-sector conduct may be more exposed to preemption.
- **Full text:** [Federal Register — Dec 11 2025 EO](https://www.federalregister.gov/documents/2025/12/16/2025-23092/ensuring-a-national-policy-framework-for-artificial-intelligence)

### OMB AI Guidance — Current In-Force

| Memo | Issued | Status | What it governs |
|---|---|---|---|
| **M-25-21** — "Accelerating Federal Use of AI through Innovation, Governance, and Public Trust" | April 3, 2025 | IN FORCE (replaces M-24-10) | Federal agency AI governance framework |
| **M-25-22** — "Driving Efficient Acquisition of Artificial Intelligence in Government" | April 3, 2025 | IN FORCE (replaces M-24-18) | Federal AI acquisition — competitive marketplace, performance tracking |
| **M-26-04** — "Increasing Public Trust in Artificial Intelligence Through Unbiased AI Principles" | December 11, 2025 | IN FORCE (implements EO 14319; expires Dec 11, 2027) | Federal LLM procurement — truth-seeking, ideological-neutrality contract terms |

**Explicitly rescinded:**
- M-24-10 (Biden AI governance, March 28, 2024) — **rescinded** April 3, 2025
- M-24-18 (Biden AI acquisition, October 2024) — **rescinded** April 3, 2025

### NIST AI Risk Management Framework

- **NIST AI RMF 1.0** — Released January 26, 2023. **Remains the canonical framework as of April 2026.** Some secondary commentary references a "2.0" — treat AI RMF 1.0 as authoritative until NIST publishes a formally numbered 2.0 document.
- **NIST AI 600-1 — Generative AI Profile** — Released July 26, 2024. IN FORCE. Roughly 400 mitigation actions for generative AI risks.
- **NIST IR 8596 (draft)** — Cybersecurity Framework Profile for AI. Applies CSF 2.0 to AI systems. Useful for agency CISO/CIO implementations.

**Why NIST AI RMF matters more than its size suggests.** Several legal regimes point to NIST as *the* standard:

- Texas TRAIGA § 552.105(e) treats substantial NIST AI RMF compliance as an **affirmative defense** to Attorney General enforcement. In plain English: if you followed NIST, you have a legal shield.
- Federal AI procurement under OMB M-25-21 and M-25-22 anchors on the RMF.
- Texas DIR's administrative rule at 1 TAC § 219.24 requires NIST AI RMF contract terms for state-agency AI vendors.

The framework is becoming the de facto national standard. Agencies that build their governance around NIST get forward compatibility no matter which regulatory regime eventually prevails.

---

## Federal Reach-Down to Local Agencies

A common misconception: "Federal AI executive orders don't apply to us — we're a city police department" (or a county sheriff's office, or a non-federal fusion center). That statement is half right. Federal EOs do not *directly* bind local or state agencies. But they reach local agencies *indirectly* through four levers:

1. **Grant conditions** — DOJ, DHS, and CISA grants carry pass-through conditions, assurances, and (increasingly) AI-specific clauses.
2. **Data-sharing access conditions** — CJIS Security Policy, N-DEx User Agreement, and NGI MOU terms bind AI systems that touch federal data.
3. **Task-force participation MOUs** — JTTF, OCDETF, and HIDTA seats inherit federal AI requirements while the officer operates in that capacity.
4. **Federal cooperative procurement** — GSA Schedules and cooperative purchasing routes carry federal acquisition rules even when the buyer is a local agency.

### What the FY 2025 / FY 2026 Grant Solicitations Actually Require

| Grant | AI-specific conditions (as of April 2026) |
|---|---|
| Byrne-JAG (O-BJA-2025-172542, -172541) | **None explicit.** Title VI nondiscrimination assurances under 28 CFR Part 42 Subpart C; 2 CFR 200 procurement; immigration cooperation condition added by the "One Big Beautiful Bill Act." |
| COPS CHP / SVPP FY25 NOFOs | **None explicit.** 25% local cash match, community policing plan, school safety assessment (SVPP). |
| HSGP FY 2025 | **No explicit AI procurement clause.** DHS AI use and acquisition policy is being revised under M-25-21; downstream pass-through conditions are expected in future cycles. |
| SLCGP FY 2025 | **None explicit.** AI deployment must be documented in the agency Cybersecurity Plan; NCSR reporting applies. |

The headline: *as of April 2026, there are fewer AI-specific grant conditions than many agencies expected.* Future grant cycles may update their terms.

### Where AI Binding Actually Happens

Even though the FY 2025 grant solicitations are quiet on AI, the real binding happens in the security and data-sharing rules that your agency already follows:

- **CJIS Security Policy v6.0 (December 27, 2024)** — No dedicated "AI" policy area. But any AI system that processes CJI must meet CJIS's full requirements: FIPS 140-3 encryption, multi-factor authenticated access, tamper-evident audit trails, and fingerprint-based background checks for administrators. **There is no AI exemption.** An LLM used to analyze NCIC returns or case-file CJI inherits all of CJIS 6.0.
- **N-DEx User Agreement** — Purpose-of-use controls, limits on sharing data further, and logging requirements all apply when AI analytics run against N-DEx data.
- **NGI Memorandum of Understanding** — Facial-recognition access to the FBI's Interstate Photo System requires an MOU. The Government Accountability Office has repeatedly flagged inadequate civil-liberties training; expect tighter future conditions.
- **JTTF MOU supervision terms** — Binding on state and local officers while they are acting in a federal-task-force capacity.

### The DOJ Civil Rights Shift (December 2025)

The single biggest 2025 federal change for law enforcement AI sits in civil rights enforcement, not in AI policy:

- **December 9, 2025:** DOJ finalized a rule rolling back **Title VI disparate-impact enforcement**. Investigations are now limited to *purposeful discrimination* theories — meaning the government must prove intent to discriminate, not just that a system produces unequal outcomes.
- **Impact:** The main federal civil-rights tool historically used to challenge biased predictive policing, automated license plate readers (ALPR), and facial-recognition systems has been substantially weakened at the federal level.
- **What remains available:** Purposeful-discrimination theories (intent required), Fourth Amendment challenges, state constitutional claims, and state-level civil-rights enforcement.
- **Sign of the shift:** DOJ Civil Rights Division's AI page was archived at `/archives/crt/ai` during the transition.

### The Preemption Wave — Watch Item

The December 11, 2025 EO directs agencies to consider whether they can condition discretionary grants on states *not* enforcing "conflicting" AI laws. The practical second-order effect for agencies in states with strong AI laws (Texas, Colorado, California):

- If a state's AI law were flagged as "conflicting" (a contested and litigated question), federal discretionary money that flows through that state could be placed at risk, which would cascade to local agencies receiving state-administered pass-through awards.
- For Texas: the EO's state-procurement carve-out offers some protection for TRAIGA's governmental-entity provisions (§§ 552.051-.057), because those regulate state and local agency *use and procurement* of AI — a category expressly carved out of preemption.
- First preemption test cases are expected against Colorado's SB 205 and California's AI statutes rather than TRAIGA. But the litigation posture is fluid — track it.

---

## Texas Layer 1 — TRAIGA (Business & Commerce Code Chapter 552)

TRAIGA — the Texas Responsible Artificial Intelligence Governance Act — is the statutory centerpiece. It is **codified in the Business & Commerce Code, not the Government Code.** Some secondary commentary cites the wrong codification; always use the Business & Commerce Code citation.

### The Essentials

| Field | Value |
|---|---|
| **Statute** | Texas Business & Commerce Code Chapter 552 — Artificial Intelligence Protection |
| **Enacting act** | Acts 2025, 89th Leg., R.S., Ch. 1174 (H.B. 149), Section 4 |
| **Signed** | June 22, 2025 (Governor Abbott) |
| **Effective** | January 1, 2026 (uniform — no staggered dates) |
| **Status as of April 2026** | IN FORCE. No injunctions, implementation delays, or filed preemption challenges identified as of April 24, 2026. |
| **Statute URL** | [statutes.capitol.texas.gov — Ch. 552](https://statutes.capitol.texas.gov/Docs/BC/htm/BC.552.htm) |
| **Enforcement** | Texas Attorney General — exclusive. No private right of action. |

### Who Is Covered

TRAIGA reaches three classes of actors under § 552.002:

1. **Developers** — persons developing AI systems offered in Texas or to Texas residents.
2. **Deployers** — persons deploying AI systems in Texas or whose AI is used by Texas residents.
3. **Governmental entities** — "any department, commission, board, office, authority, or other administrative unit of this state or of any political subdivision of this state that exercises governmental functions under the authority of the laws of this state."

**What this means for Texas law enforcement and public safety agencies:**

- Municipal police departments, county sheriff's offices, the Texas Department of Public Safety, and other state agencies are all **covered as governmental entities.**
- Regional fusion centers and real-time crime centers operated under municipal or state authority are **covered through their host agency.**
- Institutions of higher education and hospital districts are expressly excluded from the § 552.051 disclosure requirement — a narrow carve-out that does not extend to other prohibitions.
- **Federal task forces operating in Texas:** TRAIGA does not directly regulate federal agencies (the Supremacy Clause of the U.S. Constitution blocks that). A state or local officer assigned to a federal task force is still subject to TRAIGA when acting in the state or local capacity or using state or local systems. What happens when a state/local officer uses a federal AI system on a federal task force is **unresolved** — there is no AG opinion or case law on point as of April 2026.
- **Preemption of local AI ordinances:** Chapter 552 preempts any local ordinance, rule, or regulation adopted by a city or county concerning AI systems. A Texas city cannot adopt a stricter local AI rule that conflicts with Chapter 552.

### Prohibited Practices

| Section | Prohibition | Applies to |
|---|---|---|
| § 552.051 | AI disclosure to consumers (before or at the time of interaction); plain English; no dark patterns. Disclosure alone suffices — consent not required. | Governmental entities + healthcare providers |
| § 552.052 | Developing or deploying AI intended to incite physical self-harm, harm to another, or criminal activity. | Any person |
| § 552.053 | **Governmental social scoring** — classifying persons by social behavior or personal characteristics with intent to assign a social score resulting in detrimental treatment or rights infringement. | **Governmental entities only** |
| § 552.054 | **Governmental biometric identification** of a specific individual using biometric data, OR targeted/untargeted gathering of images or other media from the internet or publicly available sources without consent, **if** the gathering would infringe a U.S. or Texas constitutional right or violate state/federal law. | **Governmental entities only** |
| § 552.055 | Developing AI with sole intent to infringe U.S. constitutional rights. | Any person |
| § 552.056 | Deploying AI with intent to unlawfully discriminate against a protected class. **Disparate impact alone is insufficient.** | Any person |
| § 552.057 | Developing or distributing AI intended to produce CSAM or Penal Code § 21.165-violating deepfakes. | Any person |

### The § 552.054 "Constitutional Rights" Limiter — The Operational Pressure Point

§ 552.054 only prohibits biometric gathering or image scraping "if the gathering would infringe on any right of the individual under the United States Constitution, the Texas Constitution, or state or federal law." In practice:

- **Biometric collection with a warrant** (or that otherwise follows Fourth Amendment rules) is generally outside the prohibition.
- **Biometric collection without legal process that would violate constitutional or statutory rights** is prohibited — even for law enforcement purposes.

This is the pressure point for fusion centers and real-time crime centers. Tools that scrape open-source imagery and run face recognition against the Texas population sit in a gray zone. If the scrape or match could be characterized as infringing Fourth Amendment or Texas constitutional privacy rights, or as violating CUBI, the Attorney General can pursue the agency.

### CUBI (§ 503.001) Amendments via TRAIGA — Impact on Law Enforcement

TRAIGA amended Texas's pre-existing Capture or Use of Biometric Identifier Act:

- **§ 503.001(b-1)** — Simply having an image online does not count as the person's consent to biometric capture, unless the person posted it themselves. This closes the Clearview-style argument that "if the photo is public, consent is implied."
- **§ 503.001(e)(2)** — Training-phase exception: biometric capture to develop an AI model is allowed, unless the system is later used to uniquely identify a specific individual. Identification-phase use triggers full CUBI compliance.
- **§ 503.001(e)(3)** — Security and fraud exception: biometric capture is allowed for detecting, preventing, or investigating security incidents, identity theft, fraud, harassment, or other illegal activity. This is the closest thing TRAIGA provides to a law-enforcement-friendly exception — but it is narrower than "general surveillance."
- **§ 503.001(f)** — Trapdoor rule: if a biometric identifier that was captured for training is later used for a commercial purpose, full CUBI compliance applies retroactively.

### Enforcement Economics

| Tier | Penalty |
|---|---|
| Curable violation | $10,000-$12,000 per violation |
| Uncurable violation | $80,000-$200,000 per violation |
| Continuing violation (daily) | $2,000-$40,000 per day |
| Licensing-agency-sanction overlay | Up to $100,000 (if violator holds a state license) |

- **60-day cure period** (§ 552.104) before penalties attach for curable violations. The Attorney General issues written notice; the agency submits documented policy changes.
- **Affirmative defenses** in § 552.105(e) include: a third party misused the AI without the deployer's knowledge; the violation was discovered through adversarial or red-team testing; the AI system was never actually deployed; and **substantial compliance with the NIST AI Risk Management Framework** (the four core functions — GOVERN, MAP, MEASURE, MANAGE).

### The Regulatory Sandbox (§§ 552.151 et seq.)

- **Administrator:** Texas Department of Information Resources (DIR), in consultation with the Texas AI Advisory Council.
- **Duration:** Up to 36 months of testing under relaxed regulatory constraints.
- **Protections during participation:** AG cannot file charges and state agencies cannot pursue punitive action for violations of waived state laws.
- **Application:** AI system description, benefit assessment, mitigation plans, proof of federal AI compliance. Quarterly reports required.
- **Status (April 2026):** DIR implementation rules for the sandbox are in development. Practitioner commentary in mid-2025 indicated completion was expected by mid-2026; current status should be verified directly on the DIR website before applying.

### Predictive Policing — Reached Indirectly

TRAIGA does not contain a dedicated "predictive policing" prohibition. Predictive-policing tools are reached through the general rules:

- § 552.053 — if the tool assigns a social score that produces harm to a person.
- § 552.054 — if the tool uses biometric gathering that infringes constitutional rights.
- § 552.056 — if the tool is deployed with intent to discriminate (disparate impact alone is not enough).

Practitioner commentary treats predictive-policing tools as presumptively under scrutiny through these sections. Counsel reviewing a specific deployment can assess which of the three pathways (social scoring, biometric gathering, discriminatory intent) applies.

---

## Texas Layer 2 — Companion Statutes and DIR Rules

TRAIGA does not operate alone. Three companion statutes from the same 89th Legislature and a full DIR rulemaking preceded or accompanied TRAIGA's effective date:

### SB 1964 (effective September 1, 2025)

- Requires DIR to maintain a statewide inventory of AI systems used by state agencies.
- Mandates an AI code of ethics (now codified in 1 TAC Chapter 219, § 219.11).
- Requires **state agencies and local governments** to (a) publicly disclose AI use policies, (b) provide clear notice when AI is used in a decision affecting the individual, and (c) conduct impact assessments for heightened-scrutiny systems.
- Creates pre-deployment R&D support for eligible entities.

### HB 2818 (effective September 1, 2025)

- Creates an **AI Division within DIR** tasked with helping state agencies adopt generative AI and producing cost-analysis reports per project.

### HB 3512 (effective September 1, 2025)

- Requires **annual certified AI awareness training** for state and local government employees and officials beginning FY 2026.
- Binding on local LE employees. DIR publishes the certification standards at [dir.texas.gov/statewide-artificial-intelligence-ai-awareness-training](https://dir.texas.gov/statewide-artificial-intelligence-ai-awareness-training).

### 1 Texas Administrative Code Chapter 219 (adopted March 2026)

DIR adopted 1 TAC Chapter 219 in March 2026, operationalizing SB 1964 and the DIR-assigned rulemaking authority under TRAIGA. Key provisions:

- **§ 219.11 — AI Code of Ethics.** Ten binding principles: human oversight, fairness, accuracy, redress, transparency, data privacy, security, accountability, evaluation, documentation.
- **§ 219.21 — AI Risk Management.** Each covered entity must designate an **AI Risk Officer** and maintain an inventory of heightened-scrutiny AI systems.
- **§ 219.22 — Risk Assessments for Heightened-Scrutiny Systems.** Pre-deployment written assessments covering security risks, performance and accuracy metrics, and transparency of algorithms and training data.
- **§ 219.23 — Impact Assessments** for state agencies: PII processing, unlawful-harm risks, monitoring intervals, retention protocols.
- **§ 219.24 — Framework Guidelines.** Acceptable-use policies, employee training, and **contractual vendor compliance with the NIST AI RMF**.

**Applicability to local LE:** Rules apply to state agencies and higher-ed; they apply to local governments *with limited scope for heightened-scrutiny AI systems*. A local PD's AI that drives "consequential decisions" falls within scope; routine administrative AI use likely does not.

**The procurement leverage point:** Local entities purchasing AI through DIR-CPO-5148/5152 cooperative contracts inherit contract terms that DIR can (and under SB 1964 must) align with the § 219.24 framework. DIR shapes LE AI behavior through procurement boilerplate long before TRAIGA enforcement kicks in.

### Attorney General Enforcement Posture

The AG has not yet published a formal opinion interpreting Chapter 552 (as of April 2026). But the AG's *pre*-TRAIGA AI enforcement track record is informative:

- **Pieces Technology settlement (September 2024)** — first-in-nation AG settlement over generative-AI marketing claims, brought under the Texas Deceptive Trade Practices Act, not a dedicated AI statute.
- **DeepSeek investigation (February 2025)** — CIDs issued to Google and Apple alleging TDPSA violations.
- **Consumer Protection Division AI team (June 2025)** — dedicated AI/privacy enforcement unit inside the AG's office.

After TRAIGA's effective date, AG authority compounds: enforcement under the DTPA + CUBI + TDPSA + Chapter 552 all in parallel.

### Gubernatorial Executive Orders

- **EO GA-48 (November 19, 2024) — "Hardening of State Government"** — Requires state agencies to harden systems against foreign-adversary access; directs the DIR prohibited-technologies list.
- **January 31, 2025 DeepSeek / RedNote order** — Added DeepSeek, RedNote, Webull, Tiger Brokers, Moomoo, and Lemon8 to the prohibited-technologies list for state-issued devices and personal devices used for state business.
- **DIR Covered Applications / Prohibited Technologies list** — operational product of GA-48 and subsequent orders; binds state agencies directly and local agencies through DIR contracts, state-managed networks, or grant conditions.

### Texas AI Advisory Council

- Seven voting members appointed by the Governor (3), Lieutenant Governor (2), and Speaker of the House (2). Housed administratively under DIR.
- **Advisory only** — the Council does not promulgate binding rules. Rulemaking authority rests with DIR.
- Duties: training for state and local agencies; AI policy advisory; TRAIGA effectiveness evaluation; legislative recommendations.
- 2026 interim report and roster: not publicly confirmed at the time of this writing. Verify on the DIR site directly.

---

## Texas Layer 3 — How TRAIGA Layers on Existing Texas Law Enforcement Law

A Texas law enforcement agency does not start compliance from a blank slate. Texas officers already operate under TCOLE licensing, racial-profiling data collection (Code of Criminal Procedure Art. 2.132-2.134), the Public Information Act, CUBI, the Texas Law Enforcement Telecommunications System (TLETS) and CJIS, and Article 39.14 discovery. TRAIGA layers *on top* of all of it — TRAIGA does not replace any of it.

### TCOLE (Texas Occupations Code Chapter 1701)

- As of April 2026, **there is no TCOLE rule specifically requiring AI training or AI proficiency certification for peace officers.** The closest comparison points are training that TCOLE already requires for other technologies: Body-Worn Camera Training (Course #8158, 2 hours, required under 37 TAC § 218.9), the New Supervisor Course, and Racial Profiling Training (Course #3256).
- **Texas Government Code § 2054.5193** requires annual AI awareness training — but that requirement runs through DIR, not TCOLE. It is unsettled whether it applies to municipal or county officers. A conservative reading applies it to sworn officers of state agencies (DPS, university PDs) and not to municipal or county officers unless the agency elects in.
- Supervisor responsibility for analytical tools comes from TCOLE general supervision rules (37 TAC § 217.11) and the duty to intervene (Texas Occ. Code § 1701.253(n)) — not from any AI-specific rule. **For TCOLE purposes, an AI-assisted decision is still an officer decision.**

### CCP Art. 2.132-2.134 (Racial Profiling)

These statutes do not mention AI. But the way they require agencies to collect and report stop data creates three pressure points once an AI tool ranks, flags, or routes stops:

1. **Why the stop happened.** If an ALPR hit, a hotspot prediction, or a facial-recognition lead drove the initial contact, that fact belongs in the Art. 2.133 data — even though no field in the current TCOLE reporting form captures it. Agencies need a local data-capture overlay to record it.
2. **Disparate-impact exposure.** Art. 2.134(b)(1) requires annual comparative analysis by race and ethnicity. If AI outputs drive stops into minority census tracts at a higher rate, the annual report will show it. Art. 2.134(d) says the data is not by itself evidence of racial profiling against an individual officer — but that does not protect the algorithm from challenge.
3. **Complaint process.** Art. 2.132(b)(3) requires a process to receive complaints. If an AI is the real cause of a complained-about stop, the subject of the complaint is a system, not an officer. No Texas statute tells agencies how to investigate a machine.

### Public Information Act (Texas Government Code Chapter 552)

Note: this is a different Chapter 552 from TRAIGA — this one is in the Government Code and governs public records, while TRAIGA is in the Business & Commerce Code. The statutory scheme in Texas uses "Chapter 552" in multiple places; always check which code you're looking at.

The Public Information Act (PIA) starts from a presumption that government records must be disclosed. AI outputs, prompts, model logs, and transcripts produced by or for a governmental body are "public information" under § 552.002(a) when they document official business. The familiar law-enforcement-friendly exceptions apply: § 552.108 (law enforcement), § 552.107 (attorney work product), § 552.111 (deliberative process), and § 552.101 (other statutorily confidential information, including CJIS).

**As of April 2026, the Texas Attorney General has not issued a formal Open Records Decision on how AI prompts, model weights, or chat logs are treated under the PIA.** Texas State Library guidance ("Classifying AI-Generated Records," June 2024) describes AI outputs as records subject to the existing Local Schedule PS retention periods. Under that guidance, an AI-drafted report is treated the same as a human-drafted report for retention purposes, and a prompt log is typically treated as working papers — unless the prompt itself embodies an official decision.

### CUBI and Face Recognition

No Texas statute specifically regulates LE use of face recognition as of April 2026. The regime is patchwork:

- **CUBI** (§ 503.001) governs commercial capture of biometric identifiers with a warrant pathway for LE disclosure.
- **TRAIGA § 552.054** prohibits governmental use of AI to uniquely identify individuals using biometric data scraped from publicly available sources without consent — the operative constraint on face-recognition-at-scale by Texas LE.
- **CUBI § 503.001(e)(3)** security/fraud exception is narrower than "general surveillance."
- **Local posture:** Local governance varies across Texas cities. Austin adopted the TRUST Act (Transparent and Responsible Use of Surveillance Technology) and has published surveillance-tech regulations; Dallas has a publicly-disclosed Clearview AI contract with internal review requirements; Houston and San Antonio have no dedicated face-recognition ordinances as of April 2026.

### TLETS and TX DPS CJIS

- Neither the 2025 TCIC/TLETS Full Access Operation Manual nor DPS's public security-awareness materials contain an AI-specific section as of April 2026.
- The operating constraint is the general CJIS Security Policy prohibition on sharing CJI with unauthorized systems — which includes sending CJI to a public LLM or any cloud AI service that is not CJIS-compliant. This is the most immediate bright-line AI restriction in the stack, and it applies today under existing CJIS rules without any new statute.

### CCP Art. 39.14 (Michael Morton Act)

Art. 39.14 obligates the State to produce documents and tangible things material to any matter in the prosecution's possession, custody, or control — plus the continuing *Brady* duty (also codified in Art. 39.14(h)).

**AI implications** — structural exposure without Texas case law on point:

- AI-generated reports, summaries, and leads fall within "documents" under Art. 39.14(a). Preservation is the conservative practice.
- Prompt logs and model outputs are tangible things reflecting investigative process — discoverable if the defense can show they are material (meaning relevant to the case).
- Third-party AI tool outputs (for example, a Clearview candidate list) are in "the possession, custody, or control of the state or any person under contract with the state" — meaning vendor-side logs count as state-held material for discovery purposes.
- Source code and algorithmic logic: Texas has no binding appellate case equivalent to New Jersey's *State v. Pickett* (which ordered source-code discovery for the TrueAllele DNA tool). The Texas materiality standard from *Watkins v. State* governs. An adequately framed defense request can reach algorithm documentation on a relatively modest showing of materiality.

See [Chapter 11](11-security-considerations.md) for the federal *Brady*/*Giglio* and *Daubert* framework; this section addresses the Texas-statutory overlay.

### TRAIGA-to-Stack Conflicts

| Pressure point | Interaction |
|---|---|
| TRAIGA § 552.051 disclosure vs. Art. 2.132 complaint process | Disclosure at point of contact creates a record visible in PIA requests and Art. 2.134 analyses. Standardize disclosure language. |
| TRAIGA § 552.054 biometric rule vs. CUBI LE exception | The face-rec carve-out for "investigating illegal activity" is real but narrower than CUBI's general LE-disclosure pathway. Verify vendors fit within both. |
| TLETS / CJIS vs. TRAIGA | CJIS constrains data flowing *into* AI. TRAIGA constrains what AI *outputs*. Both apply. |
| Art. 39.14 preservation vs. TRAIGA minimization | Discovery wins. Written retention policies must distinguish evidentiary from operational data. |

---

## Constitutional Overlay — Fourth Amendment and Equal Protection

Statutes and executive orders are the overlay; constitutional doctrine is the substrate. A Texas LE AI deployment must satisfy not just TRAIGA and CJIS but the underlying constitutional framework. This section sketches the doctrine — it is not an exhaustive legal analysis.

### Fourth Amendment

- ***Carpenter v. United States*** (2018) — held that a warrant is generally required when the government obtains historical cell-site location data from a third party. Later cases have extended this logic to other digital surveillance contexts. AI tools that aggregate publicly scraped data may raise similar concerns — the aggregate can reveal patterns that the individual pieces did not.
- **Reasonable expectation of privacy in AI-aggregated data** — an open question in the courts. Some courts have treated aggregate analysis differently from collection of a single data point.
- **Algorithmic suspicion** — whether an AI-generated lead establishes reasonable suspicion or probable cause on its own is unsettled. Practitioner commentary generally treats AI output as an investigative lead that requires independent corroboration, rather than as itself the basis for a stop or arrest.

### Texas Constitution Art. I § 9 (Search and Seizure)

The Texas Constitution's search-and-seizure provision is independently interpretable by Texas courts and in some contexts has been read more protectively than the federal Fourth Amendment. Agencies deploying AI surveillance tools should expect defense counsel to raise both federal and state constitutional challenges; state-constitutional review may produce different outcomes from federal review.

### Equal Protection and Discrimination

- **Intent-based framework** — Federal equal-protection analysis under *Washington v. Davis* (1976) requires discriminatory intent, not just disparate impact. Consistent with TRAIGA § 552.056's intent requirement.
- **Title VI disparate-impact enforcement by DOJ was narrowed December 9, 2025** — see federal section above. This removes one historical federal-regulatory lever against biased AI in LE but does not affect state or constitutional intent-based challenges.
- **State civil-rights enforcement** — state attorneys general retain authority; New Jersey's algorithmic-discrimination guidance is an illustrative model.

### *Brady* / *Giglio* / *Daubert* for AI Evidence

Covered in detail in [Chapter 11 — Security Considerations](11-security-considerations.md). The short version: AI-drafted investigative products may be subject to discovery obligations under *Brady v. Maryland* (1963) and *Giglio v. United States* (1972); AI-assisted analysis offered in court may be scrutinized under *Daubert v. Merrell Dow Pharmaceuticals* (1993) or the *Frye* standard. Texas LE deployments layer Article 39.14 on top of federal *Brady* obligations.

---

## What This Means for Your Local LLM Deployment

### Six Axes of Compliance (Texas Example)

A Texas law enforcement AI deployment in 2026 faces exposure on six axes at the same time:

1. **TRAIGA governmental-entity provisions** (§§ 552.051-.057).
2. **SB 1964 disclosure and impact-assessment obligations.**
3. **1 TAC § 219.24 NIST AI RMF vendor contracting** — if the AI system is a heightened-scrutiny system.
4. **CUBI § 503.001** — if biometric data is involved.
5. **HB 3512 annual AI awareness training** for all employees.
6. **Attorney General enforcement** under Chapter 552, the Deceptive Trade Practices Act, CUBI, and the Texas Data Privacy and Security Act — any or all of which can apply in parallel.

Buying AI outside DIR's cooperative contracts does not escape this surface. The statutes bind the agency regardless of how the AI is procured. What direct procurement *does* change: the agency loses DIR's vendor vetting and the § 219.24-aligned contract boilerplate. The burden of NIST AI RMF compliance shifts to the agency's own counsel and procurement staff.

**Agencies outside Texas:** the principle still applies. State statutes, state administrative rules, state biometric-privacy laws, state civil-rights laws, and state AG enforcement combine to create a similar multi-axis surface. The names and section numbers differ; the structure is the same.

### Practical Compliance Sequencing

Before deploying AI in a law enforcement context, the following should be true:

1. Written agency-adopted AI policy, reviewed by legal counsel.
2. CJIS compliance of the AI platform verified in writing — if the system will touch CJI.
3. Biometric-privacy vendor compliance documented (CUBI in Texas, similar statutes in other states).
4. A way to capture AI-influenced stops in racial-profiling data collection, if state law applies.
5. Retention schedule aligned with the applicable state records schedule and discovery preservation duties.
6. Required disclosure language ready at any point where the public interacts with the AI.
7. Supervisor review loop — no AI output becomes an officer decision without human sign-off.
8. Preservation protocol for prompts, outputs, and vendor logs, designed to satisfy both *Brady* and any applicable state discovery statute.

### Why NIST AI RMF Keeps Coming Up

Throughout this chapter, NIST AI RMF 1.0 appears at multiple enforcement choke points. A consolidated view:

- Texas TRAIGA § 552.105(e) — substantial compliance with the RMF is an affirmative defense to Attorney General enforcement.
- Texas DIR 1 TAC § 219.24 — NIST AI RMF contract terms required for heightened-scrutiny AI systems.
- Federal OMB M-25-21 and M-25-22 — federal AI acquisition is anchored on the RMF.
- Federal LLM procurement under M-26-04 — vendor Unbiased AI Principles implementation draws on RMF-aligned documentation (model/system/data cards).

Because multiple legal regimes converge on the RMF, governance practices that align with it tend to carry across regulatory changes. Agencies deciding where to anchor their AI policy often consider this convergence.

---

## Consult-Counsel Checklist

This chapter is informational. Before deploying AI in a Texas LE context, take the following questions to your agency's legal counsel, CJIS Systems Officer, and records-management professional. This list is a starting point, not exhaustive.

### Statutory Scope Questions

- [ ] Does our intended AI use case fall within TRAIGA § 552.053 (social scoring) or § 552.054 (biometric/public-image gathering)? If § 552.054, can we document a warrant-based pathway or a § 503.001(e)(3) security/fraud purpose?
- [ ] Is the AI system "heightened-scrutiny" under 1 TAC § 219.21? If so, have we designated an AI Risk Officer and completed the § 219.22 risk assessment?
- [ ] Does our deployment interact with consumers in a way that triggers the § 552.051 disclosure obligation? What does our disclosure language look like at the point of interaction?
- [ ] Are our employees current on the HB 3512 annual AI awareness training certification? Who tracks that?

### Procurement Questions

- [ ] Are we purchasing through DIR Cooperative Contracts (and thus inheriting § 219.24 boilerplate), or through a direct procurement that requires our counsel to draft equivalent terms?
- [ ] Has the vendor attested to substantial NIST AI RMF compliance (for § 552.105(e) safe-harbor purposes)?
- [ ] Has the vendor attested to CJIS 6.0 compliance if CJI will touch the system?
- [ ] Does the vendor's upstream data-acquisition posture (biometric training data) survive CUBI § 503.001 post-TRAIGA scrutiny?

### Federal-Layer Questions

- [ ] Will the AI system touch CJI? If yes, FBI CJIS Security Policy v6.0 secure-acquisition controls apply with no AI exemption.
- [ ] Do any federal grants funding this deployment carry pass-through conditions we need to review (JAG, COPS, HSGP, SLCGP)?
- [ ] Will any officer on a federal task force use this system in federal-capacity work? If so, federal MOU terms may layer on top.
- [ ] Are we purchasing through GSA cooperative purchasing? If so, GSA acquisition rules apply.

### Evidentiary and Records Questions

- [ ] What is our preservation protocol for AI prompts, outputs, and vendor-side logs under Article 39.14 and *Brady*?
- [ ] Does our Local Schedule PS retention framework address AI records? If not, who is updating it?
- [ ] How do we handle PIA requests for AI interaction logs — § 552.108 investigative-records exception, § 552.107 work product, or § 552.111 deliberative process?
- [ ] Do we have written guidance on when AI assistance must be disclosed in analytical products (see [Chapter 11](11-security-considerations.md))?

### Constitutional and Civil-Rights Questions

- [ ] Does our deployment implicate *Carpenter*-style aggregation of publicly available information? What is our warrant threshold?
- [ ] Do we have a policy that treats AI output as investigative lead requiring independent corroboration, not as itself the basis for a stop or arrest?
- [ ] How does AI-assisted targeting interact with our CCP Art. 2.132 racial-profiling policy and Art. 2.134 annual-report analysis?
- [ ] Do we have a complaint process for AI-caused decisions — not just officer decisions?

### Litigation-Risk Questions

- [ ] If the Texas AG sent us a § 552.103 Civil Investigative Demand tomorrow about this AI system, could we produce the documentation in 30 days?
- [ ] If the Dec 11 2025 federal preemption EO triggers discretionary-grant conditionality, are we tracking which of our federal funds flow through state pass-throughs?
- [ ] Have we red-teamed this deployment against the adversarial-testing affirmative defense in § 552.105(e)?

---

## Key Takeaways

1. **AI governance law is a different legal area from CJIS.** CJIS tells you how to protect CJI. AI governance law tells you what you can do with AI — regardless of what data it touches. Both apply at the same time to any deployment that touches CJI.

2. **Federal AI policy reset completely between January and December 2025.** EO 14110 is rescinded. The current in-force stack is EO 14179, EO 14319, the December 11, 2025 preemption EO, and OMB memos M-25-21, M-25-22, and M-26-04. Verify currency before citing any of these.

3. **Federal AI rules reach local agencies indirectly, not directly.** Four levers: grant conditions, data-sharing agreements, task-force MOUs, and cooperative procurement. Most of the binding happens through CJIS Security Policy v6.0, the N-DEx User Agreement, and JTTF MOUs — not through FY25 grant solicitations (which currently have few explicit AI conditions).

4. **In Texas, TRAIGA (Business & Commerce Code Chapter 552) is in force as of January 1, 2026.** Law enforcement agencies are covered as governmental entities. There is no blanket law enforcement carve-out. The § 552.054 "constitutional rights" limiter is the practical operational guardrail.

5. **TRAIGA layers on top of the existing Texas law enforcement statutory stack — it does not replace it.** TCOLE, Code of Criminal Procedure Art. 2.132-2.134 and 39.14, the Public Information Act, CUBI, TLETS, and TX DPS CJIS all still apply.

6. **Build governance around NIST AI RMF 1.0 and the Generative AI Profile.** The § 552.105(e) affirmative defense, the 1 TAC § 219.24 vendor requirements, and federal M-25-21 and M-25-22 all converge on NIST. An agency that anchors there buys forward compatibility.

7. **The compliance surface binds regardless of procurement channel.** Buying AI outside state cooperative contracts does not escape the statutes — it just shifts the compliance drafting burden to the agency's own counsel.

8. **This is a moving target.** The multi-axis compliance surface, the December 2025 federal preemption posture, the DOJ disparate-impact rollback, and pending state-level rulemaking are all in flux. Agencies that engaged legal counsel, the CJIS Systems Officer, and records-management staff *before* procurement have generally had fewer surprises than those that treated compliance review as a post-deployment step.

---

## References

### Primary Federal Sources

- [Executive Order 14179 (January 23, 2025) — Removing Barriers to American Leadership in AI](https://www.federalregister.gov/documents/2025/01/31/2025-02172/removing-barriers-to-american-leadership-in-artificial-intelligence)
- [Executive Order 14319 (July 23, 2025) — Preventing Woke AI in the Federal Government](https://www.presidency.ucsb.edu/documents/executive-order-14319-preventing-woke-ai-the-federal-government)
- [Executive Order of December 11, 2025 — Ensuring a National Policy Framework for AI](https://www.federalregister.gov/documents/2025/12/16/2025-23092/ensuring-a-national-policy-framework-for-artificial-intelligence)
- [OMB M-25-21 — Accelerating Federal Use of AI through Innovation, Governance, and Public Trust](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf)
- [OMB M-25-22 — Driving Efficient Acquisition of Artificial Intelligence in Government](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-22-Driving-Efficient-Acquisition-of-Artificial-Intelligence-in-Government.pdf)
- [OMB M-26-04 — Increasing Public Trust in AI Through Unbiased AI Principles](https://www.whitehouse.gov/wp-content/uploads/2025/12/M-26-04-Increasing-Public-Trust-in-Artificial-Intelligence-Through-Unbiased-AI-Principles-1.pdf)
- [America's AI Action Plan (July 23, 2025)](https://www.whitehouse.gov/wp-content/uploads/2025/07/Americas-AI-Action-Plan.pdf)
- [NIST AI Risk Management Framework 1.0](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST AI 600-1 — Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
- [FBI CJIS Security Policy v6.0 (December 27, 2024)](https://le.fbi.gov/file-repository/cjis_security_policy_v6-0_20241227.pdf)
- [CISA Roadmap for AI](https://www.cisa.gov/resources-tools/resources/roadmap-ai)

### Primary Texas Sources

- [Texas Business & Commerce Code Chapter 552 — AI Protection](https://statutes.capitol.texas.gov/Docs/BC/htm/BC.552.htm)
- [Texas Business & Commerce Code § 503.001 — Capture or Use of Biometric Identifier](https://statutes.capitol.texas.gov/Docs/BC/htm/BC.503.htm)
- [HB 149 Bill History (TLO)](https://capitol.texas.gov/BillLookup/History.aspx?LegSess=89R&Bill=HB149)
- [HB 149 Enrolled Text (PDF)](https://capitol.texas.gov/tlodocs/89R/billtext/pdf/HB00149F.pdf)
- [Senate Committee Analysis — HB 149](https://capitol.texas.gov/tlodocs/89R/analysis/html/HB00149S.htm)
- [Texas SB 1964 Bill Analysis](https://capitol.texas.gov/tlodocs/89R/analysis/html/SB01964I.htm)
- [Texas Administrative Code Title 1 Chapter 219 (DIR AI Rules)](https://www.sos.state.tx.us/texreg/archive/November72025/Proposed%20Rules/1.ADMINISTRATION.html)
- [Texas DIR Technology Legislation](https://dir.texas.gov/technology-legislation)
- [Texas DIR Statewide AI Awareness Training](https://dir.texas.gov/statewide-artificial-intelligence-ai-awareness-training)
- [Texas Code of Criminal Procedure Art. 2.132](https://codes.findlaw.com/tx/code-of-criminal-procedure/crim-ptx-crim-pro-art-2-132/)
- [Texas Code of Criminal Procedure Art. 39.14](https://statutes.capitol.texas.gov/GetStatute.aspx?Code=CR&Value=39.14)
- [Texas Government Code Chapter 552 — Public Information Act](https://statutes.capitol.texas.gov/docs/GV/htm/GV.552.htm)
- [Texas AG — Biometric Identifier Act](https://www.texasattorneygeneral.gov/consumer-protection/file-consumer-complaint/consumer-privacy-rights/biometric-identifier-act)
- [Texas AG — Pieces Technology Settlement (September 2024)](https://www.texasattorneygeneral.gov/news/releases/attorney-general-ken-paxton-reaches-settlement-first-its-kind-healthcare-generative-ai-investigation)
- [EO GA-48 (November 19, 2024)](https://gov.texas.gov/uploads/files/press/EO-GA-48_Hardening_State_Government_FINAL_11-19-2024.pdf)
- [Governor Abbott DeepSeek / RedNote Order](https://gov.texas.gov/news/post/governor-abbott-announces-ban-on-chinese-ai-social-media-apps)

### Case Law Cited

- *Brady v. Maryland*, 373 U.S. 83 (1963)
- *Giglio v. United States*, 405 U.S. 150 (1972)
- *Washington v. Davis*, 426 U.S. 229 (1976)
- *Daubert v. Merrell Dow Pharmaceuticals, Inc.*, 509 U.S. 579 (1993)
- *Carpenter v. United States*, 138 S. Ct. 2206 (2018)

### Related Chapters in This Guide

- [Chapter 9 — CJIS Compliance](09-cjis-compliance.md) — FBI CJIS Security Policy v6.0 compliance framework
- [Chapter 11 — Security Considerations](11-security-considerations.md) — Legal, evidentiary, and policy framework for AI-assisted work
- [Chapter 10 — Limitations and Tradeoffs](10-limitations-tradeoffs.md) — Honest limitations including when not to use local LLMs

---

*This document is part of the [Secure and Affordable In-House AI](../README.md) companion resource. It is an educational reference, not legal advice. Agencies should consult their legal counsel, CJIS Systems Officer, and records-management professionals for guidance specific to their jurisdiction and operational context. Federal AI policy has been in flux; re-verify currency before relying on any specific citation.*
