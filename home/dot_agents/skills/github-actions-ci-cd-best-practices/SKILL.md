---
name: github-actions-ci-cd-best-practices
description: |
  Comprehensive guidance for designing secure, efficient, and reliable
  GitHub Actions CI/CD workflows. Covers workflow structure, jobs, steps,
  permissions, secret management, caching, matrix strategies, testing,
  deployment strategies, troubleshooting, and optimization.
tags:
  - ci-cd
  - github-actions
  - security
  - performance
---

# GitHub Actions CI/CD Best Practices (Skill)

## Purpose

This skill covers generating, reviewing, and improving workflows. It focuses on security, performance, reliability, and common CI/CD patterns used by engineering teams.

## When to use this skill

- Designing new workflow files under `.github/workflows/`.
- Requesting a review or checklist for existing workflows and workflows stored in the repository.
- Explaining minimal `permissions` for `GITHUB_TOKEN` for a specific task (e.g., publish packages, update PRs).
- Needing examples for OIDC, `GITHUB_TOKEN` hardening, caching, matrix, testing, or deployment patterns.
- Suggesting `actions/cache` keys and `restore-keys` patterns for caching for package managers and monorepos.

## What this skill provides

- Recommendations for workflow structure and naming conventions.
- Job-level guidance (`runs-on`, `needs`, `outputs`, `if`).
- Step-level guidance (pin `uses` to a tag or SHA, descriptive `name`,
  secure `env` usage).
- Security best practices: secrets management, OIDC for cloud auth,
  least-privilege `GITHUB_TOKEN`, secret scanning, and image signing.
- Performance and optimization: caching (NuGet, npm, pip), matrix
  parallelization, shallow checkouts, and artifact usage.
- Testing guidance: unit, integration, E2E, and performance testing with
  reporting and artifact uploads.
- Deployment patterns: staging, production protections, canary, blue/green,
  feature flags, and rollback/runbook recommendations.
- Troubleshooting and remediation steps for common CI issues.

## Outputs

- Human-readable YAML workflow snippets and suggested edits (diffs).
- Security rationale and configuration examples (OIDC, secrets, token
  permissions).
- Troubleshooting steps, checklists, and example shell/CLI commands.

## Examples

- Generate a .NET build-and-test workflow using `fetch-depth: 1`,
  NuGet caching via `actions/cache@v3`, a unit test job that uploads
  JUnit/NUnit test results and code coverage, and a gated deploy-to-
  staging job that uses `environment` protections and required reviewers.
- Review an existing workflow and flag insecure `uses` references (e.g.,
  `main` or `latest`), missing `permissions`, or referenced but undeclared
  secrets.

## Quick Checklist

- Workflow: `name`, appropriate `on` triggers, `concurrency`, and
  least-privilege `permissions` at workflow or job level.
- Jobs: clear `name`, correct `runs-on`, well-defined `needs`, and
  `outputs` for passing artifacts between jobs.
- Steps: pin `uses` to a tag or SHA, use descriptive `name` fields,
  avoid printing secrets, and scope `env` variables properly.
- Security: store sensitive values in GitHub Secrets or environment
  secrets, prefer OIDC for cloud providers, and restrict `GITHUB_TOKEN`.
- Caching: use `actions/cache@v3` with `hashFiles`-based keys and
  `restore-keys` fallbacks; scope caches per package manager and
  workspace subpath in monorepos.
- Testing: run unit tests on every push/PR; run integration tests after
  unit tests; run E2E tests against staging; upload test reports,
  coverage, screenshots, and videos as artifacts.
- Deployment: use `environment` protections and manual approvals for
  production; keep versioned artifacts and image signatures for
  reliable rollbacks.

## Troubleshooting pointers

- Workflow not triggering: check `on` filters, `paths`, branch filters,
  and `if` conditions; examine workflow dispatch inputs when used.
- Permissions errors: verify `permissions` block at workflow or job
  level and check environment secret approval state for protected
  environments.
- Cache misses: validate `path` and `key`, ensure `hashFiles` targets the
  correct lockfile, and use lookup-only mode to debug keys.
- Long-running runs: profile job steps, add caching, parallelize with
  `strategy.matrix`, and consider self-hosted runners for heavy workloads.
- Flaky tests: isolate tests, use containerized `services` for dependencies,
  add robust waits/retries, and collect failure artifacts for debugging.

## Implementation notes

When generating workflows, prefer pinned action versions (tag or SHA),
use `fetch-depth: 1` for `actions/checkout` unless full history is
required, scope caches narrowly, and minimize `GITHUB_TOKEN` privileges.
