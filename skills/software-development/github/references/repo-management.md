# GitHub Repository Management

Create, clone, fork, configure, and manage GitHub repositories. Each section shows `gh` first, then the `git` + `curl` fallback.

## Prerequisites

- Authenticated with GitHub (see `github-auth` skill)

### Setup

```bash
if command -v gh &>/dev/null && gh auth status &>/dev/null; then
  AUTH="gh"
else
  AUTH="git"
  if [ -z "$GITHUB_TOKEN" ]; then
    if _hermes_env="${HERMES_HOME:-$HOME/.hermes}/.env"; [ -f "$_hermes_env" ] && grep -q "^GITHUB_TOKEN=" "$_hermes_env"; then
      GITHUB_TOKEN=$(grep "^GITHUB_TOKEN=" "$_hermes_env" | head -1 | cut -d= -f2 | tr -d '\n\r')
    elif grep -q "github.com" ~/.git-credentials 2>/dev/null; then
      GITHUB_TOKEN=$(uv run python "${HERMES_HOME:-$HOME/.hermes}/skills/github/github-auth/scripts/git-credential-token.py")
    fi
  fi
fi

# Get your GitHub username (needed for several operations)
if [ "$AUTH" = "gh" ]; then
  GH_USER=$(gh api user --jq '.login')
else
  GH_USER=$(curl -s -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user | python -c "import sys,json; print(json.load(sys.stdin)['login'])")
fi
```

If you're inside a repo already:

```bash
REMOTE_URL=$(git remote get-url origin)
OWNER_REPO=$(echo "$REMOTE_URL" | sed -E 's|.*github\.com[:/]||; s|\.git$||')
OWNER=$(echo "$OWNER_REPO" | cut -d/ -f1)
REPO=$(echo "$OWNER_REPO" | cut -d/ -f2)
```

---

## 1. Cloning Repositories

Cloning is pure `git` — works identically either way:

```bash
# Clone via HTTPS (works with credential helper or token-embedded URL)
git clone https://github.com/owner/repo-name.git

# Clone into a specific directory
git clone https://github.com/owner/repo-name.git ./my-local-dir

# Shallow clone (faster for large repos)
git clone --depth 1 https://github.com/owner/repo-name.git

# Clone a specific branch
git clone --branch develop https://github.com/owner/repo-name.git

# Clone via SSH (if SSH is configured)
git clone git@github.com:owner/repo-name.git
```

**With gh (shorthand):**

```bash
gh repo clone owner/repo-name
gh repo clone owner/repo-name -- --depth 1
```

## 2. Creating Repositories

When the requested deliverable is a published repo, preflight the exact repository name and existing contents, make the local implementation runnable first, then create/push with an explicit visibility choice and read back `nameWithOwner,isPrivate,url`. Verify the remote contains the expected files and commit before reporting its link. If the repo includes third-party or user-supplied template material with unresolved rights, preserve the license status honestly; public visibility does not grant reuse rights. Keep that caveat short and continue only within the publication authorization the user actually gave.

**With gh:**

```bash
# Create a public repo and clone it
gh repo create my-new-project --public --clone

# Private, with description and license
gh repo create my-new-project --private --description "A useful tool" --license MIT --clone

# Under an organization
gh repo create my-org/my-new-project --public --clone

# From existing local directory
cd /path/to/existing/project
gh repo create my-project --source . --public --push
```

**With git + curl:**

```bash
# Create the remote repo via API
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/user/repos \
  -d '{
    "name": "my-new-project",
    "description": "A useful tool",
    "private": false,
    "auto_init": true,
    "license_template": "mit"
  }'

# Clone it
git clone https://github.com/$GH_USER/my-new-project.git
cd my-new-project

# -- OR -- push an existing local directory to the new repo
cd /path/to/existing/project
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/$GH_USER/my-new-project.git
git push -u origin main
```

To create under an organization:

```bash
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/orgs/my-org/repos \
  -d '{"name": "my-new-project", "private": false}'
```

### Publishing an existing app with a README preview

1. Check the active account (`gh api user --jq .login`), local repository root (`git rev-parse --show-toplevel`), and exact remote (`gh repo view "$OWNER/$REPO" --json nameWithOwner,isPrivate,defaultBranchRef,url`). Do not treat an auth error as an available name or infer authorization for public visibility. If the app is running in production and you are publishing a source snapshot, use separate staging so review and Git operations do not alter the running checkout.
2. Stage an explicit allowlist: runnable source, manifests/lockfiles, static assets with notices, README, and reviewed documentation assets. Check `git diff --cached --name-only` and review the staged text for secrets, deployment paths and environment-specific config. Exclude real exports, logs and existing operational screenshots; private visibility is not a substitute for sanitizing the package. Do not assign an app license without authorization.
3. Render the actual UI in a browser against isolated synthetic fixtures, including API responses or a local fixture stream for a live dashboard. Do not fetch live telemetry to populate a documentation image. Wait for populated widgets, inspect the captured PNG, and use a relative Markdown image such as `![Dashboard with synthetic data](docs/dashboard.png)`. Include runnable setup instructions and note any required access protection for operational data.
4. Smoke-test the staged package in isolation and name what ran: syntax checks do not establish startup. Run `git diff --cached --check` and commit only the reviewed paths; if reusing history, review the commits being sent as well, because removed files can still be present in earlier commits.
5. For a new private repo, run `gh repo create "$OWNER/$REPO" --private` without `--push`. Read `gh api "repos/$OWNER/$REPO" --jq '[.full_name, .private] | @tsv'` and require the exact owner/repo and `true` before adding the verified origin and pushing the intended branch. If using an existing remote, verify the same fields and inspect its branch before pushing; do not replace unrelated history.
6. Read back identity, visibility and default branch, then compare `git rev-parse HEAD` with `gh api "repos/$OWNER/$REPO/commits/$BRANCH" --jq .sha`. Fetch `readme?ref=<sha>` and `contents/<image-path>?ref=<sha>` with the raw media type and compare both files with `cmp`. Check the expected image tag via the HTML media type, or verify visually in a browser if access is available. If a trailing metadata command fails, read back the remote rather than repeating creation or push.

### Source backup into a new branch

Use this for an existing project snapshot, not a feature PR or a replacement of remote history. The commands below are a recipe; only report the steps actually executed and verified.

1. Verify identity and scope once: `gh auth status`, `gh repo view "$OWNER/$REPO" --json nameWithOwner,isPrivate,defaultBranchRef,url`, and `git -C "$SOURCE" rev-parse --show-toplevel`. Record the existing refs with `git ls-remote --heads "https://github.com/$OWNER/$REPO.git"`. Preserve the requested branch literally and validate it with `git check-ref-format --branch "$BRANCH"`; do not repair an invalid name. Require the exact destination ref to be absent. A failed auth/network lookup is not evidence of absence; an existing ref requires a decision rather than force-push.
2. Establish the snapshot source. If a concrete signal indicates host/deployed divergence, inspect only selected runtime working-directory/mount metadata and compare hashes for relevant source roots and manifests. Do not print the full container environment or collect application records. If host and deployed code materially differ and the requested source is unclear, ask which version to preserve. Do not build, restart, migrate, or merge versions merely to make a backup.

   For container extraction, distinguish a readable subset from a complete snapshot. Check `docker exec "$CONTAINER" id` and probe only the unreadable source paths. If authorized host access permits it, use `docker exec --user 0 "$CONTAINER" tar -C "$SOURCE_ROOT" ...` to read the same allowlist instead of changing permissions, ownership or the running service. Keep exclusions identical on retry, extract into a fresh local directory, and preserve the prior partial copy separately. Capture the producer's exit code and stderr: an archive may contain usable files even when `tar` exits nonzero, and a successful downstream extractor does not prove the producer succeeded. Require every producer to exit 0, every manifest path to be accounted for, and selected source hashes to match before marking collection complete.
3. Choose ancestry before creating the staging branch. First clone into a separate review directory with `git clone --no-checkout "https://github.com/$OWNER/$REPO.git" "$REVIEW"`; skip this only when that exact verified clone is already available. Choose and record `$BASE` from verified repository context; do not assume `main`. Inspect its tree and reachable history, not just the current diff; `git -C "$REVIEW" rev-list --objects "origin/$BASE"` inventories reachable objects, while a content review/scanner must still examine relevant historical blobs. Removing an importer, credential file or private export in the new tip does not remove its contents from parent commits.

   If the base history is reviewed and permitted, use the review clone as staging (`$STAGE` = `$REVIEW`) and create the branch:

   ```bash
   git -C "$STAGE" switch --no-track --create "$BRANCH" "origin/$BASE"
   ```

   `--no-track` prevents inheriting the base branch's upstream. If inherited history violates the approved exclusions and only a source snapshot is required, instead choose a fresh, empty `$STAGE` distinct from `$REVIEW` for a parentless export:

   ```bash
   git init --initial-branch="$BRANCH" "$STAGE"
   git -C "$STAGE" remote add origin "https://github.com/$OWNER/$REPO.git"
   ```

   Import only the sanitized manifest, never the source's `.git`. Do not run both alternatives in the same staging directory. If retaining history is an explicit requirement, resolve the conflict before publishing. A parentless new branch does not erase sensitive history already on other refs; disclose that separately and do not rewrite those refs. Keep every Git change outside the live source directory. Review candidate workflows and known deployment hooks before publishing; no listed Actions workflows does not prove no external deployment integration exists.
4. Build a reviewed file manifest and import the snapshot. Keep source, lockfiles, migrations, reviewed static assets and safe configuration templates. Exclude actual environment files, keys, database files/dumps, uploads, logs, caches, dependency directories and operational screenshots/reports containing personal data. Review `.env.example`, deployment config and documentation too; filenames and private visibility do not establish safety. Inspect seeders, fixtures and import scripts for embedded real identities or fixed account passwords even though they are executable source. Sanitize only the isolated export: use neutral synthetic identities and non-deliverable addresses, remove reusable credentials, and preserve schema constraints such as nullable versus required contact fields. Record each modified path, original/export hashes and the reason for the change; syntax-check modified executable files without running seeders or importers against production.

   Apply the source's intended deletions within staging so stale base-branch code is not mistaken for part of the snapshot. Do not use a blind whole-tree copy or assume `.gitignore` protects already-tracked files. Record exclusions; database/upload backup is a separate, explicitly scoped artifact, not a reason to commit those records to Git.
5. Verify staged paths against the reviewed source manifest, including content hashes for unchanged copies and explanations for omissions or sanitization. Keep separate counts for collected files, fingerprinted files, sanitized files and privacy-reviewed files; a matching hash subset is not proof that the full snapshot is complete or safe. After sanitization, recompute export hashes and include the changed files in the final privacy review: an earlier scan of only unchanged files leaves a review gap. Read the exact child report and named artifacts before adopting its claims; missing or truncated output remains unverified, not evidence of a pass.

   Run `git diff --cached --check`, inspect `git diff --cached --stat` and commit only reviewed files. If the reviewed tree already equals a permitted base, record that equality instead of manufacturing a change. For a parentless export, require `git rev-list --parents -n 1 HEAD` to show only the commit itself after committing. The untouched remote clone alone does not establish that the current local project was backed up.
6. Publish only the exact target and read it back:

   ```bash
   git -C "$STAGE" push --dry-run origin "HEAD:refs/heads/$BRANCH"
   git -C "$STAGE" push -u origin "HEAD:refs/heads/$BRANCH"
   git -C "$STAGE" rev-parse HEAD
   git -C "$STAGE" ls-remote --heads origin "refs/heads/$BRANCH"
   ```

   Do not add `--force`, `--mirror` or `--all`. Recheck branch absence immediately before publishing. This preflight is not atomic: an ordinary non-force push can fast-forward a concurrently created ref. If strict create-only protection is required and the intended commit object already exists on GitHub, use the create-ref API, which rejects an existing ref; it cannot upload objects that exist only locally. If the target appears concurrently or a read-back fails, inspect that exact ref before taking another write action.
7. Require the remote SHA to match the intended local commit and compare non-target refs with the baseline. Report any concurrent differences without attributing their cause without evidence. Deliver the branch URL, verified SHA, source scope and exclusions. A clone, local branch, child report, or HTTP 200 from production is not proof of remote backup completion. Do not require rebuilding an unchanged app just to verify Git publication; distinguish source integrity/publication checks from runtime and restore tests, which remain NOT RUN unless actually performed.

### From a Template

**With gh:**

```bash
gh repo create my-new-app --template owner/template-repo --public --clone
```

**With curl:**

```bash
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/owner/template-repo/generate \
  -d '{"owner": "'"$GH_USER"'", "name": "my-new-app", "private": false}'
```

## 3. Forking Repositories

**With gh:**

```bash
gh repo fork owner/repo-name --clone
```

**With git + curl:**

```bash
# Create the fork via API
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/owner/repo-name/forks

# Wait a moment for GitHub to create it, then clone
sleep 3
git clone https://github.com/$GH_USER/repo-name.git
cd repo-name

# Add the original repo as "upstream" remote
git remote add upstream https://github.com/owner/repo-name.git
```

### Keeping a Fork in Sync

```bash
# Pure git — works everywhere
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

**With gh (shortcut):**

```bash
gh repo sync $GH_USER/repo-name
```

## 4. Repository Information

**With gh:**

```bash
gh repo view owner/repo-name
gh repo list --limit 20
gh search repos "machine learning" --language python --sort stars
```

**With curl:**

```bash
# View repo details
curl -s \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO \
  | python -c "
import sys, json
r = json.load(sys.stdin)
print(f\"Name: {r['full_name']}\")
print(f\"Description: {r['description']}\")
print(f\"Stars: {r['stargazers_count']}  Forks: {r['forks_count']}\")
print(f\"Default branch: {r['default_branch']}\")
print(f\"Language: {r['language']}\")"

# List your repos
curl -s \
  -H "Authorization: token $GITHUB_TOKEN" \
  "https://api.github.com/user/repos?per_page=20&sort=updated" \
  | python -c "
import sys, json
for r in json.load(sys.stdin):
    vis = 'private' if r['private'] else 'public'
    print(f\"  {r['full_name']:40}  {vis:8}  {r.get('language', ''):10}  ★{r['stargazers_count']}\")"

# Search repos
curl -s \
  "https://api.github.com/search/repositories?q=machine+learning+language:python&sort=stars&per_page=10" \
  | python -c "
import sys, json
for r in json.load(sys.stdin)['items']:
    print(f\"  {r['full_name']:40}  ★{r['stargazers_count']:6}  {r['description'][:60] if r['description'] else ''}\")"
```

## 5. Repository Settings

**With gh:**

```bash
gh repo edit --description "Updated description" --visibility public
gh repo edit --enable-wiki=false --enable-issues=true
gh repo edit --default-branch main
gh repo edit --add-topic "machine-learning,python"
gh repo edit --enable-auto-merge
```

**With curl:**

```bash
curl -s -X PATCH \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO \
  -d '{
    "description": "Updated description",
    "has_wiki": false,
    "has_issues": true,
    "allow_auto_merge": true
  }'

# Update topics
curl -s -X PUT \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github.mercy-preview+json" \
  https://api.github.com/repos/$OWNER/$REPO/topics \
  -d '{"names": ["machine-learning", "python", "automation"]}'
```

## 6. Branch Protection

```bash
# View current protection
curl -s \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/branches/main/protection

# Set up branch protection
curl -s -X PUT \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/branches/main/protection \
  -d '{
    "required_status_checks": {
      "strict": true,
      "contexts": ["ci/test", "ci/lint"]
    },
    "enforce_admins": false,
    "required_pull_request_reviews": {
      "required_approving_review_count": 1
    },
    "restrictions": null
  }'
```

## 7. Secrets Management (GitHub Actions)

**With gh:**

```bash
gh secret set API_KEY --body "your-secret-value"
gh secret set SSH_KEY < ~/.ssh/id_rsa
gh secret list
gh secret delete API_KEY
```

**With curl:**

Secrets require encryption with the repo's public key — more involved via API:

```bash
# Get the repo's public key for encrypting secrets
curl -s \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/actions/secrets/public-key

# Encrypt and set (requires Python with PyNaCl)
python -c "
from base64 import b64encode
from nacl import encoding, public
import json, sys

# Get the public key
key_id = '<key_id_from_above>'
public_key = '<base64_key_from_above>'

# Encrypt
sealed = public.SealedBox(
    public.PublicKey(public_key.encode('utf-8'), encoding.Base64Encoder)
).encrypt('your-secret-value'.encode('utf-8'))
print(json.dumps({
    'encrypted_value': b64encode(sealed).decode('utf-8'),
    'key_id': key_id
}))"

# Then PUT the encrypted secret
curl -s -X PUT \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/actions/secrets/API_KEY \
  -d '<output from python script above>'

# List secrets (names only, values hidden)
curl -s \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/actions/secrets \
  | python -c "
import sys, json
for s in json.load(sys.stdin)['secrets']:
    print(f\"  {s['name']:30}  updated: {s['updated_at']}\")"
```

Note: For secrets, `gh secret set` is dramatically simpler. If setting secrets is needed and `gh` isn't available, recommend installing it for just that operation.

## 8. Releases

**With gh:**

```bash
gh release create v1.0.0 --title "v1.0.0" --generate-notes
gh release create v2.0.0-rc1 --draft --prerelease --generate-notes
gh release create v1.0.0 ./dist/binary --title "v1.0.0" --notes "Release notes"
gh release list
gh release download v1.0.0 --dir ./downloads
```

**With curl:**

```bash
# Create a release
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/releases \
  -d '{
    "tag_name": "v1.0.0",
    "name": "v1.0.0",
    "body": "## Changelog\n- Feature A\n- Bug fix B",
    "draft": false,
    "prerelease": false,
    "generate_release_notes": true
  }'

# List releases
curl -s \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/releases \
  | python -c "
import sys, json
for r in json.load(sys.stdin):
    tag = r.get('tag_name', 'no tag')
    print(f\"  {tag:15}  {r['name']:30}  {'draft' if r['draft'] else 'published'}\")"

# Upload a release asset (binary file)
RELEASE_ID=<id_from_create_response>
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Content-Type: application/octet-stream" \
  "https://uploads.github.com/repos/$OWNER/$REPO/releases/$RELEASE_ID/assets?name=binary-amd64" \
  --data-binary @./dist/binary-amd64
```

## 9. GitHub Actions Workflows

**With gh:**

```bash
gh workflow list
gh run list --limit 10
gh run view <RUN_ID>
gh run view <RUN_ID> --log-failed
gh run rerun <RUN_ID>
gh run rerun <RUN_ID> --failed
gh workflow run ci.yml --ref main
gh workflow run deploy.yml -f environment=staging
```

**With curl:**

```bash
# List workflows
curl -s \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/actions/workflows \
  | python -c "
import sys, json
for w in json.load(sys.stdin)['workflows']:
    print(f\"  {w['id']:10}  {w['name']:30}  {w['state']}\")"

# List recent runs
curl -s \
  -H "Authorization: token $GITHUB_TOKEN" \
  "https://api.github.com/repos/$OWNER/$REPO/actions/runs?per_page=10" \
  | python -c "
import sys, json
for r in json.load(sys.stdin)['workflow_runs']:
    print(f\"  Run {r['id']}  {r['name']:30}  {r['conclusion'] or r['status']}\")"

# Download failed run logs
RUN_ID=<run_id>
curl -s -L \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/actions/runs/$RUN_ID/logs \
  -o /tmp/ci-logs.zip
cd /tmp && unzip -o ci-logs.zip -d ci-logs

# Re-run a failed workflow
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/actions/runs/$RUN_ID/rerun

# Re-run only failed jobs
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/actions/runs/$RUN_ID/rerun-failed-jobs

# Trigger a workflow manually (workflow_dispatch)
WORKFLOW_ID=<workflow_id_or_filename>
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/actions/workflows/$WORKFLOW_ID/dispatches \
  -d '{"ref": "main", "inputs": {"environment": "staging"}}'
```

## 10. Gists

**With gh:**

```bash
gh gist create script.py --public --desc "Useful script"
gh gist list
```

**With curl:**

```bash
# Create a gist
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/gists \
  -d '{
    "description": "Useful script",
    "public": true,
    "files": {
      "script.py": {"content": "print(\"hello\")"}
    }
  }'

# List your gists
curl -s \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/gists \
  | python -c "
import sys, json
for g in json.load(sys.stdin):
    files = ', '.join(g['files'].keys())
    print(f\"  {g['id']}  {g['description'] or '(no desc)':40}  {files}\")"
```

## Quick Reference Table

| Action | gh | git + curl |
|--------|-----|-----------|
| Clone | `gh repo clone o/r` | `git clone https://github.com/o/r.git` |
| Create repo | `gh repo create name --public` | `curl POST /user/repos` |
| Fork | `gh repo fork o/r --clone` | `curl POST /repos/o/r/forks` + `git clone` |
| Repo info | `gh repo view o/r` | `curl GET /repos/o/r` |
| Edit settings | `gh repo edit --...` | `curl PATCH /repos/o/r` |
| Create release | `gh release create v1.0` | `curl POST /repos/o/r/releases` |
| List workflows | `gh workflow list` | `curl GET /repos/o/r/actions/workflows` |
| Rerun CI | `gh run rerun ID` | `curl POST /repos/o/r/actions/runs/ID/rerun` |
| Set secret | `gh secret set KEY` | `curl PUT /repos/o/r/actions/secrets/KEY` (+ encryption) |
