# Gantry

An engineering harness for Claude Code: lanes, gates, reviewers, and an audit
trail. This repository is a Claude Code plugin marketplace:

```text
.claude-plugin/marketplace.json   the catalog (marketplace name: gantry-tools)
plugins/gantry/                   the plugin: what users install
docs/                             PRD, principles, ADRs, gates, rollout guides
examples/brightwater/             a worked example of requiring Gantry in an organization
tests/hooks/                      pytest suite for the hooks
tests/reviewers/                  reviewer test sets (run with claude -p)
ci/gantry_check.py                paper-trail check for project CI
```

Releases are `v<version>` tags; see `CHANGELOG.md`.

## Install

```text
/plugin marketplace add dburn-sys/gantry
/plugin install gantry@gantry-tools
```

## Develop

```text
python -m pytest tests/hooks -q
claude --plugin-dir plugins/gantry
```

The plugin's own README (`plugins/gantry/README.md`) covers requirements and use.

## License

MIT. See `LICENSE`.
