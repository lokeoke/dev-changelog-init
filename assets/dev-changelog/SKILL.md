---
name: dev-changelog
description: "Document a completed commit, named PR, or issue in one changelog file per PR (or branch when no PR exists). Use when user says post-commit changelog, update changelog after commit, implementation notes after commit, PR or issue changelog, PR context, problems resolved, skip changelog, or no changelog."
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
problems/resolutions for a named PR or issue.

This is the single source of truth for run/skip, create/update, and
multi-match decisions. Check rows top to bottom; the first matching row wins.
Workflow steps hold the detailed mechanics and do not restate these decisions.

### Run or skip

| # | Condition | Action | Workflow step |
| --- | --- | --- | --- |
| 1 | The selected scope has no commits | Do not run | — |
| 2 | The user asked only to draft or write a commit message in this turn (no commit was run) | Do not run | — |
| 3 | User said "skip changelog" / "no changelog" / "commit only" | Do not run | — |
| 4 | Change is trivial (see below) | Do not run | — |
| 5 | Commit-scoped request: the commit only touches `<CHANGELOG_DIR>` or its subject matches the repository's configured changelog-only pattern | Do not run | — |
| 6 | Scope only backports/cherry-picks an already documented change and exposed no new problem worth preserving | Skip | — |

Trivial includes: formatting-only, typo-only, lockfile-only, generated-only,
pure metadata noise (changes only to `.gitignore`, editor config, badge URLs,
or non-functional comments), refactors with no behavior change, and test-only
additions. Dependency version bumps that affect runtime behavior are not
trivial.

If no skip applies, continue with the action below. Any non-trivial change is
meaningful, including behavior, API, schema, CI, build, and documentation
changes.

### Action

| # | Condition | Action | Workflow step |
| --- | --- | --- | --- |
| 7 | More than one file claims ownership of this PR/branch | Ask which one to keep/update | 3 |
| 8 | Exactly one file is owned by this PR/branch | Refine it | 5 |
| 9 | No owned file, but prior entries exist for this real issue | Create a new file for this PR/branch automatically; prior entries are read-only history | 4 |
| 10 | No prior entry exists for this real issue | Ask before creating | 4 |
| 11 | No real issue is known | Ask before creating unless the user explicitly requested creation. A fallback issue identity is not prior consent | 4 |

For a commit-scoped request, use the specified single commit as `<COMMIT>`, or
HEAD if none is specified. If the user specifies a commit range, ask them to
name one commit before continuing.

## Workflow

1. Inspect the requested scope using the applicable path below.
   - For a named PR, inspect that PR's changed files and commits. For a named
     issue, inspect its linked PR or relevant commits on a single branch when
     no PR exists. If several PRs or branches qualify, ask the user to select
     one before continuing; never combine their work into one entry.
   - Use the selected scope for skip decisions, implementation details, and
     `paths`.
   - If a named scope cannot be resolved, report what blocked resolution, ask
     the user to confirm the intended scope, and stop. Do not substitute HEAD
     or the current branch.
   - For a single commit, use `git show --stat --oneline <COMMIT>` and
     `git show --format= --name-only -z <COMMIT>` as the source of truth for
     paths. Split on NUL, not on whitespace or newlines. Use
     `git show <COMMIT>` when implementation detail is needed. For a merge
     commit, use `git show --stat -m <COMMIT>` or diff against the merge base
     to determine changed files.
   - Ignore unrelated working-tree changes unless asked to include them.
   - If the selected commit cannot be inspected, stop and report why.

2. Resolve PR and issue identities separately.
   - Use the PR or branch resolved in step 1 for a named scope. For a single
     commit, try `gh pr view --json number,title,body,headRefName,baseRefName,commits`
     when available; use the PR only if the selected commit is in its commit
     list. Otherwise verify that the commit is part of the source branch's
     own work. For a feature branch, check `<BASE>..<SCOPE_HEAD>` (refs from
     step 3b); being reachable from the branch tip is not enough. If the
     owner is unclear, stop and ask for the intended PR or branch, or for
     approval to document the commit on its own and where to write it.
   - Store a known GitHub PR as `#<number>` in `pr` frontmatter. For another
     PR system, use its platform-native identifier consistently (for example
     `!42` or a full PR URL when no unique short identifier exists).
   - If the source is a named issue, use its id. Otherwise extract an issue
     id from the PR title, PR body, or source branch name, in that order. Use
     the selected PR's `headRefName` as the source branch when available.
     Accept tracker keys used by this repository. For GitHub Issues,
     recognize a closing keyword in the PR body (`Fixes #42`, `Closes #42`,
     `Resolves #42`), a bare `#42` in the PR title, or an issue number
     explicitly encoded in the source branch (such as `issue-42`, `gh-42`,
     or `42-short-name`). Ignore unrelated numbers such as versions
     and dates.
   - Do not use a PR number as the issue id. If no issue id is available, use
     `misc-<source-branch-slug>` (remove a leading `type/` prefix). If no
     source branch is available, use `misc-<short-commit-hash>`. Note when
     neither PR nor branch could be resolved; a commit hash gives a fallback
     issue label, not permission to update a branch entry. Treat these
     fallbacks and legacy `MISC` as not having a real issue.
   - Before looking for a writable entry, verify that the checkout belongs
     to the selected PR or branch. If it does not (for example, documenting
     a merged PR from another branch), ask the user to confirm a destination
     in the same repository before writing anything. Destination branch
     and working-tree changes do not become part of the documented scope.
     For a confirmed standalone commit, use the commit hash identity in
     the approved destination and do not claim a PR or branch entry.

3. Find a changelog file owned by this PR/branch.
   For a confirmed standalone commit, skip PR/branch matching. Only reuse
   entries proven to document that exact commit with no `pr`; apply the
   action table to those matches.

   a. **Match by `pr`.** When PR identity is known, read entry frontmatter and
      match exact `pr` identity in the destination checkout, selected scope,
      and base branch. An exact match decides ownership (action rows 7-8)
      and skips b-d. Count the same path only once. If the owned entry exists
      only in a selected ref, start from that version rather than creating
      a duplicate. Stop and ask if the destination has a rename, deletion,
      different owner, or conflicting edits at that path.
      Keep its existing `issue` value even when PR metadata changes; mention
      any additional issue in the Goal. Never edit or merge multiple matches
      silently.
   b. **Branch-added files.** If no `pr` match exists, collect candidates from
      `git diff --name-only --diff-filter=A <BASE>...<SCOPE_HEAD> -- <CHANGELOG_DIR>`.
      Use the selected PR's base and head refs, or the selected branch tip and
      default branch when there is no PR. Resolve the default branch with
      `git symbolic-ref --short refs/remotes/origin/HEAD`; if it cannot be
      resolved, ask for the base. For a named PR, its added-file list can also
      identify candidates. Never substitute an unrelated checkout's HEAD.
   c. **Working-tree additions.** Add staged additions and untracked files
      from `git status --short <CHANGELOG_DIR>` only if the checkout is the
      selected branch and the files belong to this task.
   d. **Filter.** Keep only `{issue}-*.md` candidates proven to have been
      added for the selected PR/branch, not inherited from another branch.
      Drop any candidate with a non-empty `pr`: exact matches were handled
      in (a). Modified historical files are not proof of ownership. For
      work without a real issue, an existing legacy `MISC` entry can also
      match, but only with the same proof of ownership. Keep its issue
      value unchanged.
   e. **Decide.** Look for prior entries for the real issue in the checkout
      and base branch before applying action rows 7-11. Those entries inform
      linking and numbering, not ownership.
   - If the base cannot be established or the diff/status command fails, do
     not infer ownership from issue match alone; create a new entry or report
     the actionable git error rather than risking an edit to old history.
   - If `<CHANGELOG_DIR>` does not exist, create it when creating a file.

4. Create a new PR/branch changelog (action rows 9-11).
   - Follow-up file (row 9): read prior entries first, capture only this PR's
     new delta, and add a `Builds on:` line with relative Markdown links to
     relevant prior files.
   - When confirmation is required, ask:
     `No changelog found for this scope ({issue}). Create one?`
   - If no user response is possible when confirmation is required, do not
     create a changelog. Report it as skipped pending user confirmation.
   - Create `<CHANGELOG_DIR>/{issue}-{number}-{short-summary}.md`.
     Use the issue identity, not the PR number, for `{issue}`.
   - `{number}`: scan existing files matching `{issue}-NNN-*.md`; take the
     highest `NNN` across the checkout and base, add one, and zero-pad to
     3 digits. Use `001` when no file for this issue exists yet.
   - `{short-summary}` is a 2-5 word, lowercase, kebab-case slug.
   - Before writing, check the exact destination. If it already exists, never
     overwrite or renumber it; append a sanitized stable PR identifier to the
     summary (or a branch slug when no PR exists) and check again until unique.
   - If the user declines, do not create a changelog for this scope and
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
   - Add only durable context from the selected scope. If new work
     invalidates old wording, edit the old wording so the file stays true —
     don't append a correction below it.
   - If the file changed after it was read, re-read and incorporate those
     edits before writing. If concurrent changes cannot be reconciled, stop
     and ask rather than overwriting them.
   - If every file to include in `paths` for this scope already appears in the
     entry and its content already covers the changes, report that the scope
     was already documented and make no content edits unless the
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
     - `date` — on create, use the selected commit's committer date
       (`git show -s --format=%cs <COMMIT>`). For a named PR or issue, use the
       newest in-scope commit whose message references the real issue id; if
       none matches or no real issue is known, use the newest in scope. The
       `git log --follow --diff-filter=A --format=%cs -- <file>` form is only
       for reconstructing `date` on an already-committed changelog file that
       lacks it.
     - `paths` — files changed in the selected scope: for one commit use
       the NUL-delimited paths from step 1 (add `-m` for merge commits); for
       a named PR use its changed files; for a named issue use the union of
       files changed by its relevant commits within the selected PR/branch.
       Union with paths already listed in this entry, excluding
       `<CHANGELOG_DIR>` itself, deduped and sorted. `paths: []` is valid
       when the scope has no direct file diff.
       For each list item, replace `{YAML_QUOTED_PATH}` with a complete
       double-quoted YAML string, including the quotes. Use a YAML serializer
       to escape the literal path (including quotes, backslashes, and line
       breaks); never interpolate raw paths into quotes. Parse the generated
       frontmatter and verify that `paths` round-trips exactly before writing.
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
   - If a backport exposed a new problem, link the earlier entry without
     modifying it.
   - If no problem is worth preserving, write `- None worth preserving.` Do
     not invent problems.
   - Prefer concise bullets over prose for problems and resolutions.

8. Integrate with the commit flow.
   - A commit-scoped run starts only after a successful commit. A named PR or
     issue run documents commits already in scope.
   - If only writing a commit message, do not run this workflow.
   - Before rebuilding, check whether `<CHANGELOG_DIR>/INDEX.md` is tracked
     and has staged or unstaged changes. If a tracked index is already dirty,
     leave it untouched, skip the follow-up commit and push, and report why
     the index could not be rebuilt safely.
   - After writing or editing frontmatter, run the index rebuild command
     configured in the repo (for example, `npm run changelog:index`) so the
     index never drifts from the file it was just generated from. If no such
     command is configured, it is unknown, or it fails, stop and report that
     the index may be stale and that manual regeneration is needed.
   - If `INDEX.md` is gitignored, the rebuild only refreshes a local browsing
     copy; search never reads it. Never stage an ignored index.
   - Follow the repository's configured post-commit policy. If no policy was
     configured, leave the changelog unstaged and uncommitted.
   - For a follow-up docs commit, recheck the write destination from step 2
     before staging. The allowed set is this task's changelog entry and,
     when tracked and changed by this rebuild, `INDEX.md`. Compare the
     regenerated index with `HEAD`: the diff must affect only this entry's
     row, and every linked entry must already exist in `HEAD` or be included
     in this commit. If either check fails or is inconclusive, leave the
     changes uncommitted and report why.
   - Inspect `git diff --cached --name-only` before staging. If any file
     outside the allowed set is staged, stop without changing the staging
     area. Stage only the allowed changes, inspect the staged paths and diff
     again, and stop if anything is outside the task's scope. Commit both
     files together when the tracked index changed, using the repository's
     configured message convention.
   - Push only when the configured policy allows it. Resolve the destination
     repository and branch before pushing. If that target is not the selected
     PR/branch or an approved destination, leave the commit local. Resolve the
     destination repository's default branch through
     the hosting provider (for GitHub, use `gh repo view <owner>/<repo> --json
     defaultBranchRef --jq .defaultBranchRef.name`). Check branch protection and all
     applicable repository or organization rulesets for the target branch.
     For GitHub, inspect the branch with
     `gh api repos/<owner>/<repo>/branches/<branch>/protection`, and inspect
     repository rulesets, including inherited ones
     (`gh api 'repos/<owner>/<repo>/rulesets?includes_parents=true' --paginate`),
     plus organization rulesets when applicable
     (`gh api orgs/<org>/rulesets --paginate`). The lists are summaries. Fetch
     each ruleset's details from its API self link or the owning endpoint:
     `gh api repos/<owner>/<repo>/rulesets/<id>` for repository rulesets and
     `gh api orgs/<org>/rulesets/<id>` for organization rulesets. Use the
     returned target, conditions, and enforcement to check whether the
     repository and branch are covered by an enforced ruleset. A missing
     branch-protection response does not replace checking rulesets. If the
     target is the default or a protected branch,
     or an API, permission, or rule-matching check is unavailable or
     inconclusive, stop and leave the commit local. Do not treat a successful
     push as a protection check. Never force-push or amend to recover from a
     failed push.
   - After a successful push, verify the changelog and any committed index
     are clean and the branch is not ahead of its upstream.
   - Never stage unrelated files.

## Output Expectations

When done, report:

- Changelog file created or updated.
- PR identifier and whether file is a new entry or an update to this PR's file.
- Whether the changelog remains uncommitted, was committed, or was pushed.
- Any skipped reason, if no changelog update was made.
