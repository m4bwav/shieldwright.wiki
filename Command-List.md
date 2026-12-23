<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `sw.py` 0.11.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`repo`](#repo) | secrets in a repository's history, workflow risks, keys behind a client- side prefix |
| [`changed`](#changed) | the same scan for uncommitted changes only |
| [`gh`](#gh) | GitHub security settings of a repository or an owner |
| [`device`](#device) | Windows security settings, read without admin rights |
| [`pwned`](#pwned) | has a password leaked; typed hidden, five hash characters leave this computer |
| [`incident`](#incident) | ordered checklist for an incident |
| [`skills`](#skills) | installed agent skills and plugins that look like malware |
| [`agentperms`](#agentperms) | risky rules in agent permission settings; never writes |
| [`oversight`](#oversight) | skill lines that tell an agent not to ask, stop or report: a list to judge, no verdict |
| [`optout`](#optout) | your list of people-search removals, and which are due for another look |

## repo

Secrets in a repository's history, workflow risks, keys behind a client- side prefix

<details><summary>Usage and options</summary>

```text
usage: sw.py repo [-h] [--json] path

positional arguments:
  path

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## changed

The same scan for uncommitted changes only

<details><summary>Usage and options</summary>

```text
usage: sw.py changed [-h] [--staged] [--json] [path]

positional arguments:
  path

options:
  -h, --help  show this help message and exit
  --staged
  --json
```

</details>

## gh

GitHub security settings of a repository or an owner

<details><summary>Usage and options</summary>

```text
usage: sw.py gh [-h] [--json] [--limit LIMIT] target

positional arguments:
  target

options:
  -h, --help     show this help message and exit
  --json
  --limit LIMIT
```

</details>

## device

Windows security settings, read without admin rights

<details><summary>Usage and options</summary>

```text
usage: sw.py device [-h] [--json]

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## pwned

Has a password leaked; typed hidden, five hash characters leave this computer

<details><summary>Usage and options</summary>

```text
usage: sw.py pwned [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## incident

Ordered checklist for an incident

<details><summary>Usage and options</summary>

```text
usage: sw.py incident [-h] [name]

positional arguments:
  name

options:
  -h, --help  show this help message and exit
```

</details>

## skills

Installed agent skills and plugins that look like malware

<details><summary>Usage and options</summary>

```text
usage: sw.py skills [-h] [--json] [paths ...]

positional arguments:
  paths

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## agentperms

Risky rules in agent permission settings; never writes

<details><summary>Usage and options</summary>

```text
usage: sw.py agentperms [-h] [--json] [files ...]

positional arguments:
  files

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## oversight

Skill lines that tell an agent not to ask, stop or report: a list to judge, no verdict

<details><summary>Usage and options</summary>

```text
usage: sw.py oversight [-h] [--json] [paths ...]

positional arguments:
  paths

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## optout

Your list of people-search removals, and which are due for another look

<details><summary>Usage and options</summary>

```text
usage: sw.py optout [-h] [--add ADD] [--status {removed,pending,escalated}] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --add ADD
  --status {removed,pending,escalated}
```

</details>
