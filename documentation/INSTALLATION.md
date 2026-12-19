# Install Flit `0.1.0-beta.6`

> **Beta:** This release can be used for customer-managed production workloads
> after environment-specific validation. Configure TLS and appropriate network
> controls before exposing Flit outside a trusted network; do not expose the
> default HTTP installation directly to the internet.

This guide installs Flit with Docker on macOS, Linux, or Windows. You do not
need the private source repository, Git, a compiler, Azure CLI, or registry
credentials.

## Before you begin

For a comfortable initial deployment, provide:

- 4 CPU cores;
- 8 GB RAM;
- 20 GB of Docker disk space; and
- host port `4000`.

Install Python 3, Docker, and Docker Compose v2. Confirm that Docker is running:

```bash
python3 --version
docker version
docker compose version
```

On Windows, run Docker Desktop with Linux containers and use `python` or
`py -3` if `python3` is unavailable.

The default topology includes PostgreSQL, Redis, Nginx, Flit Web, and the Flit
Gateway. PostgreSQL and Redis use named Docker volumes. Optional Microsoft
Entra sign-in, external PostgreSQL, TLS, and managed Presidio can be selected
during setup or enabled through the documented configuration workflows.

## 1. Download and extract the release

Download [`flit-0.1.0-beta.6.zip`](https://github.com/RytQlk/flit-documentation/releases/download/0.1.0-beta.6/flit-0.1.0-beta.6.zip)
from the [`0.1.0-beta.6` GitHub prerelease](https://github.com/RytQlk/flit-documentation/releases/tag/0.1.0-beta.6).
Do not use GitHub's automatically generated source archive as the application
release.

On macOS or Linux:

```bash
mkdir -p flit-releases
unzip flit-0.1.0-beta.6.zip -d flit-releases
cd flit-releases/flit-0.1.0-beta.6
```

On PowerShell:

```powershell
New-Item -ItemType Directory -Force flit-releases | Out-Null
Expand-Archive .\flit-0.1.0-beta.6.zip -DestinationPath .\flit-releases
Set-Location .\flit-releases\flit-0.1.0-beta.6
```

The release already pins application images by immutable digest. If your
security process requires download verification, use the optional
[artifact verification](#optional-verify-the-downloaded-artifact) section.

## 2. Run setup

From the extracted release root:

```bash
python3 scripts/setup_runtime_secrets.py
```

Setup asks you to choose:

- bundled or external PostgreSQL;
- database and Docker-volume names;
- the Gateway worker count;
- generated or supplied secrets;
- optional Microsoft Entra sign-in; and
- optional Flit-managed Presidio.

For a first local deployment, accept bundled PostgreSQL and the default volume
names. Generated secrets are stored as owner-readable files under
`src/deployment/docker/secrets/`. Back up this directory securely and never
paste its contents into tickets or logs.

Validate the generated configuration:

```bash
python3 scripts/setup_runtime_secrets.py --validate-only
```

Initial setup refuses to overwrite an existing `.env`. Use `--reconfigure` for
a configured installation.

## 3. Pull images and apply migrations

```bash
cd src/deployment/docker
docker compose pull
docker compose --profile migration run --rm litellm-migrate
docker compose --profile migration run --rm flit-migrate
```

Do not start Flit after a failed migration. Capture sanitized logs and resolve
the database problem before retrying.

## 4. Start Flit

```bash
docker compose up -d --wait --wait-timeout 300
docker compose ps
```

Open [http://localhost:4000](http://localhost:4000). Use the bootstrap
administrator identity and temporary password printed by setup, then change the
temporary password when prompted.

For a remote machine, replace `localhost` with its approved hostname and put a
trusted TLS ingress in front of Flit. Do not publish the default HTTP endpoint
directly to the internet.

## 5. Complete the first working setup

After signing in as an administrator:

1. Open **Models & providers → Models**.
2. Add at least one text deployment and assign it to Low, Medium, or High.
3. For Automatic routing, provide at least one active model in all three tiers.
4. Open **Routing → Classifiers** and configure an active method.
5. Create a user, Team, or virtual key as required for the test.
6. Send a request through Chat or the OpenAI-compatible API.
7. Confirm the request appears under **Overview** or **Analytics**.

Continue with [Getting started](GETTING_STARTED.md) for a guided first request.

## Optional: enable Knowledge + LLM

Knowledge + LLM is disabled by default. Complete ordinary Classifier LLM setup
first. Then edit `src/deployment/docker/.env` and set:

```env
KNOWLEDGE_LLM_ENABLED=true
```

Recreate Web and Gateway so both processes receive the setting:

```bash
docker compose up -d --force-recreate --wait web gateway
```

Enabling the feature exposes Knowledge administration and starts its background
workers; it does not change the active classifier. Follow
[Knowledge + LLM](KNOWLEDGE_LLM.md) to build and evaluate Knowledge while
Classifier LLM remains active.

## Routine operations

Run these commands from `src/deployment/docker`:

```bash
# Status
docker compose ps

# Recent sanitized service logs
docker compose logs --tail=100 gateway web nginx db redis

# Stop containers but preserve data
docker compose down

# Start again
docker compose up -d --wait --wait-timeout 300
```

Do not use `docker compose down -v` unless you intend to delete the bundled
PostgreSQL and Redis volumes.

## Reconfigure an installation

From the extracted release root:

```bash
python3 scripts/setup_runtime_secrets.py --reconfigure
```

The reconfiguration workflow can update supported runtime settings while
validating a complete candidate and preserving a backup of the previous
configuration. See [Configuration](CONFIGURATION.md) for supported settings and
limitations.

## Upgrade and rollback

Install a new release beside the old release directory; never extract it over
an existing installation. Before upgrading:

1. Back up PostgreSQL and the secret directory.
2. Review the new release notes and configuration changes.
3. Stop the old runtime.
4. Run the new release's migrations in order.
5. Start and verify the new release.

Application images can be rolled back with the previous release package, but a
database migration may not be backward-compatible. Review the release-specific
migration notes before rollback.

## Optional: verify the downloaded artifact

The GitHub release also provides `SHA256SUMS` and an external release manifest.
Use them when required by your download or compliance process.

On macOS or Linux, place `SHA256SUMS` beside the ZIP and run:

```bash
shasum -a 256 -c SHA256SUMS
```

On PowerShell:

```powershell
Get-FileHash .\flit-0.1.0-beta.6.zip -Algorithm SHA256
Get-Content .\SHA256SUMS
```

The ZIP also contains `release-manifest.json`, which records the Flit source
revision, LiteLLM revision, supported platforms, and exact image digests:

```bash
python3 -m json.tool release-manifest.json
```

## Troubleshooting

If startup fails:

```bash
cd src/deployment/docker
docker compose ps
docker compose logs --tail=150 gateway web nginx db redis
```

Do not share `.env`, secret files, provider credentials, virtual keys, session
cookies, raw prompts, or unsanitized database output. See
[Troubleshooting](TROUBLESHOOTING.md) for symptom-based recovery steps.
