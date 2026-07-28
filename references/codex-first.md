# Codex-first guidance

Use this reference only when the user works primarily with Codex. Keep the recovery design portable: custom skills, project rules, handoff notes, and selected conversation history may be valuable, but no current Codex account is allowed to become the only path back.

## Discovery before copying

1. Ask the user to confirm where their Codex home and local skills live. Respect a configured `CODEX_HOME` if one exists; otherwise verify the application's current location rather than guessing.
2. Ask which Codex materials matter: custom skills, project instructions, memory, handoff notes, configuration, or selected conversations.
3. Make a file-by-file inclusion list before copying. Do not copy a whole home directory just because it is convenient.

## Typical inclusion and exclusion rules

Potentially useful, subject to user selection:

- custom skills and their templates;
- project instructions and durable memory cards;
- handoff documents and project-specific recovery notes;
- configuration only after inspecting it for secrets; and
- selected conversation records, encrypted before remote storage.

Do not copy to public Git or expose in chat:

- authentication files, access tokens, cookies, OAuth material, or browser profiles;
- private keys, recovery codes, passwords, or password-manager exports;
- decrypted vault contents; and
- raw databases, logs, or state files unless the user has assessed their privacy and recovery value.

## Fast Codex handover drill

For a same-computer account change, use a separate profile or the new account only after the guide is ready. Confirm that the new account can find the P0 project instructions and chosen skills, then complete a small real task. Record only the result and next action.

For a new-computer drill, restore to a separate test location or clean profile. Confirm that the instructions, selected skills, and P0 project are usable without opening the old Codex account.
