# Global Claude rules

`claude-global-rules.md` holds the global rules for Claude Code on every computer. Each computer's `~/.claude/CLAUDE.md` loads it with one line, so a change here reaches every computer after a `git pull`.

## Set up a computer

1. Pull this repository so it is at `~/.claude/skills` (directly, or through a link to where you cloned it).
2. Back up the computer's current `~/.claude/CLAUDE.md`, then replace its contents with:

   ```markdown
   # Global rules

   The shared copy in the My_Skills repository holds these rules, so every computer uses the same text. Edit that file, not this one.

   @~/.claude/skills/global-rules/claude-global-rules.md
   ```

3. If the computer runs Mike IDE, do the same for its own Claude settings folder. Mike IDE chats read `%LOCALAPPDATA%\Mike_IDEv2\claude-subscription\CLAUDE.md`, not `~/.claude/CLAUDE.md`. Use the same contents; the `@~/.claude/...` line still points at this repository.
4. Start a new Claude chat. The rules load at the start of a chat.

This folder has no `SKILL.md`, so Claude and Codex do not treat it as a skill.
