# GitHub Actions Skills

## Workflow Structure
- Workflows live in `.github/workflows/*.yml`. Triggered by events: `push`, `pull_request`, `schedule`, `workflow_dispatch` (manual).
- Jobs run in parallel by default. Use `needs: [build]` to create dependencies.
- Steps run sequentially within a job. Each step is an action or shell command.
- Matrix strategies run a job across multiple configurations:
  ```yaml
  strategy:
    matrix:
      node-version: [18, 20, 22]
      os: [ubuntu-latest, windows-latest]
  ```

## Caching
- `actions/cache` for general caching. Key by lockfile hash: `key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}`.
- Tool-specific caching is simpler: `uses: actions/setup-node@v4` with `cache: 'npm'` handles it automatically.
- Cache is scoped to the branch; PRs can read caches from the base branch.
- Cache size limit: 10GB per repo. Least recently used entries are evicted.

## Secrets and Security
- Repository secrets: Settings > Secrets. Access as `${{ secrets.MY_SECRET }}`.
- Environment secrets: scoped to deployment environments (staging, production) with approval rules.
- OIDC for cloud: use `aws-actions/configure-aws-credentials` with `role-to-assume` instead of storing long-lived keys.
- Never echo secrets or pass them as command arguments (visible in logs). Use env vars or file-based input.
- Pin third-party actions to a full SHA, not a tag: `uses: actions/checkout@a1b2c3d4` prevents supply-chain attacks.

## Reusable Workflows and Composite Actions
- **Reusable workflows**: `on: workflow_call` with inputs/secrets. Called with `uses: ./.github/workflows/deploy.yml`.
- **Composite actions**: bundle multiple steps into a single action in `action.yml`. Good for repeated step sequences.
- Use reusable workflows for complete job definitions (lint, test, deploy). Use composite actions for step-level reuse.

## Common Pipeline Patterns
- **Lint-test-deploy**: lint and test in parallel, deploy only after both pass and only on main.
  ```yaml
  jobs:
    lint:
      runs-on: ubuntu-latest
      steps: [...]
    test:
      runs-on: ubuntu-latest
      steps: [...]
    deploy:
      needs: [lint, test]
      if: github.ref == 'refs/heads/main'
      steps: [...]
  ```
- **PR preview deployments**: trigger on `pull_request`, deploy to preview URL, comment URL on PR.
- **Scheduled jobs**: `schedule: [{ cron: '0 6 * * 1' }]` for weekly Monday 6am UTC. Always add `workflow_dispatch` too for manual runs.
- **Release automation**: trigger on tag push (`tags: ['v*']`), build artifacts, create GitHub release.

## Path Filters
- Skip unnecessary runs: `paths: ['src/**', 'package.json']` only triggers when matching files change.
- `paths-ignore: ['docs/**', '*.md']` skips for doc-only changes.
- Combine with `branches` to target specific branches.

## Debugging
- Enable debug logging: set secret `ACTIONS_STEP_DEBUG=true`.
- `act` (https://github.com/nektos/act) runs workflows locally in Docker -- fast iteration.
- Step outputs: `echo "key=value" >> $GITHUB_OUTPUT`, access as `${{ steps.step-id.outputs.key }}`.
- Use `continue-on-error: true` to let non-critical steps fail without failing the job.
- Upload artifacts for debugging: `actions/upload-artifact` to save logs, screenshots, coverage reports.

## Performance
- Run independent jobs in parallel (lint, test, type-check as separate jobs).
- `fail-fast: true` (default) in matrix: stops other matrix jobs when one fails. Set `false` to see all failures.
- Use `concurrency: { group: ${{ github.ref }}, cancel-in-progress: true }` to cancel outdated runs on the same branch.
- Self-hosted runners for heavy builds or private network access. Label runners and target with `runs-on`.

## Common Mistakes
- Not pinning action versions: `uses: actions/checkout@v4` can break when v4 is updated. Pin to SHA for critical workflows.
- Secrets leaking in logs: a `${{ secrets.TOKEN }}` in an `echo` or `run` argument is visible. Use `add-mask` or environment variables.
- Running everything serially when jobs are independent -- wastes minutes.
- Not using path filters: every push triggers every workflow even for unrelated changes.
- Forgetting `permissions` key: default token permissions are broad. Set `permissions: { contents: read }` explicitly.
- Not caching dependencies: every run installs from scratch, wasting 1-3 minutes per job.
