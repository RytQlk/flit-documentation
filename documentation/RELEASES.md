# Flit releases

> **Work in progress:** This guide will define release channels, compatibility,
> release notes, checksums, upgrade requirements, rollback constraints, and
> support windows.

During beta, always install from a versioned GitHub Release asset. Keep the ZIP
or its release link so the exact version can be identified later.

Each release provides a versioned manifest beside the ZIP and embeds the same
data as `release-manifest.json` inside the archive. The external file lets
operators and automation inspect version, source revisions, supported
platforms, and exact image digests without downloading the ZIP. The embedded
copy keeps an extracted installation self-describing if it is later separated
from the GitHub release page.

The embedded manifest is sufficient for ordinary installation. The external
manifest and `SHA256SUMS` are optional verification aids for controlled
distribution and compliance workflows.

## 0.1.0-beta.7

Start with the [fresh installation guide](INSTALLATION.md). Setup stores
configuration and secrets in a durable installation directory. Activation
pulls the pinned images, runs migrations, and waits for readiness.

For shared deployments, configure customer-managed HTTPS ingress. If you
already run beta.6 and want to retain installation state, contact the Flit
team for assisted migration.

## 0.1.0-beta.6

- Documents and validates the complete Knowledge + LLM adoption path from
  Classifier LLM teacher setup through curated snapshots, shadow evaluation,
  activation, and background learning.
- Adds OpenRouter as a reviewed model provider and prevents duplicate model
  deployment registrations while refreshing model inventory automatically.
- Exposes routing decisions in inference responses and Chat.
- Adds an MCP selector to Chat and makes Automatic routing an independent access
  grant.
- Adds SSO-only login mode, Entra login allowlisting, email-based Team
  onboarding, and administration improvements for users, Teams, and keys.
- Adds Mermaid rendering, charts, visual downloads, and concise Chat titles.
- Includes Knowledge + LLM reliability corrections and clearer customer
  installation, configuration, and troubleshooting guidance.

The release bundles Linux images for amd64 and arm64. Back up PostgreSQL and
the secret directory before upgrading. Review migration compatibility before
attempting an application rollback.

## 0.1.0-beta.5

- Adds administrator-controlled Knowledge + LLM classification, including corpus
  management, shadow evaluation, and activation review.
- Adds managed vector stores with request-level selection and access controls.
  Configure Azure AI Search in **Admin → Vector Stores**. Milvus document ACLs
  require a signed-in Entra user and permission metadata on indexed chunks.
- Adds persistent chat history, conversation rename and deletion, and image
  inputs for models that support vision.
- Expands guardrail execution and user activity analytics, adds custom model
  pricing, and improves A2A Agent Card discovery.
- Updates the pinned LiteLLM baseline to v1.106.4.

The release bundles Linux images for amd64 and arm64. See the
[installation guide](INSTALLATION.md) for setup and upgrade steps.
Back up PostgreSQL before upgrading and review database migration compatibility
before attempting a rollback.

## 0.1.0-beta.4

This release simplifies the public Docker configuration contract and adds a
safe post-installation reconfiguration workflow.

- New installations use `flit` as the default PostgreSQL database and user.
- Setup recommends Gateway workers from Docker's available CPU count, bounded
  to 1–8; Web workers retain the default of two.
- Managed Presidio remains optional during setup and can be enabled later.
- Initial setup refuses to overwrite an existing `.env`.
- `--reconfigure` supports bounded updates to Gateway workers, Presidio,
  Microsoft Entra SSO, and Azure AI Search retrieval.
- Reconfiguration validates a complete candidate before applying it, supports
  deferred `--apply-reconfigure`, backs up the active configuration, restores
  it after a failed restart, rejects stale candidates, and records redacted
  local troubleshooting history.
- Branding and legacy compatibility controls remain product capabilities but
  are excluded from the standard public release configuration.
- Pgweb is excluded from the standard release topology and remains available
  only as a loopback-bound source-development diagnostic.

Existing installations retain their configured database identity, volumes,
and secrets. Review the installation guide before upgrading and back up
PostgreSQL and the secret directory first.
