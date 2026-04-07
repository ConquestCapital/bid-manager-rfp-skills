# Bid Manager RFP Skills

A [Claude Code](https://code.claude.com) plugin providing AI-powered skills for the full RFP and bid management lifecycle — from opportunity qualification through submission quality assurance.

## Skills

### [AI Go/No-Go Analyzer](skills/ai-go-no-go/SKILL.md)
Performs structured Go/No-Go analysis on tender and RFP documents against your company profile. Scores the opportunity across seven weighted categories (strategic alignment, competitive landscape, requirement fit, commercial viability, and more) and produces an evidence-based bid/no-bid recommendation.

### [Competitor Intelligence](skills/competitor-intelligence/SKILL.md)
Researches competitors and builds structured intelligence profiles for use in RFP responses and bid strategy. Produces company overviews, capability assessments, pricing analysis, and tactical RFP positioning recommendations — including trap questions competitors cannot easily answer.

### [Compliance Matrix Builder](skills/compliance-matrix-builder/SKILL.md)
Parses RFP and tender documents to extract every requirement, evaluation criterion, and submission instruction into a structured compliance matrix. Catches mandatory requirements buried in appendices, schedules, and T&Cs before a single word of response is written.

### [Conversational Intelligence Analyzer](skills/conversational-intelligence-analyzer/SKILL.md)
Extracts actionable prospect intelligence from sales call transcripts, discovery recordings, and meeting notes to inform stronger RFP responses. Works with MCP-connected platforms (Grain, Gong, Chorus) or accepts raw transcript files and meeting summaries.

### [Executive Summary Generator](skills/executive-summary-generator/SKILL.md)
Generates persuasive executive summaries for RFP and bid responses that lead with win themes, address prospect priorities, and set the evaluation narrative from page one. Structured around the prospect's challenge rather than the vendor's history.

### [RFP Contradiction Checker](skills/rfp-contradiction-checker/SKILL.md)
Scans a completed RFP response for internal contradictions, numerical inconsistencies, capability conflicts, and timeline mismatches between answers. Functions as a pre-submission quality gate — finds the contradictions evaluators are trained to look for.

### [Win Theme Generator](skills/win-theme-generator/SKILL.md)
Develops competitive win themes through a structured discovery conversation. Produces 2–4 specific, evidence-backed arguments for why the evaluator should choose you, mapped to stated evaluation criteria and competitive vulnerabilities. Includes guidance for weaving themes throughout an existing RFP response.

## How the Skills Work Together

The skills are designed to be used in sequence across the bid lifecycle:

```
Opportunity arrives
      │
      ▼
[AI Go/No-Go Analyzer] ──── Should we bid?
      │ (if Go)
      ▼
[Competitor Intelligence] ── Who are we competing against?
      │
      ▼
[Conversational Intelligence Analyzer] ── What do we know from sales calls?
      │
      ▼
[Compliance Matrix Builder] ── What exactly are they asking for?
      │
      ▼
[Win Theme Generator] ──────── Why should we win?
      │
      ▼
     (write the response)
      │
      ▼
[Executive Summary Generator] ─ Tie it together
      │
      ▼
[RFP Contradiction Checker] ─── Final quality gate before submission
```

Each skill's `Works Well With` section calls out the specific cross-skill workflows.

## Installation

### Via CLI (user scope)
```bash
claude plugin install bid-manager-rfp-skills
```

### Via CLI (project scope — shared with your team via version control)
```bash
claude plugin install bid-manager-rfp-skills --scope project
```

### Direct (local development)
```bash
claude --plugin-dir /path/to/bid-manager-rfp-skills
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
