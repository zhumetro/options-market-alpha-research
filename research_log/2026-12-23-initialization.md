# Research Log — 2026-12-23

## Milestone: Public project initialization

Created the public repository `zhumetro/options-market-alpha-research` and established its initial scope as an independent quantitative research journal, rather than a software or system-development project.

## Research direction agreed

Two connected branches will be investigated in parallel:

1. Implied-volatility skew and the shape of the volatility surface.
2. Directional information potentially contained in options-market pricing and activity.

The empirical destination is WorldQuant BRAIN, using Option6 data where available and appropriate.

## Decisions

- Publish the research question and initial hypotheses before empirical testing.
- Label all initial claims as hypotheses, not discoveries.
- Keep literature findings separate from the author's own proposed mechanisms.
- Verify Option6 field definitions and coverage before selecting formulas.
- Record negative results, revisions, and reasons for changing the research design.
- Do not begin with software development or premature Fast Expression construction.

## Open questions

- Which Option6 fields are available and what exactly does each field represent?
- Can comparable call/put observations be matched by moneyness and maturity?
- Which skew definition is supported by the data?
- Are option activity measures available, or will the first tests be price/IV-based?
- Which forward-return horizons are feasible and meaningful on BRAIN?

## Next action

Build an Option6 field map, beginning with exact field names, descriptions, units, coverage, and update characteristics. Then select the first defensible skew measure and construct the first BRAIN Alpha experiment.

## Integrity note

This entry records the project initialization and research decisions as of this date. It does not claim that any proposed signal has predictive power.
