---
name: dev-changelog
description: "Post-commit workflow to create or update per-issue changelog files after a commit has already been created. Use when user says post-commit changelog, update changelog after commit, implementation notes after commit, PR context, problems resolved, skip changelog, or no changelog."
argument-hint: "[post-commit changelog | update changelog after commit | skip changelog]"
---

# Dev Changelog

Create implementation-memory changelog files under `<CHANGELOG_DIR>` after a
commit has already been created. These files preserve goal, problems, and
resolutions for a commit, PR, or issue so future work avoids repeating the
same mistakes.

Set `<CHANGELOG_DIR>` to the repo's changelog directory (for example
`docs/changelog`). If it is not configured, stop and ask the user for the path.

## When To Use

Use this workflow only after a commit exists, when the user asks for a
post-commit changelog or implementation notes after commit, a
commit-creation flow just completed and now needs changelog follow-up, or
the user asks for PR implementation notes, changelog context, or
problems/resolutions.

This is the single source of truth for run/skip, create/update, and
multi-match decisions. Decide what to do, in this order, stopping at the
first match:

1. The selected scope has no commits (for a commit-scoped run, no commit
   exists yet; for a named PR or issue, it has no commits) → do not run.
2. This is a commit-message-only step → do not run.
3. User said "skip changelog" / "no changelog" / "commit only" → do not run.
4. Change is trivial → do not run. Trivial includes: formatting-only,
   typo-only, lockfile-only, generated-only, pure metadata noise (changes
   only to `.gitignore`, editor config, badge URLs, or non-functional
   comments), refactors with no behavior change, and test-only additions.
   Dependency version bumps that affect runtime behavior are not trivial.
5. For a commit-scoped request, the selected commit only touches
   `<CHANGELOG_DIR>`, or its subject matches the changelog-only commit pattern
   configured for this repository → do not run. Do not apply this check to a
   named PR or issue scope.

If no check matches, continue with the action below. Any non-trivial change is
meaningful, including behavior, API, schema, CI, build, and documentation
changes.

### Action

| Matching changelog files (Workflow step 3) | Outcome |
| ------------------------------------------ | ------- |
| None                                       | Ask before creating one (Workflow step 4). |
| Exactly one                                | Update it automatically (Workflow step 5). |
| Several                                    | Use the single one changed in the working tree; otherwise ask which one (Workflow step 3), then update it. |

For a commit-scoped request, use the specified single commit as `<COMMIT>`, or
HEAD if none is specified. If the user specifies a commit range, ask them to
name one commit before continuing.

## Workflow

1. Inspect the requested scope using the applicable path below.
   - For a named PR, inspect its changed files and commits. For a named issue,
     inspect its linked PR or relevant issue commits. Use that scope for skip
     decisions, implementation details, and `paths`. For a new entry's date,
     use the most recent commit in scope whose message contains the issue id,
     or the most recent commit in scope if none matches.
   - If the named scope cannot be resolved, report what blocked resolution,
     ask the user to confirm the intended scope, and stop. Do not substitute
     HEAD.
   - For a single commit, use `git show --stat --oneline <COMMIT>` and
     `git show --name-only <COMMIT>` as the source of truth. Use
     `git show <COMMIT>` when implementation detail is needed. For a merge
     commit, use `git show --stat -m <COMMIT>` or diff against the merge base
     to determine changed files.
   - Ignore unrelated working-tree changes unless asked to include them.
   - If the selected commit cannot be inspected, stop and report why.

2. Detect issue or PR identity.
   - Use the named PR or issue when provided. Otherwise, try
     `gh pr view --json number,title,body,headRefName,baseRefName` when
     available; if that does not resolve a PR, use
     `git branch --show-current`.
   - If the source is a named issue, use its id. Otherwise extract an issue
     id from the PR title, PR body, or source branch name, in that order. Use
     the PR's `headRefName` when available; otherwise use the current branch.
     Accept tracker keys used by this repository. For GitHub Issues,
     recognize a closing keyword in the PR body (`Fixes #42`, `Closes #42`,
     `Resolves #42`), a bare `#42` in the PR title, or an issue number
     explicitly encoded in the source branch (such as `issue-42` or
     `42-short-name`). Ignore unrelated numbers such as versions and dates.
   - Do not use a PR number as the issue id. If no issue id is available, use
     `misc-<source-branch-slug>` (remove a leading `type/` prefix). If no
     source branch is available, use `misc-<short-commit-hash>`. Note when no
     branch or PR identity was resolvable; do not use a shared `MISC` identity.

3. Find a matching changelog file.
   - For a named PR or issue, first check changelog files changed in that
     scope. For a commit-scoped request, check files changed by `<COMMIT>`.
   - Check staged/unstaged matching files with
     `git status --short <CHANGELOG_DIR>`.
   - Also check existing files under `<CHANGELOG_DIR>` for the issue id,
     including on the base branch. If the matching entry exists only on the
     base branch, update it on the current branch rather than creating a
     duplicate.
   - For PR-scoped changes, use the PR base branch. Otherwise resolve the
     default branch with `git symbolic-ref --short refs/remotes/origin/HEAD`
     (strip `origin/`). If it cannot be resolved, ask the user for the base
     branch before comparing.
   - Match `{issue}-*.md`.
   - If multiple matches exist: use the single one already changed in the
     working tree; if none or more than one is changed in the working tree,
     ask which one to update. Once a single file is selected (or only one
     match exists), do not ask again.
   - If `<CHANGELOG_DIR>` does not exist, create the directory when creating
     the first changelog file.

4. Create the first changelog only after confirmation.
   - Ask: `No changelog found for {issue}. Create one for this scope?`
     (the file is saved unstaged unless the user also asks to stage, amend,
     or create a follow-up docs commit).
   - If no user response is possible (non-interactive run), do not create a
     changelog. Report it as skipped pending user confirmation.
   - If yes, create `<CHANGELOG_DIR>/{issue}-{number}-{short-summary}.md`.
     Use the issue identity, not the PR number, in the filename.
   - `{number}`: scan existing files matching `{issue}-NNN-*.md`; take the
     highest `NNN` for this issue, add one, and zero-pad to 3 digits. Use
     `001` when no file for this issue exists yet.
   - `{short-summary}` is a 2-5 word, lowercase, kebab-case slug.
   - If the user declines, do not create a changelog for this commit and
     report it as skipped by user choice. Do not re-prompt for subsequent
     commits on the same branch unless the user re-requests a changelog.
     This decline applies for the remainder of the current branch's
     lifetime; if the branch is later merged and reused, or a new session
     begins, treat it as a fresh decision.

5. Update an existing changelog without prompting.
   - Refine the existing sections instead of appending date-stamped mini-logs.
   - Add only durable context from the requested scope.
   - If new work invalidates old wording, edit the old wording so the file
     stays true — don't just append a correction below it.

6. Preserve the template shape and fill the frontmatter.
   - Use `dev-changelog-template.md` (bundled alongside this file) for new files.
     If this template file is missing, stop and report that the template
     file could not be found rather than fabricating a structure.
   - Keep the frontmatter block and these three sections exactly:
     - `## Goal of these changes`
     - `## Problems during implementation`
     - `## Resolution of problems`
   - Fill frontmatter every time a file is created or updated:
     - `issue` — the issue identity from step 2. Set once on create.
     - `date` — on create, set to the committer date of the selected commit.
       For a named PR or issue, use the most recent relevant commit described
       in step 1. Run `git show -s --format=%cs <COMMIT>`. Set once on create; the
       `git log --follow --diff-filter=A --format=%cs -- <file>` form is only
       for reconstructing `date` on an already-committed changelog file that
       lacks it.
     - `paths` — files changed in the requested scope: for one commit,
       `git show --name-only <COMMIT>`; for merge commits,
       `git show --name-only -m <COMMIT>`; for a named PR, use its changed
       files; for a named issue, use the union of files changed by its
       relevant commits. Union with existing paths, excluding
       `<CHANGELOG_DIR>` itself, deduped and sorted. `paths: []` is valid
       when the scope has no direct file diff — do not force a path onto it.
     - `tags` — pick from the vocabulary already in use (run
       `<SEARCH_SCRIPT> --tags` (set this to the repo's tag-listing script,
       e.g. `scripts/search-changelogs.sh --tags`) to list existing
       tags); reuse an existing tag over inventing a near-duplicate. If no
       entries exist yet, choose a small set of new lowercase kebab-case tags
       describing the change. If the script is missing or fails, report that
       tag reuse could not be verified and pick tags conservatively.
   - On update, never change `date` or `issue` — those are frozen at create
     time, even though `paths` and `tags` keep growing.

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
   - A commit-scoped run starts only after a successful commit. A named PR or
     issue run documents commits already in scope.
   - If only writing a commit message, do not run this workflow.
   - After writing or editing frontmatter, run the repo's index rebuild command
     (set `<REBUILD_INDEX_COMMAND>` to e.g. `npm run changelog:index`) so the index never drifts from the file it was just generated from. If that
     command is absent or fails, report that the index may be stale and that
     manual regeneration is needed, instead of silently proceeding.
   - If `INDEX.md` is gitignored, the rebuild only refreshes a local browsing
     copy; search never reads it. If it is committed, leave it unstaged like
     any other post-commit change (see below).
   - Follow the repository's configured post-commit policy. If no policy was
     configured, leave the changelog unstaged and uncommitted.
   - For a follow-up docs commit, first inspect
     `git diff --cached --name-only`. If any file other than the changelog
     file is already staged, stop without changing the index. Otherwise stage
     only the changelog file, inspect the staged paths again, and stop if any
     unrelated file appears. Commit only the changelog file with the
     repository's configured message convention.
   - Push only when the configured policy allows it. Resolve the default
     branch through the hosting provider (for GitHub, use
     `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`) and
     compare it with the current branch. Check branch protection and all
     applicable repository or organization rulesets for the target branch.
     For GitHub, inspect the branch with
     `gh api repos/<owner>/<repo>/branches/<branch>/protection`, and inspect
     repository rulesets (`gh api repos/<owner>/<repo>/rulesets --paginate`)
     plus organization rulesets when applicable
     (`gh api orgs/<org>/rulesets --paginate`). Check ruleset patterns against
     the target branch; a missing branch-protection response does not replace
     checking rulesets. If the target is the default or a protected branch,
     or an API, permission, or rule-matching check is unavailable or
     inconclusive, stop and leave the commit local. Do not treat a successful
     push as a protection check. Never force-push or amend to recover from a
     failed push.
   - After a successful push, verify the changelog is clean and the branch is
     not ahead of its upstream.
   - Never stage unrelated files.

## Output Expectations

When done, report:

- Changelog file created or updated.
- Whether the changelog remains uncommitted, was committed, or was pushed.
- Any skipped reason, if no changelog update was made.
