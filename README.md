# comply.wiki for AI agents

A plugin for Claude, Claude Code, Codex, Cursor and Gemini CLI. Your agent reads the compliance checklists of [comply.wiki](https://comply.wiki) and checks your repository against them: SOC 2, ISO 27001, ISO 27701, HITRUST, FedRAMP, GDPR, CCPA, HIPAA, PCI DSS, the EU AI Act, DORA and NIST CSF 2.0.

It has two parts: the address of a read-only MCP server, `https://comply.wiki/mcp`, and the `compliance-check` skill, which tells the agent how to collect evidence and report gaps. It is free and needs no key.

## Install

### Claude Code

```sh
claude plugin marketplace add loruorg/comply-wiki-agent-plugin
claude plugin install comply-wiki@comply-wiki
```

### Codex

```sh
codex plugin marketplace add loruorg/comply-wiki-agent-plugin
codex plugin add comply-wiki@comply-wiki
```

### Gemini CLI

```sh
gemini extensions install https://github.com/loruorg/comply-wiki-agent-plugin
```

### Claude, ChatGPT, Cursor, VS Code and others

Add the MCP server by its address. [The setup page](https://comply.wiki/integrations/mcp) has the steps for each.

## Use

- Which compliance frameworks apply to us?
- Check this repository against the access control section of SOC 2. For each item, say what is done, where the evidence is and what is missing.
- We have SOC 2. What work is left for ISO 27001?
- A laptop with patient data was stolen. What does HIPAA ask us to do, and by when?

## The tools

| Tool | What it gives |
| --- | --- |
| `find_frameworks` | The frameworks that apply, from facts about the company, and the first steps |
| `list_frameworks` | Every framework side by side: when it applies, cost, time, issuer and renewal |
| `get_framework` | Scope, exemptions, cost, time, dates and primary sources of one framework |
| `get_checklist` | The checklist of one framework, or its steps for an incident |
| `search_items` | Items about a topic or a clause, in every checklist |
| `shared_controls` | Controls that several frameworks share, and what a framework you have leaves open of another |
| `get_breach_deadlines` | Who to tell after a breach and by when, with the due times when you give the start |
| `get_template` | A record to fill in as Excel or CSV: risk register, vendor assessment, access review, ROPA, breach table, offboarding, AI inventory |
| `upcoming_dates` | Coming dates, soonest first |

## What it sends

The plugin runs no code on your computer. The server gets the arguments of each tool call, such as the name of a framework or a search word, and does not store them. Your code stays with your agent.

comply.wiki is a reference, not legal advice. An agent sees a repository, not how your company works, so its report does not replace an auditor.

## Star History

<a href="https://gitdebt.com/loruorg/comply-wiki-agent-plugin?ref=readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.gitdebt.com/api/repos/loruorg/comply-wiki-agent-plugin/chart.svg?theme=dark&animate=1" />
    <img alt="Cumulative GitHub stars for loruorg/comply-wiki-agent-plugin over time" src="https://api.gitdebt.com/api/repos/loruorg/comply-wiki-agent-plugin/chart.svg?theme=light&animate=1" />
  </picture>
</a>

## Contributors

<a href="https://gitdebt.com/loruorg/comply-wiki-agent-plugin?ref=readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.gitdebt.com/api/repos/loruorg/comply-wiki-agent-plugin/stats/contributors.svg?theme=dark&animate=1" />
    <img alt="Everyone who has landed commits in loruorg/comply-wiki-agent-plugin, ranked by commit count" src="https://api.gitdebt.com/api/repos/loruorg/comply-wiki-agent-plugin/stats/contributors.svg?theme=light&animate=1" />
  </picture>
</a>

## License

The plugin is under the [MIT license](LICENSE). The checklist text is under the [comply.wiki terms](https://comply.wiki/terms): free to use and adapt in your own work, client work included.
