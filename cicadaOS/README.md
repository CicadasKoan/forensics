# Cicada OS — Forensic Analysis

Notes, integrity checks, and ongoing investigation logs for the 2013 Cicada 3301 bootable Linux image.

## Scope & Status

- **Target:** Cicada OS image & associated puzzle artifacts (e.g., `761.mp3`, `DATA/560.*`)
- **Status:** In progress
- **Authenticity check:** Verify any related statements against the Cicada 3301 PGP public key (`7A35090F`) before treating claims as canonical

## Planned Layout

```text
cicada-os/
├── README.md        # Overview, hashes, & methodology notes
├── notes.md         # Findings, mount/extraction log, & open questions
└── scripts/         # Helper scripts for parsing or hashing
```

## Artifacts & Hashes

| Artifact | SHA-256 | Notes |
| :--- | :--- | :--- |
| `cicada-os.iso` *(or image name)* | *(add hash)* | Record exact source archive & date |
| `761.mp3` | *(add hash)* | Audio/stego triage notes in `notes.md` |

## Safety & Hygiene

- Analyze inside an isolated, offline VM with snapshots enabled.
- Keep raw ISO/disk images out of Git unless explicitly cleared; commit hashes and reproducible scripts instead.
- Do not confuse the 2013 puzzle OS with unrelated 2024 ransomware reporting that shares the name.

---

<sub>If you find any errors or have suggestions, please open an issue or let me know.</sub>
