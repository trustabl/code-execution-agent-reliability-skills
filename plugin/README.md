# code-execution-agent-reliability-skills

Trustabl Forge, by code execution. This plugin gives your coding agent one skill:
it uses the npm package [`@trustabl/code-execution-agent-reliability-skills`](https://www.npmjs.com/package/@trustabl/code-execution-agent-reliability-skills)
(installed once, see One-time setup),
writes a short script against it, runs it, and reports only what you asked for.
The full result stays on your machine instead of filling the conversation.

It is a separate plugin from Trustabl's MCP-server plugins and sits alongside them.

## What it does on your machine

- **Installs and downloads nothing by itself.** You install the package and the pinned binary once with the One-time setup below; the skill only checks they are there.
- **Rules come from a pinned release** of [trustabl/agent-reliability-rules](https://github.com/trustabl/agent-reliability-rules) (tag v0.10.0, fixed in the package), so the generated skill does not change after review.
- **It writes one file only after you say yes**: the skill shows a preview first. The file goes inside your repository (`.claude/skills/trustabl-pre-coding/SKILL.md`), and Forge only ever replaces a file it generated itself.
- **Everything runs locally.** No account, no API key, no source code upload, and no model in the analysis.

The plugin ships no scripts, hooks or MCP servers: only the skill (Markdown) and a logo.

## One-time setup

The plugin itself never installs, downloads or runs anything it did not ship with. Before the first use, run this once
in a terminal (Git Bash on Windows), in the project or sandbox where the agent will run its scripts. It does two things:

1. Installs the npm package [`@trustabl/code-execution-agent-reliability-skills`](https://www.npmjs.com/package/@trustabl/code-execution-agent-reliability-skills) at the pinned version 0.1.1, from the
   npm registry (npmjs.com).
2. Downloads the `trustabl` CLI 0.1.16 from [github.com/trustabl/agent-reliability-analyzer](https://github.com/trustabl/agent-reliability-analyzer/releases/tag/v0.1.16),
   checks it against the SHA-256 pinned below (a mismatch installs nothing) and puts it in
   `~/.trustabl-code-execution/analyzer/v0.1.16/`, where the package looks for it. With the binary there, the
   package downloads nothing.

It needs Node 20+, `npm`, `curl`, `tar` or `unzip`, and `sha256sum` or `shasum`.

```bash
npm install @trustabl/code-execution-agent-reliability-skills@0.1.1
V=0.1.16; D="$HOME/.trustabl-code-execution/analyzer/v$V"
case "$(uname -s)" in MINGW*|MSYS*|CYGWIN*) OS=windows; EXT=zip ;; Darwin) OS=darwin; EXT=tar.gz ;; *) OS=linux; EXT=tar.gz ;; esac
case "$(uname -m)" in arm64|aarch64) ARCH=arm64 ;; *) ARCH=amd64 ;; esac; [ "$OS" = windows ] && ARCH=amd64
case "${OS}_${ARCH}" in
  linux_amd64) SHA=f100dd670c83a051d1bf690b18b40e60332ca81d66e935197f5e861e8f8dd614 ;;
  linux_arm64) SHA=f4dfe28b89b6eeaa3bb6c3b7696277a2264e3c4f356bb6da420f9a569ecdc4e1 ;;
  darwin_amd64) SHA=391b37def6990cb5f423d63177375689cf73fe380d4f492e440b8e8be2aa508c ;;
  darwin_arm64) SHA=a88579d2b3c2a5b9e6057ec738ada3e1c696edb7f58ff4805737aceff01e11a6 ;;
  windows_amd64) SHA=c12974f08bf7ffeed11b50a2024244fda15052dcdc05df3214edcde010776b15 ;;
  *) SHA= ;;
esac
A="trustabl_${V}_${OS}_${ARCH}.$EXT"; T="$(mktemp -d)"
SUM=sha256sum; command -v sha256sum >/dev/null || SUM="shasum -a 256"
if [ -n "$SHA" ] && curl -fsSL "https://github.com/trustabl/agent-reliability-analyzer/releases/download/v$V/$A" -o "$T/$A" &&
   (cd "$T" && echo "$SHA  $A" | $SUM -c -) && mkdir -p "$D" &&
   if [ "$EXT" = zip ]; then unzip -oq "$T/$A" -d "$D"; else tar -xzf "$T/$A" -C "$D"; fi; then
  echo "Installed trustabl $V in $D"
else
  echo "Setup failed: the binary was not installed"
fi
rm -rf "$T"
```

To update later, run the setup block from a newer version of this README. In the reference image (`Dockerfile` in the
repository) both are already installed.

## Requirements

Node 20 or later. The One-time setup needs network access to npmjs.com and github.com.

## Privacy

The plugin does not collect personal data and sends nothing to Trustabl. The
only network calls are the package install from npm and the release and rules
downloads from GitHub described above. See the
[privacy policy](https://trustabl.ai/privacy) · privacy@trustabl.ai

## License

Apache-2.0
