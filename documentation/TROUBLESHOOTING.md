# Troubleshooting Flit

Start with the smallest safe diagnostic. Never share `.env`, files under
`secrets/`, provider credentials, virtual-key secrets, cookies, raw prompts, or
unsanitized database output.

Run release manager commands from the top-level `flit/` directory. For
advanced Compose commands, use the [active release environment](INSTALLATION.md#routine-operations).

## Containers do not become healthy

```bash
docker compose ps
docker compose logs --tail=150 gateway web nginx db redis
```

Check for an occupied host port, insufficient Docker memory or disk, an invalid
`.env`, missing secret files, or a failed database migration. Web waits for a
healthy Gateway during cold startup, so a temporarily pending Web container can
be normal.

Validate configuration without changing it:

```bash
python3 current/scripts/manage_release.py validate
python3 current/scripts/manage_release.py diagnostics
```

## An image cannot be pulled

The release uses public digest-pinned application images. Confirm outbound
HTTPS access to Azure Container Registry, Docker Hub, and GitHub Container
Registry, then rerun the same release's `manage_release.py activate` command.

Do not replace the packaged image references with `latest` or local development
tags.

## A migration fails

Activation runs the LiteLLM migration before the Flit migration. Preserve
the database and capture sanitized diagnostics before retrying the same
activation. Contact the Flit team if a migration modified the database
before activation failed.

## Sign-in fails

For local authentication, confirm that the bootstrap identity and temporary
password came from this installation and that the password has not already
been rotated. Repeated failures trigger a temporary lockout.

For Microsoft Entra sign-in, verify the tenant ID, client ID, client secret,
exact redirect URI, allowed identities, and secure-cookie setting. The browser
redirect URI must exactly match the Entra application registration.

## A model deployment does not work

Confirm:

- the deployment is active;
- its provider model ID and mode are correct;
- its endpoint is reachable from Gateway;
- the stored credential is valid;
- its tier is allowed by the calling user, Team, or key; and
- pricing and provider-specific fields are valid.

Visibility in the Models table does not guarantee that every Gateway worker has
already refreshed. Retry after the normal convergence interval.

## Automatic routing is unavailable

Open **Routing → Classifiers** and review the setup warning. Common causes are:

- no active classifier method;
- no enabled Regex rule;
- no selected active Classifier LLM deployment;
- a missing Low, Medium, or High text model; or
- a recent configuration change that workers have not loaded yet.

Test an explicit tier to separate provider/model problems from classifier
problems.

## Knowledge administration is missing

Confirm `KNOWLEDGE_LLM_ENABLED=true` in `installation/.env`, then
recreate both services:

```bash
docker compose up -d --force-recreate --wait web gateway
```

If collection rows do not classify, verify the Classifier LLM teacher and its
quota. If shadow attempts remain zero, confirm an active snapshot exists and
send successful `auto` traffic while Classifier LLM or an LLM-backed method is
active. See [Knowledge + LLM](KNOWLEDGE_LLM.md).

## Analytics appears empty or incomplete

Confirm the UTC date range and send a new successful request. Some telemetry,
including Knowledge shadow and route measurements, is best effort and may be
incomplete after worker shutdown, queue saturation, or exhausted persistence
retries. Do not interpret missing observations as zero traffic.

## Resetting a test installation

Stop containers while preserving data:

```bash
docker compose down
```

Deleting named volumes permanently removes bundled PostgreSQL and Redis data.
Do not use `docker compose down -v` unless that loss is intentional and backed
up.

## Requesting support

Provide:

- Flit version;
- operating system and CPU architecture;
- Docker and Compose versions;
- the failing step and exact timestamp;
- sanitized `docker compose ps`; and
- the smallest relevant sanitized log excerpt.

Describe what you expected and what happened. Never include secrets or customer
content.
