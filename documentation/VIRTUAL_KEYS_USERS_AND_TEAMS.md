# Users, Teams, and virtual keys

Use **Access** to manage people and API clients. Users provide identity, Teams
provide shared policy and resource access, and virtual keys authenticate API
requests without exposing provider credentials.

## Users

Under **Access → Users**, administrators can create local users, assign the
`admin` or `user` role, disable or reactivate an account, and reset a local
password. A generated temporary password is shown once.

An Entra user normally appears after the first approved sign-in. A Team can
also hold a pending email assignment that activates when the matching identity
signs in.

## Teams

Create a Team to share model and resource access and to apply common limits.
The Team editor supports model, MCP server, agent, and vector-store grants;
members and pending email assignments; optional budgets and reset durations;
RPM and TPM limits; and a blocked state.

Blank limits mean no limit. Cost and token usage are known after a request
finishes, so the request that crosses a budget or token limit can complete.
Subsequent requests are blocked while the recorded limit remains exceeded.

Policy changes apply to the Team's existing keys. Review a Team before deleting
it because deletion also affects associated virtual keys and memberships.

## Virtual keys

Create a personal key from **Access → Virtual keys**, or manage shared and
member-owned keys from a Team. Choose the owner, optional expiration duration,
and resource grants supported by the form.

The plaintext secret is shown once after creation or rotation:

1. Copy it before dismissing the notice.
2. Store it in an approved secret manager.
3. Send it as `Authorization: Bearer <key>` to the Gateway.

Flit cannot display the secret again. Rotation can take a short time to reach
native authorization caches, so update clients promptly and do not treat it as
instantaneous for in-flight requests.

Keys can be blocked, unblocked, edited, rotated, or deleted. A key's grants
cannot exceed the effective access of its owner or Team.

Review attributed traffic in [Usage analytics and cost
observability](USAGE_ANALYTICS_AND_COST_OBSERVABILITY.md).
