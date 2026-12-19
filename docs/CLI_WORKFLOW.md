# GitHub CLI Workflow

This project uses a required issue → branch → push → draft PR workflow with
GitHub CLI. See `.github/CONTRIBUTING.md` **Required Workflow** for normative
rules and the organization
[branch prefix reference](https://github.com/agents-repo/.github/blob/main/CONTRIBUTING.md#branch-prefix-reference)
for prefix mapping.

## 0. Bootstrap Local Runtime

Run the pinned runtime setup before validation commands:

```bash
nvm use
NODE_BIN="$(dirname "$(command -v node)")"
"$NODE_BIN/npm" install -g corepack@0.37.0 && hash -r
"$NODE_BIN/corepack" enable --install-directory "$NODE_BIN" npm
"$NODE_BIN/corepack" prepare npm@12.0.1 --activate
npm --version
npm run env:check
```

Continue only when npm resolves to `12.0.1`.

Cursor Cloud Agents run `.cursor/install.sh` instead of this manual
sequence. `/exec-daemon/node` (Node 22) may precede nvm on `PATH`; prepend
the pinned Node bin before `npm run env:check`. See
`.github/copilot-instructions.md` **Cursor Cloud environment**.

## 1. Create Issue

Use the matching issue form under `.github/ISSUE_TEMPLATE/` when available.

```bash
gh issue create \
  --title "fix: short description" \
  --body "Scope, acceptance criteria, and validation plan"
```

Match the issue title prefix to the work category (`fix:`, `feat:`, `chore:`,
`docs:`).

## 2. Create Branch From Issue Context

Choose `<prefix>` from the issue category (`fix/`, `feat/`, `chore/`, or
`docs/` for documentation-only work). Examples:

- `fix/42-proxy-cache-mismatch`
- `docs/88-update-deployment-docs`

Option A:

```bash
gh issue develop <issue-number> --name "<prefix>/<issue-number>-<slug>"
```

Option B:

```bash
git checkout main && git pull
git checkout -b "<prefix>/<issue-number>-<slug>"
```

## 3. Push Branch and Open Draft Pull Request

GitHub cannot open a pull request when the head and base branches are
identical. Push at least one commit on the task branch so its head differs from
`main` before opening the draft PR (for example an empty commit):

```bash
git commit --allow-empty -m "chore: scaffold draft PR for #<issue-number>"
git push -u origin HEAD

gh pr create --draft \
  --base main \
  --head "<prefix>/<issue-number>-<slug>" \
  --title "fix: short description" \
  --body-file .github/pull_request_template.md
```

Then fill in the template placeholders:

- Replace the `## Related Issues` placeholder with an unbackticked
  `Closes #<issue-number>` (or a security-advisory identifier per the
  **Workflow exceptions** section of `.github/CONTRIBUTING.md` when
  applicable)
- Add validation evidence from npm commands

Open the draft PR before implementation commits (`gh pr create --draft`), then
push additional commits to the same branch as work progresses.

## 4. Implement and Validate

```bash
npm run env:check
npm run lint:all
npm run check:secrets
npm run test
```

## 5. Mark Ready and Merge (Human Maintainers Only)

After validation passes, the developer manually marks the pull request ready
for review in GitHub. Agents and automation MUST NOT mark pull requests ready
for review.

```bash
gh pr view <pr-number>
```

Human maintainers merge after review. Agents and automation MUST NOT run
`gh pr merge` or push directly to `main`.

```bash
gh pr merge <pr-number> --squash
```

## Fallback Without gh

- Create issue and PR in GitHub web UI.
- Push branch with `git push -u origin <branch-name>`.
