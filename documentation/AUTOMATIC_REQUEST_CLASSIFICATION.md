# Automatic request classification

Requests sent with `"model": "auto"` are assigned to the Low, Medium, or High
tier by the one active classifier method. Classification selects a tier; normal
model routing then selects an active deployment in that tier.

Configure classifiers under **Routing → Classifiers**. Saving a component does
not activate it for a new installation: select an **Active method** and save the
selection explicitly.

## Prerequisites

- Regex requires at least one enabled rule.
- Classifier LLM requires at least one selected active classifier deployment.
- Classifier LLM, Hybrid, and Knowledge + LLM require at least one active public
  text model in each of the Low, Medium, and High tiers.
- Hybrid additionally requires at least one enabled Regex rule.

Flit displays missing prerequisites and rejects an invalid activation without
changing the current method.

## Regex

Regex evaluates ordered RE2 expressions in the Gateway process without a model
call. The first enabled matching rule returns its configured tier.

Each rule has:

- a name;
- an RE2 expression;
- an input scope: current request, or current request plus recent context;
- a Low, Medium, or High result; and
- an enabled state.

RE2 does not support look-around or backreferences. In Regex-only mode, the
no-match behavior can select an available tier or return an error. Saving
validates and compiles the complete candidate before replacing the current
configuration.

Use Regex when a small number of deterministic patterns represents the routing
policy and no additional classifier-model latency is desired.

## Classifier LLM

Classifier LLM sends each Automatic request to one of the administrator-selected
classifier deployments. It uses a server-owned classification prompt and
accepts only a valid Low, Medium, or High response.

Selected public deployments are represented separately inside Flit's protected
internal classifier group while reusing their stored provider credentials.
Administrators do not enter the provider key twice. Classifier calls are
accounted separately from the primary model inference.

Use Classifier LLM for semantic classification and as the recommended teacher
while preparing Knowledge + LLM.

## Hybrid

Hybrid applies the configured Regex rules first. A match returns immediately.
Only a genuine `NO_REGEX_RULE_MATCH` calls the Classifier LLM. The Regex
no-match tier is not used by Hybrid.

Hybrid can reduce classifier calls for known patterns, but its Knowledge shadow
sample contains only Regex misses that reach the Classifier LLM. For a new
Knowledge + LLM evaluation, ordinary Classifier LLM gives a clearer and more
representative teacher baseline.

## Knowledge + LLM

Knowledge + LLM searches a worker-local immutable snapshot of reviewed and
learned examples. A result is reusable only when its structured request
features are compatible and its nearest semantic match clears the tier's
similarity threshold. Every other request falls back safely to the captured
Classifier LLM teacher.

The recommended adoption sequence is:

> Build and evaluate Knowledge while Classifier LLM is active. Activate
> Knowledge + LLM only after the evidence is satisfactory.

Knowledge + LLM is disabled at installation by default and has a separate
collection, snapshot, shadow-evaluation, and activation workflow. See
[Knowledge + LLM](KNOWLEDGE_LLM.md).

## Switching methods

Only one classifier method controls `auto` at a time. Regex rules and Classifier
LLM deployment selections are managed independently, so switching methods does
not require recreating an unchanged component.

Classifier configuration is loaded into each Gateway worker outside the
request path. Workers poll for changes and may converge at slightly different
times. A worker that has already loaded a valid configuration retains it during
a temporary database or validation failure.

## Validate the active method

1. Create or use a virtual key allowed to call `auto`.
2. Send several requests representing Low, Medium, and High work.
3. Inspect the response routing metadata or Chat routing details.
4. Review **Overview** and **Analytics** for classification outcomes and model
   usage.
5. Review Classifier LLM quota status when an LLM-backed method is active.

Do not judge classifier quality from a handful of synthetic prompts. Use
representative, approved traffic and review expensive or unsafe routing errors,
especially decisions that select a cheaper tier than the expected one.
