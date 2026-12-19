# 08 — Usage Analytics & Spend Observability

Flit presents recorded gateway usage, token flow, routing dimensions, and
calculated spend. Recent activity can take time to appear, and recorded spend
is not a guarantee of complete provider billing.

---

## Key Metrics & Observability Dimensions

| Metric | Measurement Unit | Description |
| :--- | :--- | :--- |
| **Total Requests** | Count | Aggregated volume of API completions, chat turns, and document extractions. |
| **Input (Prompt) Tokens** | Tokens | Volume of text, attachments, and system instructions ingested by models. |
| **Output (Completion) Tokens** | Tokens | Volume of generated tokens emitted by models. |
| **Calculated Spend** | USD ($) | Monetary cost calculated per turn based on exact upstream model rate cards. |
| **Active Virtual Keys** | Count | Number of unique client credentials actively dispatching traffic during the window. |
| **Classification Distribution** | Percentage (%) | Proportion of queries resolved to `low`, `medium`, and `high` tiers. |

---

## Date Range Controls & Presets

The analytics toolbar supports both rapid presets and custom date range filters:

- **Quick Presets**:
  - `Last 7 Days`: Inclusive UTC reporting window.
  - `Last 30 Days`: Rolling thirty-day interval.
  - `Last 90 Days`: Inclusive UTC reporting window.
- **Custom UTC Ranges**: Choose explicit start and end calendar days. Timezone handling is normalized to UTC to guarantee consistent reporting across distributed teams.

---

## Tier Distribution & Cost Optimization

The tier distribution visualization demonstrates how effectively the automatic classification engine is deflecting traffic:

```
+---------------------------------------------------------------+
|  Tier Distribution Breakdown (Past 30 Days)                   |
|                                                               |
|  [==========================                  ]               |
|   LOW (58%)            MEDIUM (32%)   HIGH (10%)              |
+---------------------------------------------------------------+
```

- **High `low` Percentage**: Demonstrates significant cost savings by fulfilling routine greetings, extractions, and summaries on fast, economical models.
- **Targeted `high` Utilization**: Confirms that expensive reasoning models (o1, Opus) are reserved strictly for high-value complex code, math, and architecture queries.

---

## Team & Key Attribution

Administrators can drill down into usage across distinct organizational dimensions:

1. **Spend by Team**: Identifies budget burn rate per business unit or engineering department.
2. **Top Virtual Keys**: Pinpoints individual services, batch pipelines, or development keys with the highest token velocity.
3. **Model Provider Split**: Breaks down spend across underlying vendors (Azure OpenAI vs. Anthropic vs. Google Cloud vs. OpenAI Direct).

---

## Interpretation limits

- Some reports use native LiteLLM daily aggregates and do not scan retained
  request logs.
- Older untagged activity can be absent from Flit-specific totals.
- Missing breakdown evidence is shown as unavailable or unreported rather than
  inferred.
- Estimated savings compares current recorded traffic with current High-tier
  prices. It is not a reconstruction of historical provider billing.
- Classifier overhead is reported separately from primary Flit inference.

---

## Next Steps

- Integrate external tool servers in [MCP_TOOLS_AND_EXTERNAL_AGENTS.md](MCP_TOOLS_AND_EXTERNAL_AGENTS.md).
- Review client SDK examples and API specs in [GATEWAY_API_REFERENCE.md](GATEWAY_API_REFERENCE.md).
