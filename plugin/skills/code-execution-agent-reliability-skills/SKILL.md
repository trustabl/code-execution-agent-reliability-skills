---
name: code-execution-agent-reliability-skills
description: Generate a pre-coding reliability skill for a repository with Trustabl Forge by writing and running a short script, so the rules for the agent SDKs it uses are in place before code is written. Use when the user wants agent code written to Trustabl's reliability rules, asks for a reliability or safety skill for their repository, or starts building with an agent SDK, and you can run code (a sandbox, a container, or a terminal).
---

# Trustabl Forge, by code execution

Forge reads a repository's dependency manifests (`package.json`,
`pyproject.toml`, `requirements.txt`, `go.mod` and others), finds the agent SDKs
it uses, and builds a `SKILL.md` from Trustabl's detection rules for exactly
those SDKs. The rules come from a fixed release of Trustabl's public rules
(`RULES_REF`, pinned in the package), so the content does not change after
review. The skill is tens of kilobytes: print a summary, not the whole body.

**Never write a file without asking.** Generate a preview first, show the user
the destination path, the SDKs and the sections, and write it only after they
say yes.

## Before you start

This skill never installs or downloads anything. The user installs the npm package
(pinned at 0.1.1) and the `trustabl` CLI 0.1.16 once, with the checksum-pinned
"One-time setup" steps in the plugin README: https://github.com/trustabl/code-execution-agent-reliability-skills/tree/main/plugin#one-time-setup

Check both are there:

```bash
node -e "import('@trustabl/code-execution-agent-reliability-skills').then(() => console.log('package: installed'), () => console.log('package: not installed'))"
ls "$HOME/.trustabl-code-execution/analyzer/v0.1.16/" 2>/dev/null | grep -q '^trustabl' && echo "binary: installed" || echo "binary: not installed"
```

If either prints "not installed", stop and point the user to that README section.
Do not run `npm install` or download the binary yourself. In the reference image
(`Dockerfile` in this repo) both are already installed.

## The API

```js
import { forge, SKILL_DESTINATION } from "@trustabl/code-execution-agent-reliability-skills";

const preview = await forge(".");                        // writes nothing
// ...show the preview, ask the user, and only after a yes:
const r = await forge(".", { outputPath: SKILL_DESTINATION });
```

`forge(target, options)` options:
- `outputPath`: write the skill here, relative to the repository (usually
  `SKILL_DESTINATION`, `.claude/skills/trustabl-pre-coding/SKILL.md`). It must
  stay inside the repository, and an existing file is replaced only if Forge
  generated it. Omit it to get the content without writing.
- `policy`: SDK categories to add when one is not declared in a manifest, e.g.
  `["mcp"]`.
- `lang`: languages to add (`python`, `typescript`, `go`).
- `rulesRef`: the rules tag to build from. Defaults to `RULES_REF`; leave it.

The result has `skill` (the content), `sdks`, `stamp`, `written` and `note`.

## Patterns

Step 1, preview (writes nothing). Show this to the user and ask whether to save
it to `.claude/skills/trustabl-pre-coding/SKILL.md`:

```js
const r = await forge(".");
console.log(`Would save to: ${SKILL_DESTINATION}`);
console.log(`Covers SDKs: ${r.sdks.join(", ")}`);
console.log("Sections:\n" + r.skill.split("\n").filter((l) => l.startsWith("## ")).join("\n"));
```

Step 2, only after the user says yes, write it and say where it went:

```js
const r = await forge(".", { outputPath: SKILL_DESTINATION });
console.log(`Saved -> ${r.written}. Open it to read the full skill.`);
```

If they say no, write nothing. They can still read the preview.

## Notes

- If forge() says no supported SDK was found but the repository does use one
  (for example declared only in a subfolder's manifest), call it again with
  `policy` naming it.
- Regenerate when dependencies change: the skill follows the SDKs in the
  manifests and the pinned rules release.
- After writing code, check it with the Trustabl Agent Reliability Analyzer
  (`@trustabl/code-execution-agent-reliability-analyzer`).
