# Knowledge + LLM

Knowledge + LLM reuses safe, compatible classification examples locally and
falls back to the Classifier LLM when no example is sufficiently similar. Its
goal is to avoid repeat classifier calls without guessing a tier.

The beta is global and English-only. Team-scoped knowledge, multilingual
embeddings, and portable import/export are not available.

## Adoption rule

> Build and evaluate Knowledge while Classifier LLM is active. Activate
> Knowledge + LLM only after the evidence is satisfactory.

Enabling the feature, activating a Knowledge snapshot, and activating Knowledge
+ LLM routing are three different operations:

1. The deployment flag exposes the feature and starts background workers.
2. An active snapshot determines which examples Knowledge can search.
3. The active classifier method determines whether qualified Knowledge results
   can control real `auto` requests.

## 1. Enable the feature

In `src/deployment/docker/.env`, set:

```env
KNOWLEDGE_LLM_ENABLED=true
```

Apply the setting to both services:

```bash
cd src/deployment/docker
docker compose up -d --force-recreate --wait web gateway
```

Web uses the flag to expose Knowledge administration. Gateway uses it to start
corpus, learning, snapshot, shadow-measurement, and route-telemetry workers.
Enabling it does not change the active classifier.

Optional Gateway settings are:

```env
FLIT_KNOWLEDGE_REFRESH_INTERVAL_SECONDS=10
FLIT_KNOWLEDGE_PUBLISH_AFTER_ENTRIES=200
FLIT_KNOWLEDGE_PUBLISH_MAX_AGE_SECONDS=300
```

The defaults are appropriate for normal evaluation. Change publication
thresholds only for a deliberate operational reason.

## 2. Configure the teacher

1. Add at least one active public text model in each tier.
2. Open **Routing → Classifiers → Classifier LLM**.
3. Select at least one active classifier deployment.
4. Activate **Classifier LLM** as the current method.
5. Send representative `auto` traffic and confirm that classification succeeds.

Classifier LLM is the authoritative teacher. Hybrid is supported, but only
Regex misses that call the LLM contribute teacher decisions. Regex-only mode
does not produce production teacher decisions or useful shadow comparisons.

## 3. Create a reviewed collection

1. Open **Routing → Classifiers**.
2. Expand **Knowledge + LLM readiness** and select **Open knowledge library**.
3. Enter a collection name and select **Create draft**.
4. Add up to 500 non-empty prompts. Separate bulk prompts with a blank line;
   single line breaks stay inside one prompt.
5. Save the draft, then select **Run classification**.
6. Review each teacher suggestion:
   - accept the tier;
   - correct it; or
   - exclude the prompt.
7. Approve the collection to freeze its review decisions.
8. Publish the collection.
9. Select **Activate knowledge** to create the first active snapshot.

A failed row shows a bounded error and its attempt count out of ten. Correct the
teacher configuration and retry when appropriate. An exhausted failed row must
be explicitly excluded before approval. Raw provider output is not shown or
stored in the collection response.

Published collections are read-only. Create a new draft to change examples.
When a snapshot already exists, use **Manage active Knowledge** and **Replace
active snapshot** to publish the complete next curated selection atomically.

## 4. Collect shadow evidence

Keep Classifier LLM active and send representative requests through `auto`.
For each successful teacher decision that is observed, Knowledge evaluates the
active snapshot in the background. The Classifier LLM result still controls
routing.

Open **View shadow evaluation** and review a 7-, 30-, or 90-day reporting
window. Important measures include:

- tracked shadow attempts;
- compatible and qualified matches;
- estimated classifier calls avoided;
- agreement with the teacher;
- false-cheaper results;
- shadow failures; and
- embedding, search, and total latency.

The reporting window is not a mandatory waiting period. It selects which
persisted observations are evaluated. Readiness depends on adequate,
representative evidence, not merely elapsed days.

Shadow telemetry is best effort. Queue pressure, worker shutdown, or exhausted
database retries can omit observations without affecting real requests. Treat
the report as diagnostic evidence, not billing data or a lossless traffic
counter.

## Similarity, agreement, and false cheaper

These measures answer different questions:

- **Similarity threshold:** Is the nearest compatible stored example close
  enough to propose its saved tier? The beta defaults are `0.92` for Low and
  `0.90` for Medium and High.
- **Agreement:** Did the qualified Knowledge proposal equal the real teacher
  decision?
- **False cheaper:** Did Knowledge propose a cheaper tier than the teacher?

A result can pass the semantic threshold and still disagree with the teacher.
False cheaper is the most important safety signal because it can send demanding
work to a less capable tier.

The default activation recommendation evaluates 30 days of available evidence
and requires at least 50 qualified samples, 95% accepted agreement, 0% accepted
false cheaper, and no shadow errors. This policy guides activation; it does not
change semantic matching or automatically activate routing.

## 5. Activate Knowledge + LLM routing

1. From shadow evaluation, select **Review Knowledge + LLM activation**.
2. Confirm that the report refers to the intended active snapshot.
3. Review the recommendation and any unmet conditions.
4. Select Knowledge + LLM in the active-method picker and save.

Activation below the recommendation requires an explicit rationale, which is
stored with the audited activation decision. Use this only when the risk is
understood and representative testing justifies the exception.

After activation:

- qualified compatible matches use their saved tier locally;
- missing, incompatible, below-threshold, or failed searches call the captured
  Classifier LLM teacher; and
- the evaluation page separately reports live Knowledge hits and teacher
  fallbacks.

## Background learning

Background learning does not retrain the embedding model or the Classifier LLM.
After a successful real teacher decision, a bounded background worker can:

1. canonicalize the request;
2. create an embedding with the pinned local model;
3. persist the immutable example and teacher tier; and
4. publish a new snapshot when 200 entries are pending or the oldest pending
   entry reaches five minutes.

Gateway workers poll the active snapshot every ten seconds by default and load
it independently. A worker retains its previous valid snapshot if a new one is
missing, corrupt, or cannot be compiled. Queue overflow or persistence failure
can lose an unpersisted learning event but never changes the originating
classification result.

## Operations and limitations

- The active snapshot is bounded to 50,000 entries and 128 MiB of vector data
  per Gateway worker.
- Canonical prompt text and embeddings are stored in PostgreSQL as approved
  Knowledge data. Shadow telemetry stores neither prompt text nor vectors.
- Knowledge matching requires exact compatibility for operation, modalities,
  tool and JSON-schema requirements, token bucket, policy, embedding, and
  canonicalization version.
- Active collections cannot be archived or removed until a validated
  replacement snapshot no longer includes them.
- Worker convergence is eventual; activation does not synchronously confirm
  that every worker has loaded the new snapshot.

If Knowledge administration is unavailable, confirm the flag is `true` for
both Web and Gateway and recreate both services. If collections do not
classify, confirm that Classifier LLM is configured and healthy. If shadow
attempts stay at zero, confirm an active snapshot exists and send successful
traffic through an LLM-backed Automatic method.

