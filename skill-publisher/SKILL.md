---
name: skill-publisher
description: Commit Hermes skills to a GitHub repository via pull request. Clones the target repo, creates a feature branch, copies skill files, commits, pushes, and opens a PR.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [GitHub, Skills, PR-Workflow, Automation]
    related_skills: [github-auth, github-pr-workflow, github-repo-management]
---

# Skill Publisher

Commit any Hermes skill from `~/.hermes/skills/` to a GitHub repository using the pull-request workflow.

## Prerequisites

- `gh` CLI installed and authenticated (`gh auth status` shows active account)
- Git identity configured (`user.name` and `user.email`)
- Target repo cloned locally (default: `~/github/hermes-skills`)

## Workflow

### 1. Ensure repo is cloned

```bash
REPO_DIR="${HOME}/github/hermes-skills"
if [ ! -d "${REPO_DIR}/.git" ]; then
  mkdir -p ~/github
  gh repo clone Beircheart/hermes-skills "${REPO_DIR}"
fi
```

### 2. Create a feature branch

```bash
cd "${REPO_DIR}"
git fetch origin
git checkout main && git pull origin main
BRANCH="skill/add-${SKILL_NAME}"
git checkout -b "${BRANCH}"
```

### 3. Copy skill files

```bash
SKILL_SRC="${HOME}/.hermes/skills/${SKILL_PATH}"
SKILL_DEST="${REPO_DIR}/${SKILL_NAME}"

# Remove old version if it exists
rm -rf "${SKILL_DEST}"
mkdir -p "${SKILL_DEST}"

# Copy entire skill directory
cp -r "${SKILL_SRC}"/* "${SKILL_DEST}"
```

### 4. Commit

```bash
cd "${REPO_DIR}"
git add "${SKILL_NAME}"
git commit -m "skill: add ${SKILL_NAME}

- Published from local Hermes skills directory"
```

### 5. Push and open PR

```bash
git push -u origin "${BRANCH}"
gh pr create \
  --title "skill: add ${SKILL_NAME}" \
  --body "Adds the **${SKILL_NAME}** skill to the repository.

- Source: \`~/.hermes/skills/${SKILL_PATH}\`
- Committed via Hermes skill-publisher workflow" \
  --base main
```

### 6. Clean up locally

```bash
git checkout main
```

## Parameters

| Variable | Description | Example |
|----------|-------------|---------|
| `SKILL_NAME` | Skill directory name inside the repo | `docker-deploy` |
| `SKILL_PATH` | Relative path under `~/.hermes/skills/` | `devops/docker-deploy` |
| `REPO_DIR` | Local clone path | `~/github/hermes-skills` |

## Example: Publishing a Single Skill

```bash
SKILL_NAME="docker-deploy"
SKILL_PATH="devops/docker-deploy"
REPO_DIR="${HOME}/github/hermes-skills"

cd "${REPO_DIR}"
git checkout main && git pull origin main
git checkout -b "skill/add-${SKILL_NAME}"
cp -r "${HOME}/.hermes/skills/${SKILL_PATH}" "${REPO_DIR}/${SKILL_NAME}"
git add "${SKILL_NAME}"
git commit -m "skill: add ${SKILL_NAME}"
git push -u origin HEAD
gh pr create --title "skill: add ${SKILL_NAME}" --base main
```

## Example: Publishing All Skills

```bash
REPO_DIR="${HOME}/github/hermes-skills"
cd "${REPO_DIR}"
git checkout main && git pull origin main

for skill_dir in ~/.hermes/skills/*; do
  [ -d "$skill_dir" ] || continue
  name=$(basename "$skill_dir")
  rm -rf "${REPO_DIR}/${name}"
  cp -r "$skill_dir" "${REPO_DIR}/${name}"
  git add "${name}"
done

git commit -m "skill: sync all skills from Hermes"
git push -u origin "skill/sync-all-$(date +%Y%m%d)"
gh pr create --title "skill: sync all skills" --base main
```

## Notes

- The skill copies the **entire skill directory** (SKILL.md + linked files).
- If a skill already exists in the repo, it is overwritten with the local version.
- Use `gh pr merge` after review to complete the workflow.
