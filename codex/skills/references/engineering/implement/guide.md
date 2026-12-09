> Source: [skills/engineering/implement/SKILL.md](https://github.com/medking82/mattpocock_skills/blob/1fffdf0c54d934d4cde43044cdf7477ec5284dfd/skills/engineering/implement/SKILL.md). Adapted for the single skills entrypoint.
> Apply [Codex compatibility](../../compatibility.md) before these source instructions.

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review the work. Commit any fixes on top.
