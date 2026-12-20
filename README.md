# AI rules test module

A worked example for the guidance on building standard Vassal modules with AI
(https://github.com/RiverWanderer-Vassal/vassal-base/tree/main/docs/ai-rules). A tiny module with original
art drawn by script: one map, two units, a pre-defined setup and Help > Report an issue. Not a game and not
for players.

What to look at:
- `AGENTS.md`, `docs/`, `tools/`, `.github/`: the guidance's files, copied in as its README says.
- Pull requests: one that passes the checks, one with planted faults that fails them, and one that edits the
  pre-defined setup as text (`setups/`), so the change is a readable diff.
- Releases: a test release built by the release workflow. Issues: a labelled report, and the weekly
  "Reports to review" list collected from the Vassal forum and trackers.
