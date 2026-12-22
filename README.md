# repo-name

One or two sentences: what this is, and why it exists.

## Usage

The shortest path from a fresh clone to seeing it work: what to install, what to run, what
you should see.

## Development

How to test a change, and anything surprising about how it's put together.

## Development environment

Open the repo in its dev container (VS Code: *Reopen in Container*). It's the org's base
image (Ubuntu, AWS CLI, [mise](https://mise.jdx.dev)) plus the tools listed in
`.tool-versions`; add tools there as the repo needs them. Python projects also set
`.python-version`.

The container has no AWS access by default. If the project needs it, uncomment the `mounts`
line in `.devcontainer/devcontainer.json`.

## Checks

Every pull request runs the org's shared security scan: leaked secrets (gitleaks),
vulnerable dependencies (Trivy), workflow problems (actionlint) and infrastructure
misconfigurations such as in the dev container's Dockerfile (Checkov).

`pre-commit install` adds the same secret check to every local commit.

AI agents get their instructions from [AGENTS.md](AGENTS.md).
