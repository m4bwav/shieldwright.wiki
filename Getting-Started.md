New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. The GitHub CLI, only for `sw.py gh`. Skip if `gh auth status` shows you logged in; otherwise see [Install GitHub CLI](Install-GitHub-CLI).
3. The plugin, as in [Install](#install) below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

In Claude Code:

<!-- outputs: skip (commands typed into Claude Code, no output shown) -->
```text
/plugin marketplace add m4bwav/shieldwright
/plugin install shieldwright@shieldwright
```

The marketplace file arrived in 0.1.1; with 0.1.0, add the repository to a marketplace of your own.

## What it needs

- Python 3.9 or later. `sw.py` uses the standard library only.
- `gh`, logged in, for `sw.py gh`.
- gitleaks, optional. When it is on the PATH, `sw.py repo` uses it instead of the built-in rules (`winget install gitleaks` on Windows).
- Windows for `sw.py device`; on other systems it exits with "device checks are Windows only for now".

## First questions

- "I committed my API key, did I leak it?"
- "Audit my repos' security settings"
- "Is my PC secure?"
- "Was my password breached?"
- "I clicked a phishing link", "my account got hacked", "I lost my phone"
- "Set up 2FA for the family"

## Running sw.py yourself

The script lives in the plugin at `skills/shieldwright/scripts/sw.py`:

```sh
python skills/shieldwright/scripts/sw.py incident
```

```text
incidents: token-in-commit, clicked-link, account-taken-over, lost-phone, ransom-note, sextortion-email
```

Next: [Commands](Commands).
