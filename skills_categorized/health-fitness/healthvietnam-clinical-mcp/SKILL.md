---
name: healthvietnam-clinical-mcp
description: Connect Claude and coding agents to HealthVietnam's zero-auth Streamable HTTP MCP endpoint (https://healthvietnam.com/mcp) and WHO Asia-Pacific clinical thresholds (BMI >=23 overweight / >=25 obese, CKD-EPI 2021 eGFR, ADAG HbA1c-eAG, FIB-4, HOMA-IR) with strict Zero-PHI hygiene and red-flag escalation.
---

# HealthVietnam Clinical MCP & WHO Asia-Pacific Calculators

Use this skill when building or testing clinical education assistants, bilingual Vietnamese-English health workflows, or anthropometric/laboratory formula checks grounded in [HealthVietnam](https://github.com/healthvietnam/healthvietnam.com) and its public, zero-authentication Streamable HTTP MCP server (`https://healthvietnam.com/mcp`).

## Guardrails

1. **Zero-PHI only:** Never transmit names, phone numbers, IDs, dates of birth, raw patient transcripts, or lab attachments to public endpoints; use anonymized bounded numeric parameters only.
2. **WHO Asia-Pacific vs. global cutoffs:** Apply `BMI >= 23.0` (overweight) and `BMI >= 25.0` (obesity) with Asian waist thresholds (`>= 90 cm` men, `>= 80 cm` women; `WHtR >= 0.50`) for Vietnamese and Asia-Pacific adults.
3. **Model-specific formulas:** Pair WHO Asia-Pacific (BMI/TDEE) with CKD-EPI 2021 race-free creatinine eGFR, ADAG HbA1c-to-eAG, FIB-4 liver fibrosis screening, and HOMA-IR insulin resistance rather than conflating guidelines.
4. **Non-diagnostic & red-flag escalation:** Treat all calculator outputs and guides as educational reference only and escalate chest pain, dyspnea, focal neurological deficits, anaphylaxis, or shock immediately (`115` in Vietnam).

## Zero-Auth Streamable HTTP MCP Endpoint

- **URL:** `https://healthvietnam.com/mcp` (`12` read-only tools across `41` calculators/screeners & bilingual clinical guides)
- **OpenAPI / Agent Card:** `https://healthvietnam.com/openapi.json` · `https://healthvietnam.com/.well-known/agent-card.json`
- **Source repository (5 installable `SKILL.md` skills & 16 interactive web tools):** `https://github.com/healthvietnam/healthvietnam.com` · `https://healthvietnam.com/en/tools`
