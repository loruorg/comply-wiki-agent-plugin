---
name: compliance-check
description: Checks a repository or a company's documents against a compliance framework - SOC 2, ISO 27001, ISO 27701, HITRUST, FedRAMP, GDPR, CCPA, HIPAA, PCI DSS, EU AI Act, DORA or NIST CSF 2.0. Use it when the user asks which frameworks apply to them, what one of them needs, costs or takes, for a gap analysis or audit readiness, to answer a security questionnaire, or what to do after a breach.
---

# Compliance check

The facts come from the comply-wiki MCP server (`https://comply.wiki/mcp`, no key), never from memory: clauses, thresholds and dates change.

## Find the framework

If the user names one, go on. If not, call `find_frameworks` with the statements that are true for the company. Read what the repository says first (countries, payments, health data, customers), then ask the user only for the statements that you cannot see. The answer names the statements that you did not send: ask about those that matter. When several apply, call `shared_controls` with all of them and start with the controls that serve most. When some are in place, name them under `have` to see what is left of another one.

For "how much" and "how long", `list_frameworks` compares all of them and `get_framework` has the details of one. The ranges are for a company of about twenty people.

When the user needs a record to keep, such as a risk register, a vendor assessment or records of processing, `get_template` has the columns, example rows and an Excel file.

## Check the work

1. Call `get_checklist`. For one topic, use `search_items` or a `section`. Read the `notes` of a section first: they say when an item does not apply.
2. For each item, look for evidence and give it one state:
   - done: the repository or a document shows it. Name the file and the line.
   - partly: some of it is there. Say what is missing.
   - missing: this is where it would be, and it is not there.
   - not visible: it lives outside what you can read, such as an HR process, a signed contract or a cloud console. Say who can answer and what to ask for.
3. Do not count intent as evidence. A policy file without a sign that people follow it is "partly". A setting in example code is not evidence.

Where to look: infrastructure code and cloud configuration for encryption, network rules, backups and log retention. Authentication code for MFA, sessions and roles. CI workflows, branch rules and CODEOWNERS for change control and scans. Lockfiles and update bots for patches. Schemas and jobs for data kinds, retention and deletion. Docs for policies, the subprocessor list and the incident plan.

## Report

- Start with the gaps, items with severity `warning` first. For each: the item, its clause, what is missing, the smallest change that closes it, and the `url` of the item.
- Then what is done, with its evidence, and the open questions for people.
- Write a file only when the user wants one. A good place is `compliance/<slug>.md`.
- Change no code before the user asks for it.

## After an incident

Call `get_breach_deadlines` with the frameworks that apply and the time the incident was found. Give these first: who to tell, by when, and what starts each clock. Keep only the rows whose condition is true, and ask when you cannot tell. Then `get_checklist` with `kind: "incident"` has the steps. Tell the user to call their lawyer now.

## Limits

This is a reference, not legal advice. Never write that a company is compliant, certified or ready to pass. Only an auditor, an assessor or a regulator decides that. Send the server only framework names, search words, statement ids and the time of an incident, never code, names or customer data.
