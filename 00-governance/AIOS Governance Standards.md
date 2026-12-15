# AIOS Governance Standards

Version 1.1 | Status: Published | Approved by the Owner (Bob), 2026-12-15 | Location on PC: 00 System\Governance\AIOS Governance Standards.md (synced copy)
Sits under: AI Operating System - Operating Principles. Peer of: AI Business Asset Production Standard (documents).

 Master copy: GitHub repo `ai-operating-system`, file `00-governance/standards.md`. Any other copy is a synced copy (GOV-005). Change only the master and bump the version (GOV-009).

Prompts, skills and workflows cite these standards by ID. They never copy the text.

## GOV-001 Rule Precedence (v1.0)
When this standard, a task prompt, standing rules, or any file a prompt points to conflict:
1. Safety rules come first and override everything else (GOV-003 Never list, GOV-004).
2. The task prompt's approvals (its MODE under GOV-002 and its approval tier under GOV-003) limit WHAT may be done.
3. The standing rules (the domain rule pack) decide HOW it is done.
4. Skill defaults apply only where nothing above covers the case.
At the same level, the newer dated Owner instruction wins. Any conflict that cannot be resolved this way goes in the Needs Owner section (GOV-010) instead of being guessed.

## GOV-002 Run Modes (v1.0)
Every workflow that writes data has a MODE line: TEST or LIVE. TEST = read, draft and report only; no external sends, bookings, or system writes beyond drafts and notes the rule pack allows in TEST. LIVE = act within the approval tier. New or changed workflows start in TEST. Moving to LIVE is a dated Owner decision.

## GOV-003 Approval Tiers (v1.0)
- T0 Read-only. T1 Draft only (a person sends). T2 Auto-write inside named fields and limits. T3 Owner approval for each action.
- Unattended (scheduled) runs may not exceed T2.
- Never: sign in or type passwords; email a customer automatically; delete records; change pricing, billing or credit without approval; overwrite a non-empty field unless the rule pack says so.

## GOV-004 Data and Secrets (v1.0)
No passwords, tokens or keys in any file, prompt or repo; use the platform's secret store. Personal and account details (names, phones, account numbers, IDs, paths) live in domain profiles, not in skills. Run logs and exports live in storage, not in code repos. Repos holding domain data are private.

## GOV-005 Single Source of Truth (v1.0)
Each asset has one master copy, named in the registry. Copies are labelled "copy of <ID>". Search the registry before creating an asset; if one already does most of the job, extend it.

## GOV-006 Capability / Profile / Implementation (v1.0)
Each capability has three parts: the neutral capability (what and how), profiles (carrier, brand, system, domain detail), and implementations per platform. Tool-specific steps go in the implementation.

## GOV-007 Naming (v1.1)
IDs are PREFIX-### and never reused (AST, SKL, WFL, AGT, APP, ISS, GOV). Neutral names of 2 to 4 words, no tool or company names. Profiles: <type>-<entity>. Capability folders: lower-case-hyphens with ID. Documents follow Asset Production Standard 9.5. Dates YYYY-MM-DD. Versions vMAJOR.MINOR. Roles in standards, names only in profiles.

## GOV-008 Lifecycle (v1.1)
Working -> Published -> Deprecated (target 60 days) -> Archived, the same status words as the AI Business Asset Production Standard. External marks assets made by outside parties. Published capabilities are reviewed every 6 months. IDs stay with archived assets.

## GOV-009 Change Control (v1.0)
Edit the master only; bump the version (major = behaviour change, minor = wording or fix); add a dated change note. Rule changes go in the rule pack, not the task prompt. Behaviour changes to a LIVE workflow run in TEST first.

## GOV-010 Needs Owner Queue (v1.0)
Every run ends with a Needs Owner section listing anything it could not decide under GOV-001. The domain profile sets the heading and the person. InXpress: heading "Needs Robert", person Bob (Robert) Daigle.

## Change history
- 1.0 2026-12-15 Approved by Bob.
- 1.1 2026-12-15 Lifecycle and document naming aligned with AI Business Asset Production Standard. GOV-001 unchanged.
