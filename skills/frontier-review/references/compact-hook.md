# Resume automatically after a compaction

In Claude Code, a `SessionStart` hook adds its output to the context after a compaction. Add this to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "compact",
        "hooks": [
          {
            "type": "command",
            "command": "\"$HOME/.agents/skills/frontier-review/scripts/frontier\" status --hook"
          }
        ]
      }
    ]
  }
}
```

It prints nothing in a checkout without a review. Try it once with `/compact`, since the output has been reported missing in some versions. Without the hook, saying "continue the frontier review" does the same.
