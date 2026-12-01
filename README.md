# Investigating Generalisation and Continual Learning in Real-Time Agents

A research project on knowledge transfer, persistent memory, and behavioural robustness across unfamiliar interactive environments.

## Research overview

This project investigates how real-time agents acquire, retain, and transfer knowledge across unfamiliar interactive environments. The Generalist Gaming Agent competition provides an experimental setting for studying whether persistent memory improves performance, when knowledge transfers between games, and when stored experience becomes a source of error.

### Research questions

1. Does persistent memory improve performance on unfamiliar games?
2. Does knowledge acquired in one game transfer to another game with similar mechanics?
3. When does persistent memory become counterproductive through interference, outdated knowledge, or inappropriate transfer?

### Initial hypothesis

Persistent memory improves generalisation when previously acquired knowledge is relevant to the current environment, but can impair performance when the agent retrieves or applies knowledge from superficially similar yet behaviourally different environments.

## Experimental programme

The initial design considers four conditions:

| Condition | Description |
|---|---|
| A — No persistent memory | Baseline without cross-game memory |
| B — Episodic memory | Stores selected observations, actions, and outcomes |
| C — Structured knowledge | Stores reusable descriptions of mechanics, strategies, and constraints |
| D — Relevance-filtered retrieval | Retrieves stored knowledge based on its estimated relevance to the current game |

These are proposed conditions. The final implementation will depend on the competition interface and baseline agent.

## Repository structure

```text
research/       Research questions, hypotheses, literature notes, and experiment log
src/            Agent, perception, memory, planning, and evaluation code
experiments/    Reproducible experiment configurations and scripts
notebooks/      Exploratory and analysis notebooks
results/        Metrics, plots, and generated artefacts
paper/          Technical report drafts
```

## Research practice

- Record the hypothesis and experimental conditions before running an experiment.
- Keep configurations, seeds, code versions, and metrics with each run.
- Separate observations from interpretations.
- Report negative results and failure cases.
- Distinguish results on public practice games from claims about hidden competition games.
- Do not claim generalisation beyond the environments actually evaluated.

## Status

Early-stage project. Research questions and hypotheses are defined; implementation and baseline evaluation are pending.

## Competition

[Generalist Gaming Agent — Kaggle](https://www.kaggle.com/competitions/generalist-gaming-agent)

## Author

Vaibhav Satish
