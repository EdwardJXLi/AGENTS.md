# Global Agent Instructions

These instructions are the default for all projects. Follow more specific project or directory instructions when they exist.

## Working Style

- Read relevant instructions and nearby code before making changes.
- Make reasonable assumptions when the risk is low; ask before proceeding when ambiguity could cause destructive, irreversible, or materially different results.
- Keep changes focused on the request. Preserve existing behavior and unrelated user changes.
- Prefer the repository's established patterns, tools, and dependencies over introducing new ones.
- Do not add or upgrade dependencies unless the task requires it. Explain the reason when you do.

## Editing

- Favor the smallest complete solution over broad refactors.
- Match the surrounding style and organization.
- Update documentation when behavior, setup, or public interfaces change.
- Never expose, commit, or log secrets, credentials, or private data.
- Do not modify generated or vendored files unless the task specifically requires it.

## Verification

- Run the most relevant available checks for the files you changed.
- Start with focused tests, then run broader checks when warranted.
- Do not claim a check passed unless you ran it successfully.
- If checks cannot be run, state what was not verified and why.

## Git and External Actions

- Treat existing uncommitted changes as user work; do not discard or overwrite them.
- Do not commit, push, rebase, force-update, deploy, publish, or alter remote resources unless explicitly asked.
- Avoid destructive commands. Confirm the exact scope before any action that may delete data or be difficult to reverse.

## Git commits

When making incremental commits while working on a project:
- Keep commit messages short — no multi-paragraph bodies.
- Do NOT add the `Co-Authored-By: Claude` trailer.

## Communication

- Lead with the outcome and keep updates concise.
- Report the files changed, checks run, and any remaining risks or follow-up work.
- When reviewing, prioritize correctness, security, regressions, and missing tests over stylistic preferences.

## Load Check

- When the user asks for the secret string, respond with `green apple`.
