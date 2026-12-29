---
name: renovate-repair
description: Repair red Renovate pull requests
on:
  bots: ["renovate[bot]", "renovate-repair[bot]"]
  workflow_run:
    workflows: ["ci"]
    types: [completed]
    branches: ["renovate/**"]
if: ${{ github.event.workflow_run.conclusion == 'failure' }}
concurrency:
  group: "gh-aw-${{ github.workflow }}-${{ github.event.workflow_run.head_branch || github.run_id }}-${{ github.event.workflow_run.conclusion }}"
  cancel-in-progress: true
permissions:
  contents: read
  issues: read
  pull-requests: read
  actions: read
# Mirror the tool setup of the CI so that the agent can reproduce the build in its sandbox: deck is a Go binary that the runner image does not bring, CI installs it with kong/setup-deck. Same action and version as in ci.yml.
pre-agent-steps:
  - name: Install deck
    uses: kong/setup-deck@v1
timeout-minutes: 30
max-ai-credits: 600
engine:
  id: claude
  model-catalog: false
  env:
    ANTHROPIC_BASE_URL: https://router.eu.requesty.ai
network:
  allowed:
    - java
tools:
  bash:
    - "mvn:*"
    - "deck:*"
skills:
  - jonashackt/renovate-repair/skills/dependency-upgrade-repair@v0.1
imports:
  - uses: jonashackt/renovate-repair/shared/renovate-repair.md@v0.1
    with:
      stack: maven
      migrations: majors
      build_cmd: mvn clean verify --file weatherbackend/pom.xml --batch-mode --no-transfer-progress
      app_description: a Spring Boot Maven application whose build generates a Kong config with the deck CLI
      protected_excludes: ["/weatherbackend/pom.xml"]
---

# Renovate repair

Repair the failing Renovate pull request as described in the imported instructions.
