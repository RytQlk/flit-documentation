# 07 — Guardrails & Data Protection

Flit integrates Data Loss Prevention (DLP), Personally Identifiable Information (PII) detection, and content safety filters directly into the gateway proxy layer.

---

## Architectural Guardrail Pipeline

```
          Incoming Client Prompt
                     |
                     v
      +------------------------------+
      |  Presidio DLP Analyzer Layer |
      |   (Scans text before proxy)  |
      +--------------+---------------+
                     |
         Sensitive Entity Detected?
         +-----------+-----------+
         |                       |
        YES                      NO
         |                       |
         v                       v
    Action Policy?        Pass Unaltered Prompt
    +----+----+           to Downstream Model
    |         |
    v         v
 [REDACT]   [BLOCK]
    |         |
    |         +----> Return HTTP 400 Bad Request
    v                "Sensitive data detected"
 Replace with
 <EMAIL_ADDRESS>,
 <CREDIT_CARD>, etc.
    |
    v
 Send Sanitized Prompt
 to Downstream LLM Provider
```

---

## Microsoft Presidio Integration

Managed Presidio is optional. Choose a Presidio topology during
[installation](INSTALLATION.md) or enable it through
[reconfiguration](CONFIGURATION.md#safe-reconfiguration). Presidio policies
inspect incoming requests. The policy direction is fixed to **Input**.

Flit can deploy managed Microsoft Presidio analyzers to detect and handle
sensitive entities. Presidio is optional; enable it through the supported setup
or reconfiguration workflow before creating a managed policy.

### Detected Entity Categories
- **Financial & Banking**: Credit card numbers, bank account numbers, IBANs, CVVs.
- **National Identifiers**: US Social Security Numbers (SSN), UK National Insurance numbers, national tax IDs.
- **Contact & Personal Data**: Email addresses, mobile phone numbers, physical addresses.
- **Technical Identifiers**: IP addresses, MAC addresses, internal hostnames.
- **Authentication Secrets**: Detected private keys, API credentials, passwords, JWT tokens.

---

## Action Policies

Administrators can configure granular action policies per rule or across the organization:

### 1. Redact (Masking) — Default
- Replaces detected sensitive text with typed entity tokens (e.g., `<EMAIL_ADDRESS>`, `<CREDIT_CARD_NUMBER>`, `<US_SSN>`).
- **Benefit**: Protects customer and employee privacy while allowing the LLM to complete analytical, drafting, or coding tasks with full surrounding context.
- Sanitization occurs completely before the prompt leaves the organization's boundary.

### 2. Block (Strict Rejection)
- Immediately terminates the request before sending data to upstream LLM providers.
- Emits an `HTTP 400 Bad Request` with structured error details specifying the violation category without echoing the secret.

---

## Monitoring and logging safety

Open **Analytics → Guardrail analytics** to review native evaluation counts,
passed and blocked outcomes, pass and block rates, daily trends, priced and
unpriced usage, and paginated execution logs.

Counts represent guardrail evaluations rather than unique requests. Multiple
checks can run for one request, and a successful mask can count as passed.
Unavailable latency, cost, or outcome data remains unavailable rather than
being inferred.

Retained input/output snippets and reasons depend on the upstream logging
configuration and may contain sensitive content. Guardrail analytics is
administrator-only, but opening it does not enable additional logging. Review
retention and provider logging settings before using real customer data.

This guide does not claim general prompt-injection or jailbreak protection.
Only configured guardrails and their documented provider behavior are applied.

---

## Next Steps

- Explore usage metrics and token trends in [USAGE_ANALYTICS_AND_COST_OBSERVABILITY.md](USAGE_ANALYTICS_AND_COST_OBSERVABILITY.md).
- Connect external tool servers in [MCP_TOOLS_AND_EXTERNAL_AGENTS.md](MCP_TOOLS_AND_EXTERNAL_AGENTS.md).
