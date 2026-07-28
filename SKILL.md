---
name: ourvestiges
description: Guide a person through creating, reviewing, or taking over a safe continuity and recovery plan for AI-assisted work. Use when a user is changing accounts, handing work to another person, backing up projects, skills, AI rules, conversations, configurations, or data, recovering from a lost computer, or asking for a recovery drill. Prioritize an easy, secure handover on macOS or Windows; keep the core workflow provider-neutral and use Codex-first guidance when relevant.
---

# Ourvestiges

Read [PRINCIPLES.md](PRINCIPLES.md) before acting. Read [references/operating-model.md](references/operating-model.md) before designing a plan. For Codex-specific work, also read [references/codex-first.md](references/codex-first.md).

Ourvestiges is a guided continuity skill, not a backup service. Its outcome is that a trusted person can safely resume useful work after an account switch, a new computer, or a disruption.

## Interaction contract

Start in the user's language. Offer **Simple mode** by default and **Detailed mode** as an option.

In Simple mode, use plain language, ask one decision at a time, and at every non-safety choice present:

1. a recommended simple option;
2. an option to see more detail; and
3. an option to defer the decision with its risk stated clearly.

Do not require terminal, Git, encryption, or cloud knowledge to understand a choice. Do not silently choose a cloud service, create a scheduled task, upload data, delete data, overwrite data, expose a secret, or enable automation. Explain the proposed action and obtain explicit confirmation immediately before it.

## Guided workflow

### 1. Define the recovery target

Ask what the user wants to survive. Offer these selectable scenarios:

- Switch to a new account while keeping the current computer.
- Take over on a new computer because the current computer is unavailable.
- Recover after accidental deletion, overwrite, or sync damage.
- Continue after a GitHub or other cloud account is unavailable.
- Hand work to a trusted person.

Let the user select one or more, then name the desired P0 result in one sentence. Do not assume a full disaster-recovery setup when the user only needs a same-device handover, but show the extra protection available.

### 2. Choose assets and priority

Use [assets/ASSET-INVENTORY.template.md](assets/ASSET-INVENTORY.template.md). Let the user choose only the asset groups they need:

- Project code and repositories
- Custom skills, scripts, templates, and automations
- Work rules, memory, preferences, and project notes
- Conversations, handoff records, and decision history
- Configuration and environment instructions
- Business data, documents, and database snapshots
- Account/service map, recovery instructions, licenses, and subscriptions

Mark each selected group P0, P1, or P2. Explain priority as: P0 = cannot work without it, P1 = important soon, P2 = useful history. Ask how much recent work each group may lose: hourly, daily, weekly, or only after major changes.

### 3. Build the three-layer recovery design

Use the following separation unless the user explicitly chooses a simpler subset:

- **Recovery Guide**: low-sensitivity map of assets, priority, recovery sequence, contacts, and last verified status.
- **Encrypted Vault**: sensitive conversations, configuration, documents, or archives. Encrypt before any remote copy.
- **Project Backups**: repositories and data backups kept in their own systems instead of mixed into the vault.

Require the user to choose at least one recovery entrance independent of their everyday account: a separate recovery account, a trusted co-custodian, a password manager or encrypted removable media, or a combination. Record locations and owners, never passwords, keys, recovery codes, tokens, or private URLs that reveal confidential information.

### 4. Make a handover kit

Create the kit in a user-chosen private local folder. Copy and fill only the templates the user chose:

- [assets/START-HERE.template.md](assets/START-HERE.template.md)
- [assets/ASSET-INVENTORY.template.md](assets/ASSET-INVENTORY.template.md)
- [assets/RECOVERY-GUIDE.template.md](assets/RECOVERY-GUIDE.template.md)
- [assets/RECOVERY-CHECK.template.md](assets/RECOVERY-CHECK.template.md)

Keep the guide readable by a non-technical person. It must start with the fastest safe path for the selected recovery mode, state what the person needs, and label every missing item as `NEEDS ACTION`.

### 5. Plan implementation without blind automation

Show the user a short plan first. Distinguish clearly among:

- local copy created;
- encrypted remote copy created;
- remote copy independently verified; and
- recovery drill passed.

Only after approval, help implement the chosen backup method and cadence. Before configuring automation, offer a safe dry run. For P0, recommend at least a local-first path and an independent recovery path; let the user choose the frequency and cost/effort trade-off.

Never place plaintext secrets, authentication files, browser cookies, private keys, recovery codes, payment data, or unencrypted sensitive archives in Git. A private repository is not a substitute for encryption or an independent recovery entrance.

### 6. Require a recovery drill

Initial recovery testing is mandatory. Run the smallest meaningful drill for the selected mode:

- **Same-device handover**: open the guide from the local backup, access a P0 project, and confirm the new account can continue work without the old account.
- **New-device recovery**: use a clean profile or separate location to restore one P0 project from the recovery materials without relying on the original computer.
- **Cloud-loss recovery**: confirm the guide and P0 materials can be reached without the everyday cloud account.

Record only status, date, scope, and next action in the recovery check; do not paste sensitive output. Offer a review cadence (hourly, daily, weekly, monthly, quarterly, or after major changes) and let the user choose. Never create reminders or scheduled jobs without explicit approval.

## Safety checks before completion

Do not claim the plan is ready until all applicable checks pass:

- A non-technical person can identify the first recovery step.
- Every P0 item has an owner, a location, a cadence, and a recovery method.
- At least one recovery entrance is independent of the everyday account.
- No secret value, token, or key appears in the guide, templates, public Git, or chat output.
- The selected recovery drill has passed, or the remaining gap is prominently marked.

Finish with a compact status table: verified, planned, deferred, and blocked. State the next simplest safe action.
