# Master AI Orchestrator Docs

Created: 2026-05-27 11:09:49 -07:00

This folder documents the first three-agent oversight run for the platform. The strategic target is a long-horizon path toward $1B in value creation. This is a target, not a revenue promise.

The local platform context is `autoresearch`: an autonomous loop where agents inspect a system, form a hypothesis, run or design an experiment, measure the result, keep what improves the metric, discard what does not, and repeat.

## Active Agents

| Agent | Tool nickname | Agent id | Primary lane |
| --- | --- | --- | --- |
| Aurora | Gauss | 019e6aa0-39e8-7b20-a6da-22d2ca244af7 | Content assets, audience segments, monetization wedges |
| Borealis | James | 019e6aa0-4dce-74c1-9870-def4fc508d41 | Growth, distribution, partnerships, audience compounding |
| Caldera | Huygens | 019e6aa0-61ba-76c0-b82c-e7d6ff19c9ca | Operating model, oversight, metrics, governance |

## Orchestrator Objective

Build a repeatable agent oversight system that can:

1. Let agents choose promising platform content or capabilities.
2. Force every recommendation through an Andrej-style loop.
3. Capture evidence, assumptions, risks, and decision logic.
4. Convert successful loops into reusable operating instructions.
5. Improve future models and agent teams by comparing strategy quality, evidence quality, and execution quality.

## Files

- `agent_registry.tsv`: machine-readable roster for active and future agents.
- `agent_reports_2026-05-27.md`: captured agent outputs and master notes.
- `andrej_loop_protocol.md`: shared loop contract every agent should follow.
- `run_log_2026-05-27.md`: human-readable launch log and current oversight state.
- `launch_prompts_2026-05-27.md`: exact agent launch prompts for reproducibility.
- `nautilus_agent_plans_2026-05-27.md`: second-pass trading-algo plans from Aurora, Borealis, and Caldera.
- `nautilus_readiness_2026-05-27.md`: platform readiness verdict for Nautilus Trader historical testing.
- `synthesis_2026-05-27.md`: master orchestrator synthesis from the three reports.
- `signed_run_artifact_spec.md`: first spec for verifiable experiment submissions.
- `loop_events.tsv`: append-only event log template for agent loop outcomes.
- `money_agent_wave_2026-05-27.md`: active free-choice money-agent wave.
- `orchestrator_scorecard.tsv`: scorecard template for comparing agent quality.

## Non-Negotiables

- No agent may claim guaranteed revenue.
- Every agent must state assumptions and unknowns.
- Every loop needs a decision: keep, discard, revise, or escalate.
- Strategy must become measurable before it becomes policy.
- The orchestrator should reward useful evidence, not confident language.
