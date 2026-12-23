| Version | Date | Changes |
|---|---|---|
| [0.11.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.11.0) | 2026-12-23 | `oversight` lists the lines of a skill that tell the agent not to ask, stop or report; a finding with an emoji no longer stops a command on a Windows console without UTF-8 |
| [0.10.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.10.0) | 2026-12-23 | `skills` finds Python caches that differ from their source and orders in base64, hex or a letter shift; `agentperms` names allow rules with a way out; the scan says what it did not read |
| [0.9.1](https://github.com/m4bwav/shieldwright/releases/tag/v0.9.1) | 2026-12-22 | `--help` explains every command |
| [0.9.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.9.0) | 2026-12-22 | `skills`: more spellings of known attacks, and `persistence`, `destructive`, `override-instruction` and `look-alike-letters`; reads `.mdc` and `.prompt`; exits 2 on a path that is no folder |
| [0.8.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.8.0) | 2026-12-21 | `repo` and `changed` find the new GitHub App tokens; `device` checks Secure Boot and its 2023 certificates |
| [0.7.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.7.0) | 2026-12-20 | privacy reference: people-search removal, credit freezes, stalking |
| 0.6.0 (no release of its own) | 2026-12-16 | `repo`: a credential behind a front-end prefix such as `VITE_` or `NEXT_PUBLIC_` |
| [0.5.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.5.0) | 2026-12-12 | `skills`: invisible characters and hidden comments in instruction files |
| [0.4.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.4.0) | 2026-12-04 | `changed`: the scan for what is not committed yet |
| [0.3.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.3.0) | 2026-12-03 | `agentperms` |
| [0.2.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.2.0) | 2026-12-03 | `skills` |
| [0.1.2](https://github.com/m4bwav/shieldwright/releases/tag/v0.1.2) | 2026-11-21 | `sw.py gh` exits 1 on findings as documented; alert features off (secret scanning included) and open alerts are marked WARN |
| [0.1.1](https://github.com/m4bwav/shieldwright/releases/tag/v0.1.1) | 2026-11-21 | the generic rule catches keywords inside longer names (`AWS_SECRET_ACCESS_KEY = "..."`); `marketplace.json`; `pytest.ini`; README install commands and wiki link |
| [0.1.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.1.0) | 2026-11-21 | first release: the skill, five reference notes and `sw.py` (repo, gh, device, pwned, incident) |

## Upgrading to 0.11.0

Update as below. Nothing was removed, and no exit code changed.

## Upgrading to 0.10.0

Update as below. Skills and settings files that were clean before can have `HIGH` lines now, so a script that expects exit code 0 from `sw.py skills` or `sw.py agentperms` may get 1. The JSON of `agentperms` has a new field `suggested_ask`; nothing was removed.

## Upgrading to 0.1.2

Update as below. Scripts that run `sw.py gh` and expected exit code 0 will now get 1 when a WARN line appears.

## Upgrading from 0.1.0

Nothing to change. With the plugin installed from a marketplace:

<!-- outputs: skip (commands typed into Claude Code) -->
```text
/plugin marketplace update shieldwright
/plugin update shieldwright@shieldwright
```

Then restart Claude Code. Rescan any repository you scanned with 0.1.0 without gitleaks: the wider generic rule can find secrets it missed (before and after: [Secret scanning](Secret-Scanning#generic-assignment-in-011)). Install with `/plugin marketplace add m4bwav/shieldwright` works from 0.1.1 on.

Full history: [CHANGELOG.md](https://github.com/m4bwav/shieldwright/blob/main/CHANGELOG.md).
