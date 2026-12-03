# claude1

This repository has the [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) skill bundle (v2.1.0, upstream commit `6694300`) installed at project level. Claude Code loads it automatically in any session opened on this repo, in the cloud or locally.

## What's installed

| Path | Contents |
|---|---|
| `.claude/skills/` | 85 skills (58 `hunt-*` vulnerability classes, recon/OSINT, red-team chains, triage, reporting). They load automatically when a prompt matches their topic. |
| `.claude/commands/` | 16 slash commands: `/hunt`, `/recon`, `/scope`, `/triage`, `/validate`, `/report`, `/chain`, `/autopilot`, `/surface`, `/diff`, `/intel`, `/pickup`, `/remember`, `/memory-gc`, `/token-scan`, `/web3-audit` |
| `.claude/scripts/hunt.sh` | The `hunt <target>` engagement scaffolder. Enable it with `source .claude/scripts/hunt.sh`. |
| `third_party/claude-bughunter/` | Upstream licenses and notice |

## Quick check

Start a new session on this repo, then try:

- `I have reflected user input rendered into the page HTML, testing for XSS. What payloads should I try?` should trigger the `hunt-xss` skill.
- `/triage` followed by a description of a finding should run the 7-Question Gate.

## Not included

- The `cbh` CLI and the `engine/` Python modules, which `/scope`, `/diff`, `/surface` and `/memory-gc` call. Install them with `pipx install claude-bughunter`, or clone the upstream repo and run `python3 scripts/cbh.py` / `python3 engine/scope.py` from it. Without them, those four commands can't run their deterministic checks. The skills and the other commands work without them.
- The optional HackerOne and Burp MCP servers. See upstream `INSTALL.md`.

## Updating

```bash
git clone --depth 1 https://github.com/elementalsouls/Claude-BugHunter /tmp/cbh
rsync -a --delete /tmp/cbh/skills/ .claude/skills/
rsync -a --delete /tmp/cbh/commands/ .claude/commands/
cp /tmp/cbh/scripts/hunt.sh .claude/scripts/hunt.sh
```

## Use responsibly

Only test assets you are authorized to test: in-scope bug-bounty targets, signed engagements, your own infrastructure, or practice labs. Run `/scope` before touching any host.

## Credits

Claude-BugHunter is by Sachin Sharma ([elementalsouls](https://github.com/elementalsouls)). Code is MIT-licensed and skill/documentation content is CC BY 4.0. See `third_party/claude-bughunter/`.
