> Source: [skills/engineering/implement/SKILL.md](https://github.com/medking82/mattpocock_skills/blob/03e803c058c5ce2c73de44cf0ebadb3945e136a4/skills/engineering/implement/SKILL.md). Adapted for the single skills entrypoint.
> Apply [Codex compatibility](../../compatibility.md) before these source instructions.

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and claim it as the tracker doc says before starting. If the reference is ambiguous, ask.

Before you change behaviour, call the Skill tool with "tdd".

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review all commits made in this session. Commit any fixes on top.
