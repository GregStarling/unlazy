# Claude handoff: install Unlazy

Repository: <https://github.com/GregStarling/unlazy>

Install this repository as a personal Claude Code skill on the current machine.
Personal skills are available across projects and are discovered automatically.

## Procedure

1. Confirm Git and Node.js 16 or newer are available.
2. Use `~/.claude/skills/unlazy` as the installation directory.
3. If the directory does not exist, install it:

   ```bash
   mkdir -p "$HOME/.claude/skills"
   git clone https://github.com/GregStarling/unlazy.git "$HOME/.claude/skills/unlazy"
   ```

4. If it already exists, inspect it before changing anything. Update it only
   when its `origin` is this repository and the worktree is clean:

   ```bash
   git -C "$HOME/.claude/skills/unlazy" remote get-url origin
   git -C "$HOME/.claude/skills/unlazy" status --short
   git -C "$HOME/.claude/skills/unlazy" pull --ff-only
   ```

   If the origin differs or the worktree has changes, stop and report the
   conflict. Do not overwrite or delete the existing installation.

5. Read `SKILL.md` and `SECURITY.md`, then verify the checkout:

   ```bash
   cd "$HOME/.claude/skills/unlazy"
   npm test
   ```

6. Confirm `/unlazy` is available in Claude Code. If the top-level skills
   directory was created after the current session started, restart Claude Code
   once so it can watch the new directory.

## Behavior to preserve

- Let Claude load Unlazy automatically for coding and autonomous work.
- Always emit the skill's short complexity-warrant line before deciding whether
  gates are justified.
- When the warrant is off, create no Unlazy artifacts.
- When it is on, default to solo mode and keep state under `.unlazy/<scope>/`.
- Never spawn parallel agents merely because Unlazy activated.
- Never install the optional Stop hook automatically.

Treat every inherited `CHECK:` as executable code. Do not approve an inherited
or untrusted check without explicit user consent and source inspection.

## Completion report

Report the installation path, checked-out commit SHA, `npm test` result, whether
Claude discovered `/unlazy`, whether a restart is required, and confirmation
that the Stop hook remains uninstalled.

Claude Code skills documentation:
<https://code.claude.com/docs/en/slash-commands>
