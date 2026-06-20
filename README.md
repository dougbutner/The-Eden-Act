# Legal firm

A starter Hive for a solo lawyer or small-firm legal practice. Six lanes covering the lifecycle of legal work: intake → matter management → drafting → research → billing → compliance.

**Jurisdictional note:** This template assumes Australian practice (AU + state Bar rules). If you're elsewhere, rewrite each agent's `README.md` with your jurisdiction's actual rules, citation style, and trust-account requirements. **Legal advice itself is your job, not the agent's** — the agents help you work faster on the things you decide.

## What's in this template

| Directory | What lives here | Agent role |
|---|---|---|
| `intake/` | Prospective client enquiries, conflict checks, engagement letters, KYC | Intake clerk |
| `matter-management/` | Active matters: status, key dates, parties, files, next actions | Matter manager |
| `drafting/` | Letters, pleadings, contracts, agreements — draft, redline, version | Drafting paralegal |
| `research/` | Statute / case law research, memos, precedent files | Research clerk |
| `billing/` | Time entries, disbursements, invoices, trust account interactions | Billing clerk |
| `compliance/` | CPD, AML/CTF, professional indemnity, trust-account reconciliation, file retention | Compliance officer |

## Tier-based provisioning

- **Tier 1:** all 6 agents auto-start at provision time.
- **Basic:** pick 2. For a solo practice just starting out, `intake/` + `matter-management/` is the most leveraged pair. Add `drafting/` next if your work is contract-heavy; `billing/` next if cash flow is the bottleneck.

## Suggested first steps

1. **`intake/` first** — tell it your practice areas, your conflict-check process, your standard engagement letter wording. This is the front door.
2. **`matter-management/`** — bring across your current active matters with key dates and status. From this point you have institutional memory in one place.
3. **`drafting/`** — drop your standard precedent library here. Each precedent file = one `.md` describing when to use it + the template body + version history.
4. **`research/`** — once you've answered the same question twice, write the memo once and put it here.
5. **`billing/`** — link to your existing PMS / trust account system; the agent stages clean records, doesn't replace your trust accounting software.
6. **`compliance/`** — CPD calendar + PI renewal + trust account monthly reconciliation reminders.

## Critical privacy + ethics

- **Client confidentiality:** anything in this repo is privileged. Don't share the repo. Don't connect external systems to it without considering whether that breaches privilege.
- **No client data in commit history without thought.** Once committed, it's in Git history.
- **Trust money:** the agent does NOT touch the trust account. The agent records reconciliation results that you've already done in your accounting / PMS system.
- **AI-generated content disclosure:** check your Bar / Law Society rules on disclosing AI use. The agents draft; you review, edit, and own the final.
- **Professional rules:** your Bar / Law Society's professional conduct rules trump any agent suggestion. If there's any tension, the rules win.

## Customising

- Add lanes that fit your speciality: `litigation/`, `transactional/`, `family/`, `wills-estates/`, `criminal/`, `migration/`, `commercial/`.
- Rewrite each agent's `README.md` to fit your firm's actual workflow.
- Delete lanes you don't need — a barrister sole practitioner might not need much of a `billing/` agent if their clerk handles it.
