## Layout

| Path | Holds |
|---|---|
| `.claude-plugin/plugin.json`, `marketplace.json` | the plugin manifest and its one-plugin marketplace |
| `skills/shieldwright/SKILL.md` | the skill |
| `skills/shieldwright/references/` | repo-leak, accounts, device, incidents, family |
| `skills/shieldwright/scripts/sw.py` | the checker, standard library only |
| `tests/test_sw.py` | unit tests |
| `evals/` | skill eval cases; `fixtures/make_leak_repo.py` builds the leak repository at run time |
| `ai-docs/` | handoff, log, plans and research for agents |

## Tests

```sh
python -m pytest
python -m unittest discover -s tests
```

Both ran 13 tests at 0.1.1. `pytest.ini` limits collection to `tests/`, so the eval fixture is not collected. Tests build fake tokens at run time so the repository holds no literal secret, and the `gh` audit is tested against a fake API.

Skill evals are in [evals/evals.json](https://github.com/m4bwav/shieldwright/blob/main/evals/evals.json), results in [TESTS.md](https://github.com/m4bwav/shieldwright/blob/main/TESTS.md). The skill is an evergreen unit: research in RESEARCH.md, lessons in LEARNINGS.md, state in evergreen.json.

## Releasing

The repository has no CI. Run both test commands, bump `version` in `.claude-plugin/plugin.json`, add a CHANGELOG entry, merge, tag `vX.Y.Z` on main and create the GitHub release. Then update this wiki's [Versions and upgrading](Versions-And-Upgrading) page and footer.

## Security reports

See [SECURITY.md](https://github.com/m4bwav/shieldwright/blob/main/SECURITY.md).
