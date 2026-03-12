# Shipping Room

Purpose: Deployment, CI/CD, release management, and infrastructure. This is where code leaves your machine and goes somewhere that matters.

## Workflow

1. **Pre-deploy checks.** Verify tests pass, review is done, nothing is obviously broken.
2. **Configure.** Set up environment variables, infrastructure, secrets, and deployment targets.
3. **Deploy.** Push to the target environment. Use automated pipelines where possible.
4. **Verify.** Confirm the deployment worked. Check health endpoints, smoke test core flows.
5. **Monitor.** Watch for errors and performance regressions in the first hours after deploy.

## Shipping Sub-Task Routing

| Shipping Task | Skills to Load | Focus On |
|---------------|----------------|----------|
| Set up CI/CD pipeline | skills/devops/context.md | Build steps, test steps, deploy steps, secrets |
| Write Dockerfile | skills/devops/context.md | Base image, layers, security, size |
| Configure environments | skills/devops/context.md | Env vars, secrets, feature flags |
| Cut a release | skills/devops/context.md | Versioning, changelog, tagging |
| Set up monitoring | skills/devops/context.md | Health checks, error tracking, alerting |
| Domain/DNS setup | skills/devops/context.md | Records, SSL, CDN |
| Database migration (prod) | skills/devops/context.md, skills/database/context.md | Backup, rollback plan, zero-downtime |

## Pre-Deploy Checklist

Run through this before every deployment to a production or staging environment.

- [ ] All tests pass in CI
- [ ] Code has been reviewed
- [ ] No pending migrations that could break things (check for destructive schema changes)
- [ ] Environment variables are set in the target environment
- [ ] Secrets are configured and not hardcoded
- [ ] Feature flags are set correctly for the target environment
- [ ] Database backup exists (if deploying schema changes)
- [ ] Rollback plan is documented (how do you undo this if it breaks?)
- [ ] Stakeholders are notified (if user-facing changes)

## Release Checklist

When cutting a versioned release:

- [ ] Version number is bumped following semver (major.minor.patch)
- [ ] Changelog is updated with user-facing changes
- [ ] Git tag is created matching the version
- [ ] Release notes are written in plain language (what changed, what to watch for)
- [ ] Build artifacts are generated and stored
- [ ] Deployment to production is triggered or scheduled

## Versioning Guide

Use semantic versioning unless the project has its own convention:

- **Patch** (1.0.X): Bug fixes, dependency updates, no behavior changes.
- **Minor** (1.X.0): New features that are backward compatible. Nothing breaks.
- **Major** (X.0.0): Breaking changes. Something that used to work now works differently or does not work.

For pre-1.0 projects, anything goes. Just increment minor for features and patch for fixes.

## Rollback Plan Template

Every production deploy should have a rollback plan, even if it is "revert the last commit and redeploy."

```
### Rollback Plan: {deployment description}
**Deploy date:** YYYY-MM-DD
**Rollback trigger:** What would cause us to roll back (error rate spike, feature broken, etc.)
**Rollback steps:**
1. {Step 1}
2. {Step 2}
3. {Step 3}
**Data considerations:** Does rolling back affect any data that was written? (migrations, user data, etc.)
**Estimated rollback time:** How long from "something is wrong" to "we are back to the old version"
```

## Output

Shipping artifacts go to `output/releases/`:

```
output/releases/{YYYY-MM-DD}-{short-descriptor}.md
```

Examples:
- `output/releases/2026-03-12-v1.2.0-release-notes.md`
- `output/releases/2026-03-12-ci-pipeline-config.md`
- `output/releases/2026-03-12-production-deploy-plan.md`

Actual infrastructure files (Dockerfiles, CI configs, scripts) go into the project source tree where they belong.

## Common Mistakes

- Deploying on Friday afternoon. Do not do this unless you enjoy weekend debugging.
- Deploying without a rollback plan. The time to figure out how to undo a deploy is before the deploy, not during the incident.
- Hardcoding environment-specific values. If it changes between environments, it goes in an environment variable.
- Skipping the smoke test. "The CI passed" is not the same as "the app works in production."
- Making the first deploy to production. Always deploy to a staging or preview environment first.
