# Model administration and tiers

Administrators register upstream model deployments under **Models &
providers** and make them available directly or through Flit's `low`, `medium`,
and `high` public tiers.

## Before adding a deployment

Obtain the provider model identifier, endpoint, and credential required by the
provider. The form shows the supported fields for the selected provider; use
that form as the authoritative catalog for the installed release.

Choose the tier according to the capability and cost policy for your
organization. Automatic classification can select only tiers with an active
deployment.

## Add and validate a deployment

1. Open **Models & providers → Models** and select **Add deployment**.
2. Choose the provider and enter a unique deployment name.
3. Enter the provider model identifier and connection settings shown by the
   form.
4. Assign `low`, `medium`, or `high` when the deployment should participate in
   tier routing.
5. Enter pricing when the provider or model requires operator-supplied costs.
6. Save, then send an explicit request to verify real provider connectivity.

Saving validates and publishes the configuration, but it is not a provider
completion test. A saved row can appear before every Gateway worker has
refreshed; retry after the configured refresh interval before treating the
deployment as unavailable.

Credentials are write-only. Editing a deployment does not reveal a stored
secret; provide a replacement only when rotating it.

## Availability and lifecycle

More than one deployment can belong to a tier. LiteLLM performs routing within
the active model group. Test the failure behavior you depend on with your own
provider accounts and quotas; `/health/ready` reports Flit service readiness,
not the health of every upstream model.

Review classifier, key, Team, and vector-store dependencies before changing a
deployment. Some identity fields are fixed after creation; create a replacement
when the upstream identity changes and move references deliberately.

Deletion can remain pending while Gateway cleanup retries. Do not recreate the
same deployment immediately when the UI reports cleanup is still in progress.

Configure tier selection in [Automatic request
classification](AUTOMATIC_REQUEST_CLASSIFICATION.md).
