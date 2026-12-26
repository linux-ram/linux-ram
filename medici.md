# Medici at Cogdroid Systems

Live site: [medici.cogdroid.com](https://medici.cogdroid.com)

<img src="https://github.com/linux-ram/linux-ram/raw/main/assets/tag-agentic-ai.svg" alt="Agentic AI" height="16" /> <img src="https://github.com/linux-ram/linux-ram/raw/main/assets/tag-validator-gates.svg" alt="Validator Gates" height="16" /> <img src="https://github.com/linux-ram/linux-ram/raw/main/assets/tag-deterministic-replay.svg" alt="Deterministic Replay" height="16" /><br>Medici is an AI strategy department from Cogdroid Systems. It turns a business question into a board-ready strategy report and deck. It is live with pilot users.

## How it works

- **Market research:** Marco Polo searches the live web, profiles established companies and maps gaps in the market. It can also use private documents uploaded for the session.
- **Research review:** Galileo, the research editor, checks named companies, funding rounds and figures against the sources that were retrieved, and Marco Polo revises.
- **Your review:** by default, each session pauses so you can read and edit the research briefing before the strategy is written.
- **Growth strategy:** Michelangelo writes the strategy from the briefing you approved.
- **Strategy review:** Brunelleschi, the strategy editor, checks that the plan is consistent and that its recommendations trace back to the research, and Michelangelo revises.

## What you get

A report in 11 sections, including an executive summary, market opportunities, growth strategy, pricing model, partnership strategy, compliance notes, engineering directives, a 30/60/90 day plan, MVP features, team structure and resource requirements. It can be exported as a document and a board deck. Each report carries a SHA-256 fingerprint, so a reader can confirm the document has not changed since it was produced.

## How Medici Keeps Agent Output Reliable

A validator gate checks each agent result before it is accepted. When a check fails, the run goes through a deterministic replay harness that reproduces the failure and checks for regressions before the agent tries again.

```mermaid
flowchart TD
  A[Task / Input] --> B[Agent Execution]
  B --> C{Validator Gate}
  C -->|Fail| E[Deterministic Replay Harness]
  C -->|Pass| D[Verified Output]
  E --> F[Regression Check]
  F --> B
  F ~~~ D
```

[Back to profile](https://github.com/linux-ram)
