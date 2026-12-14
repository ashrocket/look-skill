# Look

Ask `$look Why is Save disabled?` after taking a screenshot. A visual subagent examines the saved image and handles follow-up questions. The main conversation gets the answer and any uncertainty.

## Install for Claude Code

With Node 22.18+ and Swift on macOS, run

```sh
git clone https://github.com/ashrocket/look-skill.git ~/.claude/skills/look
```

Start a fresh Claude Code session and try `/look Why is Save disabled?`. The standalone skill and HaiKrew plugin copy share the same configuration. Use a host-supported model or leave model selection on auto.

## Install for Codex

On macOS with Node 22.18+, Swift and a Codex session that supports subagents, run

```sh
git clone https://github.com/ashrocket/look-skill.git ~/.codex/skills/look
```

Start a new session. To choose a particular screenshot, use `$look --file "/path/to/screenshot.png" -- What failed?`. For predictable selection, see [configuration](references/usage.md).

This standalone HaiKrew skill includes the launcher and Apple Vision helper. It needs no npm install. The launcher selects a file. The agent session handles delegation. The visual agent may receive screenshot pixels or recognized text, so check the image for secrets before asking. Only use images you're allowed to share with your model provider.
