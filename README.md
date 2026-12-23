# Options Market Alpha Research

**Language:** English | [简体中文](README.zh-CN.md)

**Independent research journal on options-market information and equity-return predictability.**

This repository records an ongoing independent quantitative research project investigating whether information embedded in listed equity options contains useful information about subsequent U.S. equity returns.

The project is a research record, not a software product. It documents the evolution of research questions, hypotheses, literature review, data-field assessment, indicator design, empirical tests, negative results, revisions, and conclusions.

## Central research question

> Can information embedded in the options market help predict future equity returns, particularly before that information is fully reflected in the underlying stock market?

The question is open. Predictive power, economic significance, robustness, and incremental value must be established empirically rather than assumed.

## Initial research directions

### 1. Implied-volatility skew and surface structure

Study whether the cross-sectional shape of implied volatility across option strikes and maturities contains information about future underlying-equity returns.

Initial topics:
- Put-versus-call implied-volatility differences at comparable moneyness and maturity.
- Out-of-the-money (OTM) put and call implied volatility.
- Skew level, changes in skew, and alternative normalizations.
- Curvature and the broader implied-volatility smile.
- Differences across option maturities.
- Whether skew-related signals add information beyond underlying returns, realized volatility, and other conventional controls.

### 2. Directional information in options markets

Study whether option prices and, where suitable data are available, option trading activity reveal asymmetric expectations or demand associated with future equity returns.

Initial topics:
- Put-versus-call activity and demand proxies.
- Changes in option-implied distributions and their asymmetry.
- Whether directional measures distinguish expected downside risk from expected upside opportunity.
- Whether the information is incremental to price, volume, and volatility signals.

These are research questions, not established findings. Each proposed measure must be checked against the actual definitions, coverage, and limitations of the available dataset.

## Research workflow

1. Define a falsifiable research question.
2. Review relevant academic literature and distinguish published findings from our own hypotheses.
3. Inspect the available WorldQuant BRAIN Option6 data fields and their definitions.
4. Design indicators only where the data support a defensible construction.
5. Formulate and test Alpha hypotheses in WorldQuant BRAIN.
6. Evaluate predictive performance, robustness, turnover, and possible confounds.
7. Record unsuccessful experiments and revise or reject hypotheses when warranted.
8. Publish dated research updates and preserve the reasoning behind each change.

## Research principles

- **Hypotheses are not findings.** Proposed mechanisms and expected directions are labelled as untested until supported by evidence.
- **No hindsight rewriting.** Preserve failed tests, revisions, and the reasons for changing direction.
- **Reproducibility.** Record data fields, definitions, transformations, test horizons, settings, and evaluation dates where available.
- **Literature integrity.** Attribute prior research and do not present established academic results as original discoveries.
- **Data discipline.** Do not publish proprietary or restricted platform data; document field names and derived research methods only to the extent permitted by applicable terms.
- **Incremental value matters.** A signal should be evaluated against relevant baselines and controls, not only by its standalone backtest.

## Repository structure

- `research/` — research questions and overall scope.
- `literature/` — paper notes and literature synthesis.
- `hypotheses/` — falsifiable hypotheses and proposed mechanisms.
- `methodology/` — data assessment, indicator definitions, and validation design.
- `experiments/` — experiment specifications and results, including negative results.
- `findings/` — evidence-backed conclusions and limitations.
- `research_log/` — dated research diary and decision history.
- `references/` — bibliographic references.

## Current status

**Stage:** Initial hypothesis formation.

**Not yet established:** Whether Option6 fields can construct robust skew or directional measures, and whether any such measures predict future equity returns.

The first empirical work will begin with a careful review of Option6 field definitions and availability before committing to specific formulas or Alpha expressions.

## Author and attribution

Research author: **zhumetro**

This repository records the author's independent research process. AI tools may be used as research and writing assistants; research decisions, interpretation, and final conclusions should be reviewed and confirmed by the author.

See [COPYRIGHT](COPYRIGHT) for the repository's rights notice.

---

*Research initiated: 2026-12-23*
