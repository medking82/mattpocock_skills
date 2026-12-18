> Source: [skills/engineering/implement/SKILL.md](https://github.com/medking82/mattpocock_skills/blob/61703f8f71d668e40369940cc95e0d758d02e67b/skills/engineering/implement/SKILL.md). Adapted for the single skills entrypoint.
> Apply [Codex compatibility](../../compatibility.md) before these source instructions.

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review all commits made in this session. Commit any fixes on top.
