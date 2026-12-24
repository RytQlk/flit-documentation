# Installing a Flit Docker Release

**[Download Flit 0.1.0-beta.7](https://github.com/RytQlk/flit-documentation/releases/tag/0.1.0-beta.7#assets).**
The release assets include the installation ZIP, image manifest, and
`SHA256SUMS` for verifying your download.

## Audience and installation model

This guide is for an operator installing a published Flit release on macOS,
Linux, a Linux VM, or Windows through Git Bash or PowerShell. It does not
require the Flit source repository, Git, Node.js, a compiler, or registry
credentials when images are hosted in the public Flit registry.

The release ZIP contains digest-pinned Web and Gateway references. Docker also
downloads PostgreSQL, Redis, Nginx, and optional Presidio images from their
public registries. The machine needs outbound HTTPS access to those registries.

## Plan the installation

Choose the database mode before setup:

- **Bundled PostgreSQL** is convenient for evaluation and a single-machine beta
  installation. Its data lives in a Docker-managed named volume.
- **External PostgreSQL** is appropriate when an existing durable database,
  backup policy, and operational owner are available.

Redis is bundled in the current beta. Decide whether Microsoft Entra SSO and
Flit-managed Presidio are required. Obtain the Microsoft tenant ID, client
ID, and client secret before setup when SSO is enabled.

Flit does not manage TLS certificates. Local testing, including Microsoft
Entra SSO, uses `http://localhost:4000`; Entra permits HTTP only for localhost
development callbacks. VM, shared test, staging, and production deployments
must use customer-managed HTTPS ingress that reverse-proxies privately to
Flit's HTTP origin. Do not expose port `4000` directly to untrusted networks.

## macOS prerequisites

Install Python 3 and Docker Desktop with Compose v2. Allocate sufficient Docker
Desktop disk and memory for PostgreSQL, Redis, optional Presidio, and both
Flit images. Confirm Docker Desktop is running:

```bash
python3 --version
docker version
docker compose version
```

## Linux or Linux VM prerequisites

Install Python 3, Docker Engine, and the Docker Compose v2 plugin through the
Linux distribution's supported mechanism. Confirm the daemon and plugin:

```bash
python3 --version
docker version
docker compose version
```

Run Docker consistently either as root or as a user authorized for the Docker
socket. Membership in the `docker` group grants root-level host control. On a
VM, allow inbound traffic only to the intended ingress. The supplied Compose
file binds only Nginx to `127.0.0.1:4000` by default; PostgreSQL, Redis, Web,
and Gateway remain private.

## Customer-managed HTTPS ingress

For a non-localhost deployment, assign the customer hostname to an HTTPS
reverse proxy or managed load balancer. Register the exact public callback,
for example `https://internal.flit.example/auth/sso/callback`, as a Web redirect
URI in Microsoft Entra. Configure Flit with that callback, an HTTPS post-login
URL, and `SSO_COOKIE_SECURE=true`.

When ingress runs on the same VM, proxy to `http://127.0.0.1:4000` and keep the
default loopback binding. The ingress must preserve `Host` and set
`X-Forwarded-Proto: https` and `X-Forwarded-For`. Port 80 should redirect to the
public HTTPS origin; it must not proxy an enterprise login session over HTTP.

When managed ingress must reach Flit over a separate trusted private network,
set `FLIT_HTTP_BIND_ADDRESS` to the VM's private interface address and restrict
port `4000` to the ingress source with a firewall or security group. Never set
an unrestricted public bind without an equivalent network control. Flit's
internal Web and Gateway services must remain unpublished.

For local SSO only, register
`http://localhost:4000/auth/sso/callback`, use an HTTP localhost post-login URL,
and set `SSO_COOKIE_SECURE=false`. A localhost callback is not valid for users
who browse to a VM hostname because `localhost` identifies each user's own
computer.

## Windows prerequisites

Install Python 3 and Docker Desktop using Linux containers. Docker Desktop may
use its WSL2 backend; both Git Bash and PowerShell are supported. Confirm the
tools from the shell that will be used for installation:

```text
python --version
docker version
docker compose version
```

If `python` is not registered, use `py -3` wherever this guide shows
`python3`. Git Bash can use the POSIX commands in the following sections.
PowerShell uses the same Docker Compose commands, with these file-operation
equivalents:

```powershell
New-Item -ItemType Directory -Force flit\releases | Out-Null
Expand-Archive .\flit-0.1.0-beta.7.zip -DestinationPath .\flit\releases
Set-Location .\flit
python releases\flit-0.1.0-beta.7\scripts\setup_runtime_secrets.py `
  --installation-dir installation
python releases\flit-0.1.0-beta.7\scripts\manage_release.py activate
```

The setup script writes Windows' semicolon-separated Compose file list when it
selects overlays. Docker-managed named volumes have the same persistence
contract as on macOS and Linux.

## Extract the release

Copy the ZIP to the machine through the approved distribution channel, then
extract it into a version-specific directory:

```bash
mkdir -p flit/releases
unzip flit-0.1.0-beta.7.zip -d flit/releases
cd flit
```

The ZIP is self-contained and already pins the Web and Gateway images by
immutable digest. Continue directly to setup when the ZIP came from the
official GitHub release. Operators who need to validate a downloaded artifact
can compare its checksum with the release's `SHA256SUMS` and inspect
`release-manifest.json` before continuing.

## Run interactive setup

From the `flit/` root:

```bash
python3 releases/flit-0.1.0-beta.7/scripts/setup_runtime_secrets.py \
  --installation-dir installation
```

Setup asks for these choices in order:

1. create a new installation or use an existing installation;
2. the durable installation-state directory;
3. one application topology: Base, Base + SSO, Base + Flit-managed Presidio
   guardrails, or Base + SSO + Flit-managed Presidio guardrails;
4. bundled or external PostgreSQL;
5. PostgreSQL database, user, and—when bundled—the volume name;
6. a recommended Gateway worker count based on CPUs available to Docker;
7. generated or custom PostgreSQL and application secrets;
8. the Redis volume name; and
9. Microsoft Entra settings and client secret when an SSO topology is selected.

The topology choice is the source of `COMPOSE_FILE`: Base uses only
`docker-compose.yml`; SSO adds `overlays/docker-compose.sso.yml`; guardrails
add `overlays/docker-compose.presidio.yml`; and the combined option adds both.
Setup prints the selected topology and exact Compose configuration. Interactive
questions are bold green on color-capable terminals and remain plain when
output is redirected, `TERM=dumb`, or `NO_COLOR` is set.

The `flit/installation` directory owns `.env`, `secrets/`, protected setup
history, and restartable release-activation state. Versioned directories under
`flit/releases/` are replaceable and contain no installation credentials.

Do not create `.env`, `secrets/`, or `.flit/` manually. The operator only
chooses the parent extraction location and confirms the installation-state
directory; setup creates the durable directory structure and applies the
required private permissions. The extraction command creates the versioned
release directory from the ZIP.

Activate the release after setup:

```bash
python3 releases/flit-0.1.0-beta.7/scripts/manage_release.py activate
```

Activation validates the bundle and installation, pulls images, prepares the
database, starts the selected topology, waits for readiness, and
creates `flit/current` only after success. Linux and macOS use a relative
symbolic link; Windows uses a directory junction. The complete `flit/` tree
must remain on one local filesystem. Remote administration is supported, but a
network share must not host the active deployment.

If activation fails, correct the reported cause and rerun the same command.
Progress is stored without secrets under `installation/.flit/`. A failure after
migrations does not automatically restart the previous application against a
potentially changed schema. Inspect status or create a redacted report with:

```bash
python3 releases/flit-0.1.0-beta.7/scripts/manage_release.py status
python3 releases/flit-0.1.0-beta.7/scripts/manage_release.py diagnostics
```

For a fresh installation, accept `flit_pgdata` and `flit_redisdata` only if
those volumes are unused. If this machine has run Flit before, check existing
names with `docker volume ls` and choose unused names at the setup prompts,
such as `flit_beta7_pgdata` and `flit_beta7_redisdata`. PostgreSQL retains the
password it was initialized with in an existing volume, so a newly generated
password can cause startup to fail if you reuse that volume. Keep old volumes
intact. If you want to retain an earlier installation's data, see
[Existing beta installations](#existing-beta-installations).

Custom Docker volume names must contain at least two valid characters.
Secret input is hidden. Use the reconfiguration workflow below to update an
existing installation.

Generated secrets are individual owner-readable files under:

```text
<installation-directory>/secrets/
```

Back them up through an approved secret-management process. Do not put their
values in tickets, logs, shell arguments, or the non-secret `.env` file.

Validate setup and the release without mutation:

```bash
python3 releases/flit-0.1.0-beta.7/scripts/manage_release.py validate
```

## Manual Compose diagnostics

The release manager owns normal pull, migration, stop, start, and pointer
ordering. Use the exact Compose prefix printed by setup only for advanced
diagnosis. Never use `down --volumes` during activation or upgrade.

From `flit/current/src/deployment/docker`, define the durable inputs and inspect
the effective deployment:

```bash
cd current/src/deployment/docker
export FLIT_INSTALLATION_DIR="$(cd ../../../installation && pwd)"
export FLIT_RELEASE_ENV="$(cd ../../.. && pwd)/release.env"
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" config --quiet
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" config --images
```

The application entries must match the digest-qualified references in
`release-manifest.json`. If Presidio was enabled, its two digest-pinned images
also appear. Pull all selected images without logging into the public registry:

```bash
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" pull
```

An authentication failure for a Flit image means anonymous pull is disabled
or a registry/network policy blocks this machine.

## Database setup fails

Use the candidate release's `diagnostics` command and share the redacted
report with the Flit team. If database changes have already begun, keep the
installation state intact and contact the team before starting services manually.

## Manual startup recovery

```bash
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" \
  up -d --wait --wait-timeout 300
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" ps
```

All selected runtime services should be running and healthy. Diagnose failures
with:

```bash
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" logs --tail=100 \
  db redis gateway web nginx presidio-analyzer presidio-anonymizer
```

Web starts after Gateway reports healthy. During a cold Gateway start, Compose
may show Web as pending while it waits; this is expected and avoids a transient
Web readiness failure.

The private Presidio analyzer and anonymizer services are present only when
Presidio was selected during setup or enabled later through reconfiguration.

## Reconfigure an existing installation

Use the bounded reconfiguration workflow instead of rerunning initial setup:

```bash
python3 scripts/setup_runtime_secrets.py \
  --installation-dir "$FLIT_INSTALLATION_DIR" --reconfigure
```

It can change Gateway workers, enable Presidio, enable or update Microsoft
Entra SSO. Register Azure AI Search indexes in **Admin → Vector Stores**.
The setup script cannot change database mode,
database identity, volumes, release images, or runtime secrets. Presidio cannot
be disabled by this tool; remove its active guardrails through the Admin UI.

The script writes and validates a complete candidate under `.flit/reconfigure/`
without changing the active `.env`. If approved, it stops the current topology,
backs up `.env`, activates the candidate atomically, and restarts Flit. A failed
startup automatically restores and restarts the previous configuration. If
application is deferred, use the printed `--apply-reconfigure` command later;
stale or modified candidates are rejected.

Configuration events are appended to the owner-readable
`.flit/configuration-history.jsonl`. Secret values and Microsoft tenant/client
identifiers are never recorded. This local history supports troubleshooting
but is not a tamper-proof security audit.

Open `http://localhost:4000` locally. For a remote VM, use its approved DNS
name or IP and ingress. The bootstrap username defaults to `admin`. Obtain the
generated password privately:

macOS:

```bash
pbcopy < secrets/flit_bootstrap_admin_password
```

Linux:

```bash
less secrets/flit_bootstrap_admin_password
```

Windows PowerShell:

```powershell
Get-Content secrets/flit_bootstrap_admin_password -Raw | Set-Clipboard
```

The first login requires a password change. Repeated failures lock the account
temporarily. Changing the bootstrap file after migration does not reset an
existing administrator.

## Functional smoke test

After login, add a model deployment, create a virtual key authorized for it,
and send a request through Nginx:

```bash
curl http://localhost:4000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <virtual-key>' \
  -d '{
    "model": "<configured-model-or-group>",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

For a remote VM, replace `localhost:4000` with its approved HTTPS origin.

## Restart and persistence test

```bash
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" down
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" \
  up -d --wait --wait-timeout 300
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" ps
```

Confirm login, configured models, keys, and completion requests still work.
`docker compose down` preserves named volumes. Never add `--volumes` unless
database and cache deletion is intentional.

## Routine operations

```bash
cd /path/to/flit
python3 current/scripts/manage_release.py status
python3 current/scripts/manage_release.py diagnostics
```

Advanced Compose access remains available from `current/src/deployment/docker`:

```bash
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" ps
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" \
  logs --tail=100 gateway web nginx
```

Validate the active release and installation:

```bash
python3 current/scripts/manage_release.py validate
```

## Existing beta installations

This guide covers fresh installations. If you are running beta.6 and want
to retain your data, settings, or credentials, contact the Flit team before
starting setup or activation for beta.7.

## Stop, uninstall, or reset

Stop while preserving data:

```bash
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" down
```

This command permanently destroys bundled PostgreSQL and Redis data unless a
backup exists:

```bash
docker compose --env-file "$FLIT_INSTALLATION_DIR/.env" \
  --env-file "$FLIT_RELEASE_ENV" \
  down --volumes --remove-orphans
```

Delete the extracted release and secrets only after retention and backup
requirements are satisfied.

## Nested Docker test environments

Docker-in-Docker is not a production topology. On Docker Desktop, nested
`overlayfs` may fail while extracting image whiteout files. A disposable nested
test may require the slower `vfs` storage driver. Prefer a normal macOS,
Linux, Windows Docker Desktop host, or Linux VM for installation qualification.
