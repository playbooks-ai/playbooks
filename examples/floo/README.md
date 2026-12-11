# Floo example

Deploy and run a production web app from a Playbooks program using the
[Floo](https://getfloo.com) remote MCP server. Floo gives your agent hosting,
Postgres, auth, scheduled jobs and storage, managed through MCP tools, so the
agent can create an app, deploy it, and report back a live URL.

`floo.pb` defines two agents, following the pattern in
`examples/deepagents/deepagents.pb`:

- `FlooDeployer` - the conversational agent that asks what to build and
  drives the deploy
- `FlooAgent` - a remote MCP agent pointing at `https://api.getfloo.com/mcp`
  (Streamable HTTP), authenticated with a bearer token

The token is read from the `FLOO_KEY` environment variable
(`token: ${FLOO_KEY}` in the playbook), so no secret is stored in the
`.pb` file. Get a key from your Floo account; see the
[Floo MCP docs](https://getfloo.com/docs/guides/mcp).

## Setup

```bash
python --version # should be 3.12+
export ANTHROPIC_API_KEY=<redacted>
export FLOO_KEY=<redacted>

pip install playbooks
```

## Running

```bash
playbooks run floo.pb
```

Then describe the app you want, for example: "Build me a small web app that
tracks my team's standup notes and deploy it."
