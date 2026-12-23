# agentify-template-restaurant-booking

**Restaurant booking and menu helper.** Guests share the chat link when they plan a group dinner.

| | |
| --- | --- |
| Framework | OpenClaw (descriptor `openclaw`) |
| Channels | Telegram, Website chat |
| Runs on | Amazon Bedrock AgentCore, in your own AWS account |
| Suggested model | Claude Haiku 4.5 on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) |

Create it from https://agentify.fyi/templates/restaurant-booking

## What you will be asked

When you create the project, Agentify asks for:

- Restaurant name
- Opening hours
- Menu highlights
- Max party size
- Phone number

Agentify writes your answers into the agent's system prompt. The prompt is not
in this repository: `prompts/system.md` is a generic placeholder.

## Suggested model

Claude Haiku 4.5 on Amazon Bedrock on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`), through Agentify's reserved
`bedrock-default` binding. Pick another model in Agentify; the code does not change.

## Deploy with Agentify

1. Open https://agentify.fyi/templates/restaurant-booking and sign in.
2. Click **Use this template** and answer the questions above. Agentify makes your
   own copy of this repository and creates the project with the prompt filled in.
3. Deploy. Later pushes to `main` deploy again.

## No keys or secrets

This repository holds no keys, tokens, account ids or secrets, and no `.env`
file. Add credentials in Agentify; they stay in its secret store and reach the
agent as environment variables. The `no-secrets` workflow runs gitleaks on
every push and pull request and fails if anything looks like a key.

## How the agent works

An OpenClaw agent scaffolded by Agentify.

### How it fits together

OpenClaw is a Node application that serves an OpenAI-compatible API from its
gateway. It is not a Python library, so this image copies the application out
of the official container image (`ghcr.io/openclaw/openclaw:2026.8.1`)
rather than installing a package.

`server.py` is the adapter between the two contracts:

- it starts the gateway on loopback port 18789 and waits for it,
- it serves `GET /ping` and `POST /invocations` on port 8080, which is what
  AgentCore calls,
- it forwards each invocation to the gateway as a chat completion.

The gateway is reachable only from inside the container, and its bearer token is
generated at start-up: there is no gateway credential to store or rotate.

### Layout

- `server.py`: the entry point the container runs.
- `openclaw.json`: the gateway configuration. `${VAR}` markers are resolved at start-up.
- `Dockerfile`: the container definition (Python 3.12, Node 22).
- `agentify.yaml`: the Agent_Manifest: prompts, Model_Binding, secret references.

### Prompts

Three slots, edited in Agentify and written to `agentify.yaml`. They are joined
in this order into the single system message each turn carries:

- `system`: the standing instructions the agent runs under, required.
- `persona`: voice, and the boundaries of what it will discuss, optional.
- `tool.selection`: when to reach for a tool instead of answering, optional.

### Models

The bound model is read from `agentify.yaml` at start-up, so rebinding a model
does not require regenerating this repository. Bedrock reaches current models
through a cross-region inference profile, so the id carries a region prefix
(`us.`, `eu.`, `apac.`). A bare foundation-model id is refused at start-up with
an explicit message rather than failing on the first invocation.

### Recall

With session memory enabled, the deployment passes an AgentCore Memory store as
`AGENTCORE_MEMORY_ID`. `server.py` reads the conversation’s earlier turns from it
and prepends them to each request, then records the turn back. The gateway’s own
session store is bypassed rather than redirected: it writes to the container
filesystem, which does not survive the freeze between invocations, and the pinned
version has no setting that would point it elsewhere. Each request therefore names
no conversation, so the gateway keeps no history of its own to replay.

Without that variable the agent still answers: every turn simply starts cold.

### Channels

With a Channel enabled, the deployment passes that Channel plugin configuration as
`AGENTIFY_CHANNELS_PARAMETER`. `server.py` merges those blocks into
`plugins.entries` of the gateway configuration at start-up, and nothing else: a
Channel cannot reach the bound model, the gateway auth token, or the provider.
Credentials are named in that document by `${VAR}` marker and resolved from the
environment, where each arrived as a Secret_Store reference. No token is in this
repository, in the image, or in the generated template.

### Secrets

This repository holds no credential values. Each secret is a Secret_Store
reference by name in `agentify.yaml`; the runtime resolves it and exposes the
value as an environment variable, where OpenClaw plugins can read it.

### Building and deploying

Agentify builds the container image for this agent from its own container
definition, so this repository has no Dockerfile. A Dockerfile added here is
replaced at build time. Push to the tracked branch to deploy.
