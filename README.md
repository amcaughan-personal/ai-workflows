# ai-workflows

AI agents that run on their own, on a schedule or when something happens, as jobs on Kubernetes.

> **Planned.** There are no workflows here yet, only the repo's setup. The parts it builds on
> exist and work: see [What it builds on](#what-it-builds-on).

## The idea

A workflow is a narrow job for a small agent: read some files, work something out, write the
result. Each one brings its own task and owns its own AWS resources, so it can be added, changed
or removed without touching the others.

```
schedule or event ──► Job on eks-platform ──► agent (self-hosted-ai's runner) ──► results in S3
                                                 │
                                                 └─► model: Bedrock first, then an open model
                                                     on a GPU node that exists only while it runs
```

- **Any model.** A task never names where its model runs, so moving from Bedrock to a
  self-hosted model is a setting, not a rewrite.
- **Little to go wrong.** The agent can only list, read and write files in one S3 prefix. Nothing a
  model writes is run as a command, and each job's AWS role limits it further.
- **Nothing left running.** Jobs start when there's work, and their nodes go when it's done.

## What it builds on

| Repository | What it provides |
|---|---|
| [self-hosted-ai](https://github.com/amcaughan-personal/self-hosted-ai) | The agent and its container image, the model catalog, and a [drill](https://github.com/amcaughan-personal/self-hosted-ai/blob/main/docs/tasks.md) that compares models on the same tasks |
| [eks-platform](https://github.com/amcaughan-personal/eks-platform) | The cluster: a namespace and budget for this repo, nodes on demand, and AWS roles for its pods |

## Roadmap

1. A first workflow, as a Job using a model on Bedrock.
2. The same workflow with a model server beside it in the pod, on a GPU node.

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
