# Getting started with Flit

This guide takes a new installation from first sign-in to a working Automatic
request. Complete [Installation](INSTALLATION.md) first.

## 1. Sign in

Open `http://localhost:4000` or the approved URL for the installation. Sign in
with the bootstrap administrator identity created during setup and change its
temporary password when prompted.

## 2. Add model deployments

Open **Models & providers → Models** and select **Add deployment**.

For each deployment:

1. Choose the provider family.
2. Enter the provider model ID and a clear display name.
3. Select the deployment mode and assign text models to Low, Medium, or High.
4. Enter the provider connection settings and write-only credential.
5. Review or enter token pricing.
6. Save the deployment.

For a first explicit-tier test, one active text deployment is enough. For
Classifier LLM, Hybrid, or Knowledge + LLM, configure at least one active text
deployment in every tier.

## 3. Test an explicit tier

Create a virtual key under **Access → Virtual keys** and allow the Low tier.
Copy the secret when it is shown; it cannot be revealed again.

```bash
curl http://localhost:4000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_FLIT_KEY' \
  -d '{
    "model": "low",
    "messages": [{"role": "user", "content": "Reply with: Flit is ready."}]
  }'
```

A successful response proves that the key, Gateway, tier, provider credential,
and model deployment work together.

## 4. Configure Automatic routing

Open **Routing → Classifiers** and choose one method:

- **Regex** for deterministic local rules;
- **Classifier LLM** for semantic classification;
- **Hybrid** for Regex first and Classifier LLM on a miss; or
- **Knowledge + LLM** after completing its collection and shadow-evaluation
  workflow.

For a new installation, Classifier LLM is the simplest semantic baseline:

1. Confirm Low, Medium, and High each have an active text model.
2. Open **Classifier LLM**.
3. Select at least one active deployment for classification.
4. Save the component.
5. Select **Classifier LLM** as the active method and save.

Allow `auto` on the virtual key, then repeat the request with:

```json
"model": "auto"
```

The response includes safe routing details showing which tier and classifier
path were used.

## 5. Confirm accounting and access

Open **Overview** for the recent operational summary, then **Analytics** for a
chosen UTC date range. Confirm that the request, tokens, selected tier, model,
and recorded spend appear as expected.

Create Teams and additional users only when needed for the evaluation. Grant
models, MCP servers, agents, and vector stores deliberately; a user or key does
not gain access merely because a resource exists.

## 6. Continue with optional features

- [Knowledge + LLM](KNOWLEDGE_LLM.md)
- [Vector stores and retrieval](VECTOR_STORES_AND_RETRIEVAL.md)
- [Guardrails and data protection](GUARDRAILS_AND_DATA_PROTECTION.md)
- [MCP tools and external agents](MCP_TOOLS_AND_EXTERNAL_AGENTS.md)
- [Microsoft SSO login](MICROSOFT_SSO_SETUP.md)

If any step fails, use [Troubleshooting](TROUBLESHOOTING.md) and share only
sanitized diagnostics.
