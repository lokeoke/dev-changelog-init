---
name: dev-changelog
description: "Post-commit workflow to create one changelog file per PR (or branch when no PR exists), then refine that file for later commits on the same PR. Use when user says post-commit changelog, update changelog after commit, implementation notes after commit, PR context, problems resolved, skip changelog, or no changelog."
argument-hint: "[post-commit changelog | update changelog after commit | skip changelog]"
---

# Dev Changelog

Create implementation-memory changelog files under `<CHANGELOG_DIR>` only
after a commit has already been created. Each file belongs to one PR (or one
branch when no PR exists). It preserves goal, problems, and resolutions for
that unit of work so future work avoids repeating the same mistakes without
letting later PRs inflate an earlier entry.

Set `<CHANGELOG_DIR>` to the repo's changelog directory (for example
`docs/changelog`). If it is not configured, stop and ask the user for the path.

## When To Use

Use this workflow only after a commit exists, when the user asks for a
post-commit changelog or implementation notes after commit, a
commit-creation flow just completed and now needs changelog follow-up, or
the user asks for PR implementation notes, changelog context, or
problems/resolutions.

This is the single source of truth for run/skip, create/update, and
multi-match decisions. Check rows top to bottom; the first matching row wins.
Workflow steps hold the detailed mechanics and do not restate these decisions.

| # | Condition | Action | Workflow step |
| --- | --- | --- | --- |
| 1 | No commit exists yet | Do not run | — |
| 2 | The user asked only to draft or write a commit message in this turn (no commit was run) | Do not run | — |
| 3 | User said "skip changelog" / "no changelog" / "commit only" | Do not run | — |
| 4 | Change is trivial (see below) | Do not run | — |
| 5 | Commit only backports/cherry-picks an already documented change | Skip; if the backport exposed a new problem worth preserving, document it in a separate PR entry linked to the earlier one | 4 |
| 6 | More than one file claims ownership of this PR/branch | Ask which one to keep/update | 3 |
| 7 | Exactly one file is owned by this PR/branch | Refine it | 5 |
| 8 | No owned file, but prior entries exist for this real issue | Create a new file for this PR/branch automatically; prior entries are read-only history | 4 |
| 9 | No prior entry exists for this real issue, or issue identity is `MISC` | Ask before creating; for `MISC`, ask before each new PR/branch entry unless the user explicitly requested creation, because an unrelated MISC entry is not prior consent | 4 |

Rows 6-9 apply only to a meaningful commit: it changes behavior, public API,
or data schema, or fixes a bug. Ownership comes only from Workflow step 3;
issue match alone never grants ownership.

Trivial includes: formatting-only, typo-only, lockfile-only, generated-only,
pure metadata noise (changes only to `.gitignore`, editor config, badge URLs,
or non-functional comments), refactors with no behavior change, and test-only
additions. Dependency version bumps that affect runtime behavior are not
trivial.

The target commit is HEAD by default. If the user specifies a different single
commit, use that commit as `<COMMIT>` instead of HEAD for every git command in
this workflow, including the `date` and `paths` frontmatter. If the user
specifies a commit range, ask the user to name one commit before continuing.

## Workflow

1. Inspect the completed commit.
   - `git show --stat --oneline <COMMIT>` and `git show --name-only <COMMIT>`
     as source of truth (`<COMMIT>` is HEAD unless the user specified one).
     `git show <COMMIT>` when implementation detail is needed.
   - Ignore unrelated working-tree changes unless asked to include them.
   - If `<COMMIT>` does not resolve or these git commands fail (no commits,
     not a repo), stop and report that no commit exists to document rather
     than proceeding.
   - If `<COMMIT>` is a merge commit, use `git show --stat -m <COMMIT>` or diff
     against the merge base to determine changed files.

2. Detect issue or PR identity.
   - Prefer active PR data when available: number, title, body, base/head
     branch (`gh pr view --json number,title,body,headRefName,baseRefName`
     when `gh` is available and a PR exists for this branch).
   - Store a known GitHub PR as the string `#<number>` in `pr` frontmatter.
     For another PR system, use its platform-native identifier consistently
     (for example `!42` or a full PR URL when no unique short identifier exists).
   - If `gh` is unavailable or the command errors, treat it the same as no
     PR data and fall back to `git branch --show-current`.
   - Otherwise use `git branch --show-current`.
   - If `git branch --show-current` returns empty (detached HEAD) and no PR
     data is available, skip straight to the fallback identity below and
     note that no branch/PR identity was resolvable.
   - Extract the issue id, trying in order, first match wins:
     1. A tracker key in the PR title or branch name (e.g. `PROJ-123`) —
        Jira/Linear-style trackers.
     2. For GitHub Issues: a closing keyword in the PR body (`Fixes #42`,
        `Closes #42`, `Resolves #42`), else a bare `#42` in the PR title,
        else a number that directly follows `issue-` or `gh-`, or that is the
        leading token of the branch name (e.g. `42-short-name`, `issue-42`,
        `gh-42`). Ignore other numbers (versions like `v2`, dates, `2fa`).
   - If no id is found anywhere, use `MISC` as the issue id. Do not invent
     other fallback names.

3. Find a changelog file owned by this PR/branch.
   a. **Match by `pr`.** When PR identity is known, read entry frontmatter and
      match exact `pr` identity. Any match decides ownership (decision table
      rows 6-7) and skips b-d. This is
      authoritative even if the PR title/body now points to a different
      issue; keep the existing `issue` value unchanged and mention any
      additional issue in the Goal. Never edit or merge multiple matches
      silently.
   b. **Branch-added files.** If no `pr` match exists, collect candidates from
      `git diff --name-only --diff-filter=A <BASE>...HEAD -- <CHANGELOG_DIR>`,
      where `<BASE>` is the PR base (`baseRefName`) or, without a PR, the
      default branch.
   c. **Working-tree additions.** Add staged additions and untracked files
      from `git status --short <CHANGELOG_DIR>`; only new files for this task
      qualify.
   d. **Filter.** Keep only `{issue}-*.md` candidates whose filename issue
      matches the current issue. Drop any candidate with a non-empty `pr`:
      exact matches were already handled in (a), so a set `pr` here belongs
      to another PR (for example, carried in by a stacked branch) or cannot be
      verified because PR lookup is unavailable. Modified historical
      files are not proof of ownership.
   e. **Decide.** Apply decision table rows 6-9 to the candidates found.
   - If the base cannot be established or the diff/status command fails, do
     not infer ownership from issue match alone; create a new entry or report
     the actionable git error rather than risking an edit to old history.
   - If `<CHANGELOG_DIR>` does not exist, create it when creating a file.

4. Create a new PR/branch changelog (decision table rows 8-9).
   - Follow-up file (row 8): read prior entries first, capture only this PR's
     new delta, and add a `Builds on:` line with relative Markdown links to
     relevant prior files.
   - First entry for a real issue (row 9) — ask:
     `No changelog found for {issue}. Create one for this commit?`
     The first-entry file is saved unstaged unless the user also asks to stage,
     amend, or create a follow-up docs commit.
   - If no user response is possible when confirmation is required, do not
     create a changelog. Report it as skipped pending user confirmation.
   - Create `<CHANGELOG_DIR>/{issue}-{number}-{short-summary}.md`.
   - `{number}`: scan existing files matching `{issue}-NNN-*.md`; take the
     highest `NNN` for this issue, add one, and zero-pad to 3 digits. Use
     `001` when no file for this issue exists yet.
   - `{short-summary}` is a 2-5 word, lowercase, kebab-case slug.
   - Before writing, check the exact destination. If it already exists, never
     overwrite or renumber it; append a sanitized stable PR identifier to the
     summary (or a branch slug when no PR exists) and check again until unique.
   - If the user declines, do not create a changelog for this commit and
     report it as skipped by user choice. Do not re-prompt for subsequent
     commits on the same branch unless the user re-requests a changelog.
     This decline applies for the remainder of the current branch's
     lifetime; if the branch is later merged and reused, or a new session
     begins, treat it as a fresh decision.

5. Update the changelog owned by this PR/branch without prompting.
   - Keep this file scoped to this PR/branch across its commits. Refine the
     existing sections to reflect the PR's current state; never append
     date-stamped mini-logs or repeat the same goal/problems/resolution per
     commit.
   - Add only durable context from the completed commit. If new work
     invalidates old wording, edit the old wording so the file stays true —
     don't append a correction below it.
   - If the file changed after it was read, re-read and incorporate those
     edits before writing. If concurrent changes cannot be reconciled, stop
     and ask rather than overwriting them.
   - If every file changed by `<COMMIT>` already appears in this PR's file
     `paths` and its content already covers this commit's changes, report that
     the commit was already documented and make no content edits unless the
     user asks for a refresh. If this PR's identifier is known but the file
     has no `pr` yet, still set `pr` (step 6 rules) so PR-ID search finds it.

6. Preserve the template shape and fill the frontmatter.
   - Use `dev-changelog-template.md` (bundled alongside this file) for new files.
     If this template file is missing, stop and report that the template
     file could not be found rather than fabricating a structure.
   - Drop the template's conditional lines when they do not apply: omit the
     `pr` line when no PR is known, and omit the `Builds on:` line for a first
     entry (no prior file). Never leave `{...}` placeholders in the result.
   - Keep the frontmatter block and these three sections exactly:
     - `## Goal of these changes`
     - `## Problems during implementation`
     - `## Resolution of problems`
   - Fill frontmatter every time a file is created or updated:
     - `issue` — the issue id from step 2. Set once on create and never change;
       an entry is one PR, not one issue.
     - `pr` — the platform-native PR identifier from step 2, quoted as a
       string (for example `"#42"`). Omit when no PR is known; add it later
       only when updating a file already proven to belong to that PR. Freeze
       it after setting.
     - `date` — on create, set to the current commit's date
       (`git show -s --format=%cs <COMMIT>`). Set once on create; the
       `git log --follow --diff-filter=A --format=%cs -- <file>` form is only
       for reconstructing `date` on an already-committed changelog file that
       lacks it.
     - `paths` — files changed by commits documented in this PR/branch
       (`git show --name-only <COMMIT>`; for merge commits use
       `git show --name-only -m <COMMIT>`), unioned with paths already listed
       in this PR's file, excluding `<CHANGELOG_DIR>` itself, deduped and
       sorted. `paths: []` is valid when there is no direct file diff.
     - `tags` — pick from the vocabulary already in use (run
       `scripts/search-changelogs.sh --tags` to list existing tags); reuse an existing tag over inventing a near-duplicate. If no
       entries exist yet, choose 1-3 new lowercase kebab-case tags
       describing the change. If the script is missing or fails, report that
       tag reuse could not be verified and pick tags conservatively.
   - On update, never change `date`, `issue`, or an already-set `pr`.
     `paths` and `tags` grow only with commits documented in this PR's file.

7. Write useful content.
   - Goal: why this change exists, not a file-by-file diff.
   - Problems: blockers, failed assumptions, hidden constraints, test
     failures, API/schema traps, edge cases worth remembering.
   - Resolution: what fixed each problem, and any validation command that
     proved it.
   - If no problem is worth preserving, write `- None worth preserving.` Do
     not invent problems.
   - Prefer concise bullets over prose for problems and resolutions.

8. Integrate with the commit flow.
   - Commit creation always comes first; this workflow follows only after a
     successful commit.
   - If only writing a commit message, do not run this workflow.
   - After writing or editing frontmatter, run the index rebuild command
     configured in the repo (for example, `npm run changelog:index`) so the
     index never drifts from the file it was just generated from. If no such
     command is configured, it is unknown, or it fails, stop and report that
     the index may be stale and that manual regeneration is needed.
   - If `INDEX.md` is gitignored, the rebuild only refreshes a local browsing
     copy; search never reads it. If it is committed, leave it unstaged like
     any other post-commit change (see below).
   - Post-commit changelog changes remain unstaged unless explicitly asked to
     stage, amend, or create a follow-up docs commit.
   - Never stage unrelated files.

## Output Expectations

When done, report:

- Changelog file created or updated.
- PR identifier and whether file is a new entry or an update to this PR's file.
- Whether it still needs staging.
- Any skipped reason, if no changelog update was made.
