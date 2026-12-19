# MCP servers and external agents

Flit can register Model Context Protocol servers and external Agent-to-Agent
(A2A) services, then grant them to selected Teams or virtual keys. Registering a
service does not grant access automatically.

## MCP servers

Open **Models & providers → MCP Servers** to register a trusted MCP endpoint and
its write-only authentication settings. After registration, inspect the tools
reported by the server and configure the allowed subset.

Grant the server to the intended Teams or virtual keys. Chat users can select
one or more available MCP servers beside the vector-store selector. A Team
workspace shows only that Team's grants; personal scope combines direct and
active-Team access.

Chat enables only tools explicitly marked read-only by the server, and Flit
rechecks server, Team, key, and tool restrictions before execution. A server
with no eligible tools cannot run in Chat. Tool failures are not automatically
retried, and stopping a response cannot guarantee cancellation of an upstream
operation that was already dispatched.

Use trusted MCP servers, HTTPS where possible, least-privilege upstream
credentials, and a narrow tool allowlist. Treat tool descriptions and returned
content as external input to the model.

## Register an external agent

Open **Models & providers → Agents** and create an agent draft:

1. Enter the Agent URL and authentication settings.
2. Optionally enter an explicit Agent Card URL.
3. Select **Fetch Agent Card**.
4. Review the suggested internal name, description, protocol, invocation URL,
   input/output modes, streaming flag, and skills.
5. Register the agent explicitly.

Without an explicit card URL, Flit tries the standard Agent Card location and
then the origin-root location only after a not-found response. Authentication,
redirect, invalid-card, and protocol failures stop discovery. The invocation
endpoint is selected from a compatible JSON-RPC interface advertised by the
card; the card URL itself is not used as the invocation endpoint.

Fetching preserves the draft on failure and never saves automatically. If
retrieved metadata would replace edited fields, Flit asks for confirmation.
Stored credentials remain write-only and can be preserved only when the saved
endpoint and authentication mode remain compatible.

## Test an agent configuration

**Test connection** repeats bounded Agent Card discovery and validates the
configured protocol and safe metadata. It does not invoke an agent task and
does not prove end-to-end execution. A successful test means only that Flit
could retrieve and validate a compatible card with the supplied connection
settings.

After registration, grant the agent to the intended Teams or virtual keys and
test real invocation through Flit's `/a2a/{agent_id}` route with a controlled
payload.

## Access and failure behavior

- Unknown, deleted, or ungranted server and agent IDs are rejected.
- Credentials are write-only and omitted from read responses.
- Credentialed discovery and invocation endpoints must obey the configured
  origin and transport restrictions.
- Access changes are checked during use; a stale browser selection does not
  preserve revoked permission.
- Discovery and connection errors return bounded messages rather than upstream
  credential-bearing details.

For a local A2A demonstration, the private source repository includes the
`examples/order-support` scenario. It is an evaluation example, not a production
deployment template.
