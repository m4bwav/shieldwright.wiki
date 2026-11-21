| Version | Date | Changes |
|---|---|---|
| [0.1.2](https://github.com/m4bwav/shieldwright/releases/tag/v0.1.2) | 2026-11-21 | `sw.py gh` exits 1 on findings as documented; alert features off (secret scanning included) and open alerts are marked WARN |
| [0.1.1](https://github.com/m4bwav/shieldwright/releases/tag/v0.1.1) | 2026-11-21 | the generic rule catches keywords inside longer names (`AWS_SECRET_ACCESS_KEY = "..."`); `marketplace.json`; `pytest.ini`; README install commands and wiki link |
| [0.1.0](https://github.com/m4bwav/shieldwright/releases/tag/v0.1.0) | 2026-11-21 | first release: the skill, five reference notes and `sw.py` (repo, gh, device, pwned, incident) |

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
