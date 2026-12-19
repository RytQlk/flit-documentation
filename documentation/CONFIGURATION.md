# Configure a Flit Docker release

This guide describes the supported, non-secret settings in
`src/deployment/docker/.env` in a standard Flit release. From the extracted
release root, let the setup script create it from the packaged template:

```bash
python3 scripts/setup_runtime_secrets.py
```

Do not copy an `.env` from an older Flit or Aquila release. Configuration may
change between beta versions. Keep passwords, keys, and client secrets out of
`.env`; Flit stores them as individual files under `SECRETS_DIR`.

## How Docker Compose reads the configuration

Run Docker Compose commands from `src/deployment/docker`. Docker Compose reads
the `.env` in that directory automatically.

The setup script also writes `COMPOSE_FILE` to `.env`. This records installation
choices that require additional Compose files, such as external PostgreSQL and
Microsoft Entra sign-in. It also records the optional Flit-managed Presidio
overlay when selected.

You normally do not need to edit `COMPOSE_FILE`. Initial setup refuses to
overwrite an existing `.env`; use the bounded reconfiguration workflow below
for supported post-installation changes. Inspect the effective configuration
with:

```bash
cd src/deployment/docker
docker compose config --quiet
docker compose config --images
```

## Release-owned settings

These values identify the release and should not be edited.

| Setting | Purpose |
| --- | --- |
| `WEB_IMAGE` | Exact version-tagged, digest-qualified Web image used by the runtime and Flit migration job. |
| `GATEWAY_IMAGE` | Exact version-tagged, digest-qualified Gateway image used by the runtime and LiteLLM migration job. |
| `PRESIDIO_IMAGE_TAG` | Readable version of the optional managed Presidio images. |
| `PRESIDIO_ANALYZER_IMAGE_DIGEST` | Immutable Presidio Analyzer image digest. |
| `PRESIDIO_ANONYMIZER_IMAGE_DIGEST` | Immutable Presidio Anonymizer image digest. |

Do not replace a digest with `latest`, a development tag, or another image. The
application images must match `release-manifest.json`.

## PostgreSQL

The setup script asks whether to use bundled or external PostgreSQL and updates
the relevant values.

| Setting | Default | Purpose |
| --- | --- | --- |
| `POSTGRES_HOST` | `db` | Host used by the bundled deployment. `db` is the private Compose service name. |
| `POSTGRES_PORT` | `5432` | PostgreSQL TCP port. |
| `POSTGRES_USER` | `flit` | Database login and bundled-database initialization user. |
| `POSTGRES_DB` | `flit` | Database used by Flit. |
| `POSTGRES_SSLMODE` | empty | PostgreSQL TLS policy. Leave empty for bundled PostgreSQL; use the mode required by an external database. |
| `POSTGRES_VOLUME_NAME` | `flit_pgdata` | Docker named volume holding bundled PostgreSQL data. |
| `EXTERNAL_POSTGRES_HOST` | empty | Required external PostgreSQL hostname when that setup option is selected. |
| `EXTERNAL_POSTGRES_PORT` | `5432` | External PostgreSQL port. |

The database password is stored in `SECRETS_DIR/postgres_password`, not `.env`.
Changing a volume name selects a different volume; it does not rename or
migrate existing data.

## Redis

Redis is bundled in the current beta and authenticated using a secret file.

| Setting | Default | Purpose |
| --- | --- | --- |
| `REDIS_HOST` | `redis` | Redis host; `redis` is the bundled Compose service name. |
| `REDIS_PORT` | `6379` | Redis TCP port. |
| `REDIS_DATABASE` | `0` | Logical Redis database number. |
| `REDIS_SCHEME` | `redis` | Connection scheme. `rediss` is for a TLS-enabled external service when supported by the deployment. |
| `REDIS_VOLUME_NAME` | `flit_redisdata` | Docker named volume holding bundled Redis data. |
| `WEB_REDIS_CONNECT_TIMEOUT_SECONDS` | `2` | Maximum time for a Web worker to establish a Redis connection. Must be positive. |
| `WEB_REDIS_COMMAND_TIMEOUT_SECONDS` | `2` | Maximum time for a Web Redis operation. Must be positive. |
| `WEB_REDIS_MAX_CONNECTIONS` | `5` | Maximum Redis connections per Web worker. |

The Redis password is stored in `SECRETS_DIR/redis_password`. Total possible Web
connections increase with both `WEB_WORKERS` and
`WEB_REDIS_MAX_CONNECTIONS`.

## Classifier refresh

| Setting | Default | Purpose |
| --- | --- | --- |
| `FLIT_CLASSIFIER_REFRESH_INTERVAL_SECONDS` | `30` | How often each Gateway worker checks PostgreSQL for classifier changes. Values are bounded internally to 1–300 seconds. |

Classification requests use worker memory rather than querying PostgreSQL in
the request path. A temporary refresh failure retains the previous valid state.

## Knowledge + LLM

Knowledge + LLM is disabled by default. Configure Classifier LLM first, then
enable Knowledge on both Web and Gateway through the shared deployment setting:

| Setting | Default | Purpose |
| --- | --- | --- |
| `KNOWLEDGE_LLM_ENABLED` | `false` | Exposes Knowledge administration in Web and starts Knowledge workers in Gateway. It does not activate Knowledge routing. |
| `FLIT_KNOWLEDGE_REFRESH_INTERVAL_SECONDS` | `10` | How often each Gateway worker checks for a new active immutable snapshot. Valid values are 1–300 seconds. |
| `FLIT_KNOWLEDGE_PUBLISH_AFTER_ENTRIES` | `200` | Publish pending production-learned entries after this count. Valid values are 1–10,000. |
| `FLIT_KNOWLEDGE_PUBLISH_MAX_AGE_SECONDS` | `300` | Publish when the oldest pending production entry reaches this age. Valid values are 1–86,400 seconds. |

After changing `KNOWLEDGE_LLM_ENABLED`, recreate both services:

```bash
docker compose up -d --force-recreate --wait web gateway
```

Invalid refresh or publication values log a warning and use the defaults.
Publication settings affect when learned entries enter a new snapshot; they do
not activate Knowledge + LLM routing. See [Knowledge + LLM](KNOWLEDGE_LLM.md)
for the complete adoption and operations workflow.

## Microsoft Entra sign-in and browser sessions

Use `scripts/setup_runtime_secrets.py` to configure Entra sign-in. For the full
registration workflow, see [Microsoft SSO login setup](MICROSOFT_SSO_SETUP.md).

| Setting | Default | Purpose |
| --- | --- | --- |
| `MICROSOFT_TENANT_ID` | empty | Microsoft Entra directory/tenant allowed to sign in. |
| `MICROSOFT_CLIENT_ID` | empty | Application/client ID and expected token audience. |
| `MICROSOFT_REDIRECT_URI` | `http://localhost:4000/auth/sso/callback` | OAuth callback. It must exactly match the URI registered in Entra. |
| `MICROSOFT_POST_LOGIN_REDIRECT_URL` | `http://localhost:4000/chat` | Browser destination after successful sign-in. |
| `MICROSOFT_TOKEN_REFRESH_BUFFER_SECONDS` | `120` | Refresh delegated Microsoft access before expiry by this many seconds. |
| `SESSION_TTL_SECONDS` | `3600` | Browser-session lifetime. Flit constrains it to 300–86,400 seconds. |
| `SSO_COOKIE_SECURE` | `false` | Whether the browser session cookie requires HTTPS. Use `true` for HTTPS and `false` only for local HTTP testing. |

The Microsoft client secret is stored in
`SECRETS_DIR/microsoft_client_secret`. Do not put it in `.env`.

## Azure AI Search retrieval

Register existing indexes under **Admin → Vector Stores** and choose ACL or
Non-ACL mode. ACL mode uses the signed-in user's delegated Microsoft Search
token. Non-ACL mode uses the configured service API key and query embedding
configuration. Use **Test Vector Store** after saving and grant access to the
intended users, teams, or virtual keys.

## Web and Gateway runtime sizing

| Setting | Default | Purpose |
| --- | --- | --- |
| `WEB_WORKERS` | `2` | Number of Web server processes. |
| `WEB_DB_POOL_MIN_SIZE` | `1` | Minimum PostgreSQL connections per Web worker. Must be at least 1. |
| `WEB_DB_POOL_MAX_SIZE` | `5` | Maximum PostgreSQL connections per Web worker. Must be no smaller than the minimum. |
| `WEB_FORWARDED_ALLOW_IPS` | `*` | Proxies whose forwarded headers the Web server trusts. Keep Web private behind the supplied Nginx boundary. |
| `GATEWAY_WORKERS` | setup-selected | Number of Gateway worker processes. Setup recommends Docker's available CPU count, bounded to 1–8, and lets the operator override it. |

Increasing worker counts increases memory use and aggregate database/cache
connections. Maximum Web PostgreSQL allocation is approximately
`WEB_WORKERS × WEB_DB_POOL_MAX_SIZE`.

`WEB_WORKERS` remains fixed at two unless an operator deliberately edits the
configuration. On first setup, `GATEWAY_WORKERS` is suggested from
`docker info`; host CPU detection is used only when Docker cannot report its
allocation. Reconfiguration preserves the existing positive Gateway value as
the prompt default rather than silently resizing the installation.

## Safe reconfiguration

Do not rerun initial setup or directly replace `.env` for routine supported
changes. From the extracted release root, run:

```bash
python3 scripts/setup_runtime_secrets.py --reconfigure
```

The reconfiguration workflow can change Gateway workers, enable managed
Presidio, and enable or update Microsoft Entra sign-in. It cannot change
database mode or identity, volume names, release
images, or runtime secrets. It also cannot disable Presidio; remove active
Presidio guardrails through the Admin UI before planning any unsupported
manual topology change.

The script writes and validates a complete candidate below
`.flit/reconfigure/` while leaving the active `.env` untouched. If you approve
immediate application, it stops the current topology, backs up `.env`, swaps in
the candidate atomically, and restarts Flit. If startup fails, it restores the
previous configuration and restarts the previous topology.

If you decline the restart, the script prints an `--apply-reconfigure` command
for applying that candidate later. Candidates are bound to the active
configuration at creation time, so stale or modified candidates are rejected.

Every configuration and reconfiguration event is appended to the
owner-readable `.flit/configuration-history.jsonl` file. Secret values and
Microsoft tenant/client identifiers are not recorded. This file is useful for
troubleshooting but is not a tamper-proof security audit.

## Custom model costs

| Setting | Default | Purpose |
| --- | --- | --- |
| `CUSTOM_MODEL_COST_MAP_URL` | empty | Optional URL containing a LiteLLM-compatible JSON model-cost map loaded when Gateway workers start. |

Use a custom map only when a model is not represented correctly by the catalog
shipped in the release. The URL must be reachable by every Gateway worker
during startup. Invalid or unavailable configured data fails registration
rather than silently using incorrect costs.

For an operator-owned JSON file instead of a URL, use the packaged
`overlays/docker-compose.custom-costs.yml` and
`custom-model-costs.example.json`. Set `CUSTOM_MODEL_COST_MAP_FILE` to the host
file path when invoking that overlay. URL and file inputs are mutually exclusive.

## Local authentication

| Setting | Default | Purpose |
| --- | --- | --- |
| `FLIT_BOOTSTRAP_ADMIN_USERNAME` | `admin` | Username created only when migrations initialize an empty Flit schema. Changing it later does not rename an account. |
| `FLIT_MINIMUM_PASSWORD_LENGTH` | `12` | Minimum length for newly accepted local passwords. Must be positive. |
| `FLIT_LOGIN_LOCKOUT_FAILURES` | `5` | Failed-login count that temporarily locks an account. Flit enforces a minimum of 3. |
| `FLIT_LOGIN_LOCKOUT_SECONDS` | `900` | Temporary lock duration. Flit enforces a minimum of 60 seconds. |
| `FLIT_ENTRA_ADMIN_IDENTITIES` | empty | Preferred comma-separated Entra administrator bindings in `<tenant-id>:<object-id>` form. |
| `FLIT_ENTRA_ADMIN_EMAILS` | empty | Optional first-login administrator bootstrap bindings by email. Stable identity bindings are preferred. |

The bootstrap password is stored in
`SECRETS_DIR/flit_bootstrap_admin_password` and is consumed only when an empty
schema is initialized.

## Nginx TLS

| Setting | Default | Purpose |
| --- | --- | --- |
| `NGINX_TLS_DIR` | `./tls` | Directory containing `tls.crt` and `tls.key` for the packaged TLS overlay. |

The packaged TLS overlay terminates TLS at Nginx, publishes ports 80 and 443,
redirects HTTP to HTTPS with status 308, enables TLS 1.3, sends HSTS and other
security headers, and mounts the certificate directory read-only.

Provide a certificate and private key for the deployment hostname as
`tls.crt` and `tls.key`. Flit does not request, renew, or rotate certificates;
use your normal certificate-management process to maintain those files.

To activate it, preserve the setup-generated files in `COMPOSE_FILE`, append
`docker-compose.tls.yml`, and enable secure cookies. macOS or Linux example:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.tls.yml
NGINX_TLS_DIR=./tls
SSO_COOKIE_SECURE=true
```

Windows uses a semicolon instead of a colon between Compose files.

After placing the certificate files in `NGINX_TLS_DIR`, validate and apply the
configuration:

```bash
docker compose config --quiet
docker compose up -d --force-recreate --wait web nginx
```

Confirm that HTTP redirects and HTTPS responds for the deployment hostname:

```bash
curl -I http://flit.example.com/
curl -I https://flit.example.com/
```

The HTTP response should be `308 Permanent Redirect`. The HTTPS response should
use the supplied certificate. Complete certificate-chain and hostname
validation with a client that does not disable TLS verification.

## Secret directory

| Setting | Default | Purpose |
| --- | --- | --- |
| `SECRETS_DIR` | `./secrets` | Directory containing individual runtime credential files mounted as Docker secrets. |

Depending on selected features, it contains:

```text
postgres_password
redis_password
litellm_master_key
litellm_salt_key
flit_cookie_encryption_key
flit_bootstrap_admin_password
microsoft_client_secret
```

The Microsoft file is present only when Entra sign-in is configured. Keep this
directory owner-readable, exclude it from source control, and back it up only
through an approved secret-management process. Reconfiguration preserves
existing secret files and does not silently rotate credentials.

## Validate a change

After editing non-secret configuration, validate before restarting services:

```bash
python3 scripts/setup_runtime_secrets.py --validate-only
cd src/deployment/docker
docker compose config --quiet
docker compose config --images
```

Review the rendered image references and selected services. Apply runtime-only
changes by recreating affected containers. Run migrations only when the
matching release's installation or upgrade instructions require them.
