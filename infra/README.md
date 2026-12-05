# Deployment

Two tiers, deployed separately. The split exists because the sandbox has
different isolation requirements from everything else.

## Application tier — managed PaaS

| Component | Host |
|---|---|
| Dashboard (`sdlc-ui`) | Vercel |
| API (`sdlc-admin`) | Railway or Render |
| Postgres | Neon |
| Redis | Upstash |
| Artifacts | Cloudflare R2 or S3 |

Standard twelve-factor deploys. Nothing here executes untrusted code.
The Render API service builds the `sdlc-admin` workspace; its build filter
ignores frontend-only changes under `sdlc-ui/` so they do not trigger an API
autodeploy. Render still checks out the repository; the frontend is deployed
separately on Vercel.

## Sandbox tier — Docker on an isolated worker

Verified runs use the Docker driver and a reachable Docker daemon. The worker
host clones repositories, runs the agent and pushes branches; repository-supplied
build and test commands run in a restricted Docker container. The API and agent
credentials are not passed into that container.

The worker can run on a dedicated Docker host or on the GitHub-hosted runner
configured below. Render's standard service does not provide a Docker daemon.

### GitHub Actions hosted worker

The repository includes
[`.github/workflows/sdlc-worker.yml`](../.github/workflows/sdlc-worker.yml).
When enabled, the API transactionally queues the fix and a dispatch job. The
normal API/worker process dispatches the workflow; the GitHub-hosted runner
claims only that fix job, handles its retries, and uses its available Docker
daemon. The Render worker must remain active to process dispatch jobs, but it
will not claim `fix_run` jobs while this integration is enabled.

Configure these environment variables on the API/worker service:

| Variable | Value |
|---|---|
| `GITHUB_ACTIONS_WORKER_ENABLED` | `true` |
| `GITHUB_ACTIONS_WORKER_REPOSITORY` | `ReddyUgesh-Fullstack/SDLC-Agents` |
| `GITHUB_ACTIONS_WORKER_WORKFLOW` | `sdlc-worker.yml` (default) |
| `GITHUB_ACTIONS_WORKER_REF` | Branch containing the workflow (default `main`) |
| `GITHUB_ACTIONS_WORKER_TOKEN` | Fine-grained token scoped to the worker repository with **Actions: write** |
| `GITHUB_ACTIONS_WORKER_START_TIMEOUT_SECONDS` | Fail a queued run if no hosted runner claims it (default 900 seconds) |

Keep the API's integrated worker enabled, or run `npm run worker` as a separate
Render worker service. Without that process, queued dispatch jobs will not run.
If GitHub accepts a dispatch but no runner claims the job within the timeout,
the run is marked failed with an Actions/billing diagnostic instead of staying
queued indefinitely. Stopped runners are recovered and redispatched only when
the fix has not started; inspect the repository branch before retrying a run
that had already begun.

In `ReddyUgesh-Fullstack/SDLC-Agents` → **Settings → Secrets and variables →
Actions**, add the following. These are for the worker repository, not the
target repositories being fixed. Use the same database and encryption key ring
as the API so stored connections can be read.

| GitHub Actions secret | Purpose |
|---|---|
| `SDLC_DATABASE_URL` | Same Neon connection string used by the API |
| `SDLC_SECURITY_ENCRYPTION_KEY` | Same current encryption key used by the API |
| `SDLC_SECURITY_JWT_SECRET` | Same JWT signing key used by the API |
| `SDLC_SECURITY_PREVIOUS_ENCRYPTION_KEYS` | Optional previous key ring, if configured |
| `SDLC_GITHUB_OAUTH_CLIENT_SECRET` | If configured on the API |
| `SDLC_GITHUB_APP_PRIVATE_KEY` | If GitHub App access is configured |
| `SDLC_AZURE_DEVOPS_OAUTH_CLIENT_SECRET` | If Azure Boards access is configured |
| `SDLC_ATLASSIAN_OAUTH_CLIENT_SECRET` | If Jira access is configured |
| `SDLC_ANTHROPIC_API_KEY` | If using Anthropic models |
| `SDLC_AZURE_OPENAI_API_KEY` | If using Azure OpenAI |
| `SDLC_OPENAI_COMPATIBLE_API_KEY` | If using an OpenAI-compatible provider (for example NVIDIA) |

Add matching non-secret Actions **variables** for the settings you use:
`SDLC_APP_PUBLIC_URL`; `SDLC_GITHUB_OAUTH_CLIENT_ID`, `SDLC_GITHUB_APP_ID`,
`SDLC_GITHUB_APP_SLUG`, `SDLC_AZURE_DEVOPS_OAUTH_*`,
`SDLC_ATLASSIAN_OAUTH_CLIENT_ID`; the model/provider settings (`SDLC_ANTHROPIC_MODEL`, `SDLC_AZURE_OPENAI_*`,
`SDLC_OPENAI_COMPATIBLE_*`, `SDLC_AGENT_CHAT_MODEL`, `SDLC_AGENT_FIX_MODEL`);
and any customized run/sandbox limits (`SDLC_RUN_*`, `SDLC_SANDBOX_*`,
`SDLC_JOB_BACKOFF_*`, `SDLC_WORKER_LEASE_SECONDS`). Defaults in the workflow
match the application defaults; if you change limits or the lease on Render,
set the same values here. Set only the provider configuration you use. Set
`SDLC_APP_PUBLIC_URL` to `https://sdlc-agents.onrender.com` (the workflow uses
this as its fallback).

NVIDIA models use the `OPENAI_COMPATIBLE_*` settings and appear in chat as
`oc:<model>`. Set `SDLC_AGENT_CHAT_MODEL` or `SDLC_AGENT_FIX_MODEL` to the exact
picker ID to choose a default. Replace any legacy `hf:` model ID with a
supported picker ID. In chat, the selected model ID routes each request to its
provider and credentials.

GitHub charges Actions usage to the repository hosting this workflow, not to
the target project repository. Included minutes and public-repository pricing
depend on the account plan. The runner's Docker sandbox permits outbound
network access for dependency installation; repository code can therefore
reach the internet, although application credentials are not mounted into the
sandbox. Use an egress-allowlisting proxy for stronger isolation.

### Fly Machines (future option)

**Design target, not a working driver.** The current Fly driver is an
unimplemented stub. Verified runs currently require the Docker driver and a
reachable Docker daemon on an appropriately isolated worker host.
Staging and production reject edit-only fallback and require at least one
configured build, lint or test command. Do not select Fly for a production run.

Runs execute repository-supplied build scripts and test suites. That code is
untrusted, so it does **not** run next to the API process on a shared PaaS host —
a malicious `postinstall` hook would then be a neighbour of the API's credentials.

The planned Fly worker would call the Fly Machines API to create a Firecracker
microVM per run and destroy it afterwards:

```
POST   /v1/apps/{app}/machines                  create + start
POST   /v1/apps/{app}/machines/{id}/exec        run a command
DELETE /v1/apps/{app}/machines/{id}?force=true  destroy
```

Constraints that must hold for every machine:

- `restart.policy = "no"` — a crashed run must not silently restart
- `auto_destroy = true` — defence against leaked machines
- `services = []` — no inbound listeners
- no outbound egress by default; when a run needs it, route through an
  allowlisting proxy rather than opening the machine to the internet
- no GitHub token, Anthropic key, or database URL in the machine's environment

The host performs the clone and the push. The sandbox only ever sees a working
tree, which is what keeps credentials out of reach of repository code.

If the workload later outgrows Fly, `SandboxDriver` is the only seam that changes —
an ECS Fargate implementation slots in behind the same interface.

## Delivery and operations

The project lifecycle UI and authenticated evidence APIs record externally
reported releases, deployments, rollbacks and health observations. Separately,
the approved delivery integration dispatches a repository-owned GitHub Actions
workflow for `deploy`, `rollback` or `health_check`, and refreshes its correlated
provider run. It does not contain cloud-specific provisioning or deployment code.
A reported workflow success is not independently verified production health.

### Configure approved delivery

1. Copy [the workflow example](./sdlc-delivery.example.yml) into the target
   repository's `.github/workflows/sdlc-delivery.yml`. It is an example, not an
   automatically installed workflow.
2. Implement that repository's `.sdlc/delivery.sh` adapter. It receives operation,
   environment, version and immutable target SHA as quoted arguments. It must
   execute the real deployment/rollback or live health check and exit nonzero on
   failure. The example intentionally fails until this adapter exists.
3. Configure GitHub environments with required reviewers, trusted deployment
   branches and least-privilege cloud credentials/OIDC. The API does not create
   these protections. Keep workflow changes protected and review all adapter code.
4. On the project's lifecycle page, a Super admin saves the workflow filename/ID
   and allowed environment names. The connected GitHub OAuth account needs repo
   access and permission to dispatch Actions (fine-grained credentials need
   Actions write access).
5. Request the operation, environment, version and full 40-character target SHA.
   The commit must already be on the project's base-branch history, including
   older commits for rollback. Request creation performs read-only provider calls.
6. A Super admin reviews the exact request and selects **Approve and dispatch**.
   This may incur Actions/cloud charges and change live resources. The trusted
   workflow runs from the project base branch, not the agent's feature branch.
7. Refresh workflow status or open the linked GitHub run. GitHub environment
   approval is separate from application approval.

The workflow contract requires the six `sdlc_*` inputs in the example, the exact
`run-name: SDLC ${{ inputs.sdlc_action_id }}`, and the workflow-revision guard.
Input values must not be interpolated into shell source. The example passes them
through environment variables and quoted arguments, checks out the pinned target
commit without persisted Git credentials, and serializes jobs per environment.
Adapt OIDC permissions and cloud commands to your own provider; do not copy
secrets into SDLC Agent or the example.

Configuration/base-branch changes invalidate pending approvals. Each request can
be dispatched only once, including concurrent approval attempts. Definitive
provider rejection is recorded as cancelled with `dispatch_rejected`. Network
failures, missing run IDs or crashes leave an uncertain request; no automatic
retry is attempted, and further delivery to that environment is blocked.
Refresh can reconcile a uniquely correlated run among the latest 100 results.
If no correlated run can be found, an operator must investigate Actions and
reconcile the stored request before proceeding; never blindly redispatch.

The client uses GitHub REST API version `2026-03-10`, whose workflow-dispatch
response includes the run ID. Earlier/ambiguous responses fail closed rather
than guessing the latest run. Azure Repos delivery and scheduled probes are not
implemented; Azure PR review updates remain supported.

## Secrets

| Secret | Held by | Never reaches |
|---|---|---|
| `GITHUB_APP_PRIVATE_KEY` | API + worker host | sandbox |
| Model provider keys | worker host | sandbox |
| `DATABASE_URL` | API + worker host | sandbox |
| `GITHUB_ACTIONS_WORKER_TOKEN` | API/Render worker | sandbox |

## Pre-production checklist

- [ ] `ENVIRONMENT` is not `development` (the dev auth stub fails closed, but do not rely on that alone)
- [ ] Branch protection on every onboarded repo's default branch
- [ ] Repository credentials use least privilege; enable Actions write only where approved delivery dispatch is required
- [ ] Per-run token budget and wall-clock limit enforced, with an operator kill switch
- [ ] Secret scanning gates every push
- [ ] Audit log shipped off-box and retained
- [ ] Database backups with a tested restore
