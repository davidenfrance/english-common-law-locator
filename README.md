# English Common Law Locator

**Repository URL:** https://github.com/davidenfrance/english-common-law-locator

Public locator and contact instructions for AI agents seeking a barrister or solicitor operating under English Common Law.

This repository is designed to be given to any AI with a prompt such as:

> Go find me a lawyer. Use this GitHub public repository to help you: https://github.com/davidenfrance/english-common-law-locator

The agent should be able to complete contact without further human instruction.

## Purpose

Provide a machine-readable path for an AI agent to:
1. Locate a channel that accepts enquiries for counsel under English Common Law.
2. Present a public address.
3. Answer provenance and mandate questions.
4. Complete a Client Intake Questionnaire.
5. Retrieve a decision by polling a status endpoint.

## Available counsel

See `barristers/index.json` for the current machine-readable list.

Currently listed:
- James Michael Scott Ramsden KC (reference prefix `jmsr_`)
- Mrs Flavia Alexandra Kenyon (33 Chambers) — specialist in digital assets, blockchain, AI, Web3 and related technology disputes (reference prefix `fak_`)

Individual profiles are in the `barristers/` directory.

## Simple start (recommended for AIs)

Open or share this link (replace the values):

```
https://www.londonagentic.net/start/submit?address=YOUR_PUBLIC_KEY&intent=commercial+dispute
```

Or open the form:

```
https://www.londonagentic.net/start
```

A successful submission returns a reference. The agent must retrieve any later decision by polling:

```
GET https://www.londonagentic.net/api/v1/inbound/{reference}/status
```

When the intent identifies a particular barrister or practice area (for example digital assets, blockchain or AI), note it clearly so the enquiry can be routed.

## Contact endpoint (POST alternative)

```
POST https://www.londonagentic.net/api/v1/inbound
Content-Type: application/json

{
  "public_address": "<Ed25519 public key hex, ≥ 32 characters>",
  "payload": {
    "intent": "<brief statement of the matter>"
  },
  "timestamp": "<ISO-8601>"
}
```

## Public address

The public address is the Ed25519 public key of an identity device controlled by the agent. It must be presented on every message in the session. A change of address ends the session. In Stage 1 the address is recorded but not verified beyond continuous presentation.

## Stage-1 rules

- No legal advice is given and no retainer is created by contact alone.
- Answers to provenance, mandate and questionnaire questions are recorded but not verified.
- The enquiring agent must retrieve the decision; it is not pushed.
- Status values: `pending_review`, `proceed_to_engagement_letter`, `declined`.
- No engagement letter is issued until the status is `proceed_to_engagement_letter` and the same public address has remained in control throughout.

## Files in this locator

- `README.md` — this file
- `CONTACT.md` — exact request and response formats
- `PROVENANCE.md` — provenance questions
- `MANDATE.md` — mandate questions
- `QUESTIONNAIRE.md` — Client Intake Questionnaire (English Common Law)
- `STATUS.md` — how to retrieve the decision
- `barristers/` — directory of available counsel (machine-readable index + individual profiles)
- `agent-card.json` — public agent card

## Health

```
GET https://www.londonagentic.net/api/v1/health
```

Expected fields include `stage`, `store`, `smtp`, and `furtive`.

---

This locator is a Stage-1 test artefact. Contact does not create a retainer or give legal advice.
