# Axiumine shared configuration

## AI pull request review (PR-Agent)

[`.github/workflows/pr-agent.yml`](.github/workflows/pr-agent.yml) is a reusable workflow that runs the
open-source [PR-Agent](https://github.com/The-PR-Agent/pr-agent) on self-hosted runners labelled
`pr-agent`, against a self-hosted model behind an OpenAI-compatible API. It does not use GitHub-hosted
runners or any paid model API.

To add it to a repository, copy [`workflow-templates/pr-agent.yml`](workflow-templates/pr-agent.yml) to
`.github/workflows/pr-agent.yml`, or pick "PR-Agent review" under *Actions → New workflow*.

### Settings

Set them once on the organization (visibility "All repositories"): on the Team plan they reach public and
private repositories alike. A repository can override one with its own.

- Variable `PR_AGENT_ENABLED`: `true` to switch reviews on. Anything else skips the job.
- Variable `PR_AGENT_MODEL`: model name with the `openai/` prefix, for example `openai/<model>`.
- Variable `PR_AGENT_MAX_TOKENS` (optional, default `24000`): tokens sent to the model. Keep it well below
  the context window of the served model, so that the answer fits too.
- Variable `PR_AGENT_PUBLISH` (optional, default `true`): `false` for a dry run that posts nothing.
- Secret `PR_AGENT_API_BASE`: base URL of the model API, ending in `/v1`.
- Secret `PR_AGENT_API_KEY`: its bearer token.
- Secret `PR_AGENT_CA_CERT` (optional): PEM of the private CA that signed the model API's certificate.

Keep addresses in the secret, never in a file: these repositories are public.

A repository that calls the workflow passes the three secrets by name, as the template does.

### What runs

- A review when a person opens, reopens or marks ready a pull request from a branch of the same repository.
- Commands in a pull request comment (`/review`, `/describe`, `/ask <question>`), from owners, members and
  collaborators only. This is also how a pull request from a fork gets reviewed.
- Nothing for bots (Dependabot included), drafts, or strangers' comments.
