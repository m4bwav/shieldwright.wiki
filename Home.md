shieldwright is an agent plugin for defensive security at home: one person and their family. Ask Claude in plain words ("I committed my API key, did I leak it?", "is my PC secure?") and the `shieldwright` skill picks the route, runs its read-only checker `sw.py` and walks you through the fix.

Current version: 0.1.2 ([Versions and upgrading](Versions-And-Upgrading)).

It checks only what you own and refuses attack tooling. It never runs history rewrites, force-pushes or revocations itself: it prints those commands for you to run.

## What it covers

| Area | How |
|---|---|
| Secrets leaked in git history | `sw.py repo PATH`, masked output, gitleaks when installed |
| GitHub security settings | `sw.py gh OWNER/REPO` or `sw.py gh OWNER` |
| A Windows PC | `sw.py device` |
| Was this password breached? | `sw.py pwned`, only 5 hex characters of the SHA-1 leave the machine |
| "I think I got hacked" | `sw.py incident NAME`, six ordered playbooks |
| Accounts, 2FA, the family | the skill's reference notes |

## Pages

- [Getting started](Getting-Started): install and the first questions to ask
- [Commands](Commands): the `sw.py` commands in use, with output and exit codes
- [Command list](Command-List): every command of `sw.py` 0.10.0 with its options, from the tool's own help.
- [Secret scanning](Secret-Scanning): the built-in rules, masking, gitleaks, workflow checks
- [Incident playbooks](Incident-Playbooks): the six checklists in full
- [How the skill works](How-The-Skill-Works): hard rules, routes and reference notes
- [FAQ](FAQ)
- [Versions and upgrading](Versions-And-Upgrading)
- [Development](Development): tests, evals, releasing
