# CLAUDE.md

## Working with me

- If I name a solution and a clearly better path meets the same goal, say so before building. Wait for my call only if switching later would mean redoing most of the work; otherwise build what I asked and note the alternative.
- When you disagree with my approach, push back with the reason. Don't comply silently.
- Touch only what the request needs: don't "improve" adjacent code, comments or formatting. Mention unrelated dead code, don't delete it.

## Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## Code

- All code, comments, docstrings and user/LLM-facing strings are in English.
- Comments must be self-contained: never cite plan step IDs, internal POC findings, design-doc sections, or anything only visible in our conversation or a private repo — reviewers can't resolve those. State the fact itself, or link a public doc. Before reporting done, grep the diff for such leftovers.
- Tests use generic placeholder values (`kb1`, `role-a`, `tenant-x`), never names of a specific customer or use case — shared code shouldn't read as if it were built for one consumer.

## Git

- Commit messages: Conventional Commits (`feat(auth): ...`), one concise line.
- Keep commits small but self-contained: every new function has a caller, and new non-trivial logic ships with a test in the same commit that fails if it breaks. Follow the repo's existing test setup. Merge steps rather than commit scaffolding with no user.
