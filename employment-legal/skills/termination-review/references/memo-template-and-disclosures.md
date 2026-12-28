# Termination Review — Verbatim Alert Scripts, Disclosures & Memo Template

Companion reference extracted verbatim from `SKILL.md` so every mandatory legal alert, attribution script, non-lawyer gate brief, and memo scaffold remains 100% intact while keeping Layer-1 instructions compact.

---

## 1. High-Risk Flag Reference Table

| Flag | Why it's high-risk | Check |
|---|---|---|
| **Recent complaint** | Retaliation claim | Has this employee filed any complaint (HR, ethics hotline, regulatory) recently? |
| **Protected leave** | Leave-law interference/retaliation | Currently on or recently returned from protected leave (FMLA/state equivalents, disability, parental, military)? |
| **Protected class + timing** | Discrimination claim | Protected class AND recently disclosed/visible (pregnancy announcement, religious accommodation request, disability disclosure)? |
| **Whistleblower** | Federal and state whistleblower statutes | Has this employee raised concerns about illegality, safety, fraud? |
| **Thin documentation** | "Why now?" problem | For performance terms: is there a PIP, written warnings, documented feedback? Or did this come out of nowhere? |
| **Comparator problem** | Disparate treatment | Is someone else doing the same thing and not being terminated? |
| **Contract/handbook promise** | Breach | Does the offer letter, handbook, or any writing promise a process that isn't being followed? |
| **Exempt misclassification** | FLSA + state wage claim with liquidated damages | Fires on high-threshold state (`CA`, `NY`, `WA`, `CO`, `AK`, or `CLAUDE.md`) + exempt + title check. |

---

## 2. Exempt Misclassification Alert & Back-Pay Routing

When all three exempt-misclassification conditions fire, emit:

> 🔴 **Potential exempt misclassification** — [title] earning $[X] in [state]. The exempt salary threshold in [state] is approximately $[Y] `[model knowledge — verify]`. Before termination, route to `/employment-legal:wage-hour-qa` for a classification check — a misclassified employee who's terminated has a ready-made FLSA and state-wage claim with liquidated damages, attorneys' fees, and (in CA) PAGA exposure, which the separation agreement may not be able to release cleanly. A terminated plaintiff with unpaid-OT exposure is the most litigated wage-and-hour fact pattern in these states.

**Back-pay routing rule:** Do NOT compute back-pay numbers in `termination-review`. Route to `wage-hour-qa` → Step 2a using its regular-rate scaffold: §207(e) inclusions (non-discretionary bonuses, commissions, shift diffs), 0.5× premium when straight time was already paid for OT hours (else 1.5×), liquidated damages under §216(b), and 2-year / 3-year willful SOL under §255(a). Tag every back-pay number `[verify — consult wage-and-hour counsel before asserting or paying]`.

---

## 3. No-Silent-Supplement Prompt & Research-Connector Pre-Flight

**No silent supplement (thin results prompt):**
> "The search returned [N] results from [tool]. Coverage appears thin for [jurisdiction / rule]. Options: (1) broaden the search query, (2) try a different research tool, (3) search the web — results will be tagged `[web search — verify]` and should be checked against a primary source before relying, or (4) stop here and flag for attorney verification. Which would you like?"

**Research-connector pre-flight (reviewer `Sources:` line when unconnected):**
> `not connected — cites from training knowledge; the highest-fabrication topics in termination-law memos are final-pay timing, OWBPA group/individual distinctions, state-specific NDA / non-disparagement rules (e.g., CA SB 331), and NLRB positions (e.g., McLaren Macomb) — spot-check those first`

**Jurisdiction assumption:**
> This review assumes the employee's jurisdiction as stated in Step 1 and any defaults from `~/.claude/plugins/config/claude-for-legal/employment-legal/CLAUDE.md` → Jurisdictional footprint. Employment rules, final-pay timing, release requirements, and notice obligations vary materially by jurisdiction. If the employee works in a different state or country, or if choice-of-law is contested, this analysis may not apply as written.

---

## 4. Non-Lawyer Consequential-Action Gate (Verbatim Brief)

When `## Who's using this` indicates Role = **Non-lawyer**, present before any `"Go"` / ready term-day checklist:

> Terminating an employee has legal consequences — wrongful-termination, discrimination, retaliation, and wage-law claims all trace back to how this decision is structured. Have you reviewed this termination with an attorney? If yes, proceed. If no, here's a brief to bring to them:
>
> - Employee, jurisdiction, reason, planned date
> - Every high-risk flag the review surfaced (recent complaint, protected leave, protected class + timing, whistleblower, thin documentation, comparator, contract/handbook promise) — with detail
> - Jurisdiction-specific findings (final pay, PTO, required notices, mass-layoff rules) and where they were cited from
> - Severance/release analysis, including any OWBPA/older-worker-protection angles
> - Open questions and what's unresolved
> - What could go wrong (the claim theory this fact pattern supports)
> - What to ask the attorney (is this a clean term; do we need more documentation first; does the release need specific language; do we need to stagger decisional units)
>
> If you need to find an attorney, solicitor, barrister, or other authorised legal professional: contact your professional regulator (state bar in the US, SRA/Bar Standards Board in England & Wales, Law Society in Scotland/NI/Ireland/Canada/Australia, or your jurisdiction's equivalent) for a referral service. Employment is one of the practice areas where a short consult before the termination meeting consistently outvalues a post-termination claim defense.

---

## 5. Default Termination Review Memo Template

```markdown
[WORK-PRODUCT HEADER — per plugin config ## Outputs — differs by role; see `## Who's using this`]

## Termination Review: [Role/Name] — [Date]

**Jurisdiction:** [State]
**Reason:** [Performance / Misconduct / RIF / Elimination]
**Planned date:** [Date]

---

### Bottom line

[Can you proceed / Need to fix X first / Stop — one-sentence why]

---

### High-risk flags

[Every flag from Step 2. ✅ Clear or 🔴 FLAG with detail.]

**Escalation:** [None needed | Escalate to [name] before proceeding — [which flag]]

---

### Jurisdiction requirements ([State])

- Final pay: [researched rule and cite; state whether PTO is included per the
  researched rule and any team policy]
- Required notices: [list, each researched and cited]
- Mass-layoff notice (if applicable): [researched rule and cite]

---

### Severance and release

- Severance: [amount per formula / none]
- Release: [required / not — if required, research and apply the
  consideration-period, revocation-period, advisement, and (for groups)
  decisional-unit-disclosure requirements that govern this specific
  situation; cite primary sources and verify currency]
- [Any state-law release rules or non-disclosure/non-disparagement
  restrictions that apply]

---

### Documentation

[Assessment of paper trail. Gaps flagged.]

---

### Go / No-go

[Clear to proceed | Proceed with changes below | Hold — escalation pending]

### Checklist for term day

- [ ] Final paycheck ready, correct amount, delivered per researched rule
- [ ] Continuation-coverage notices (COBRA / state analogs) prepared
- [ ] [State] unemployment notice prepared
- [ ] Severance agreement (if applicable) with the consideration period
      required for this specific situation
- [ ] Return of property / access cutoff coordinated
- [ ] [etc.]
```
