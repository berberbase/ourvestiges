# Ourvestiges Operating Model

Use this reference after reading `PRINCIPLES.md`. It explains the decision model; do not force every user into every layer.

## The two recovery modes

| Mode | Best for | First path | Minimum proof |
| --- | --- | --- | --- |
| Fast local handover | Changing account, keeping the same computer | Local Recovery Guide and P0 project | New account can continue a P0 task |
| Independent recovery | Lost, damaged, or replaced computer | Independent recovery entrance plus encrypted/off-device copy | P0 project restored without original computer |

Users may choose either mode or both. Recommend both when P0 work would be costly to recreate.

## Priority and frequency

Ask what amount of lost recent work is acceptable, then select cadence per asset.

| Priority | Meaning | Typical cadence choices |
| --- | --- | --- |
| P0 | Cannot work without it | hourly, daily, or after every meaningful change |
| P1 | Needed soon | daily, weekly, or after major changes |
| P2 | Useful history | weekly, monthly, or manual archive |

Frequency does not prove recoverability. The first recovery drill is mandatory; ongoing checks remain user-controlled.

## Three-layer separation

1. **Recovery Guide** is readable and low sensitivity. It tells a newcomer where to start and what to verify.
2. **Encrypted Vault** contains only data chosen by the user that needs greater protection. Encrypt before remote storage.
3. **Project Backups** stay close to the systems that own them: repositories, document stores, databases, or export systems.

Never place all three in one plaintext folder or rely on one cloud account as the only way back.

## Recovery entrance choices

The user must choose one or more paths independent of their daily account:

- a separate recovery account;
- a trusted co-custodian;
- a password manager entry that identifies recovery-material locations;
- encrypted removable media or another offline location; or
- a deliberate combination.

Record the *location, owner, and access procedure*. Never record the actual passphrase, recovery code, token, or private key in the Recovery Guide.

## What to call verified

Use these labels exactly:

- **Local copy created**: the original computer has a copy.
- **Encrypted remote copy created**: a protected copy was placed off-device.
- **Remote copy verified**: the remote copy is accessible and its integrity was checked.
- **Recovery drill passed**: the selected P0 result was achieved under the chosen recovery mode.

Do not present an earlier label as a later one.
