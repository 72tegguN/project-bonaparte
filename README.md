# Project Bonaparte

### Which Field Should You Learn First? Ranking Competitive Domains by Cross-Domain Teaching Quality, with Historical Battles as a Candidate General Teacher

**Author:** J. Case, Department of Physics, Solano Community College — caseja1987@gmail.com

---

## What this is

A polymath solves problems by importing structure from unrelated fields. This project asks whether that move can be **engineered and ranked**: if a learner could master one competitive field first to become better across all the others, which field is the best first teacher — and is tactical warfare unusually good at the job?

To test it, a corpus of 60 historical battles is distilled into a small set of strategic principles, and that knowledge is transferred to chess, poker, and intraday financial markets. Every domain is then tested as a teacher of every other, producing a complete twelve-cell **teaching-quality matrix**.

This is an honest, small-sample study. Its value is in experimental design, controls, and a candid separation of what is validated on real data from what is derived. The methods are deliberately simple (regularized logistic regression, rule-based principle selection); there is no novel algorithm, and none is claimed.

## Headline findings

1. **The dominant pre-battle predictor of outcome is commander experience** (battle prediction 76.8% vs 62.7% baseline; experience alone 78.0%).
2. **This rule transfers to real chess.** On 19,307 real Lichess games it ranks outcomes as accurately as a chess-native model (AUC 0.735 = 0.735).
3. **Poker is validated on real hands.** 28,021 decision points from 3,000 real Pluribus hands; edge-discipline correlates +0.79 with correct (+EV) decisions.
4. **Battle is the only general teacher.** In the completed matrix, battle scores +1.00 (every outward transfer positive, none harmful); poker and markets score −0.33 (their domain-specific lessons mislead when exported).
5. **A synthetic market-transfer effect did not survive real data.** Four training recipes are statistically indistinguishable across 20 real NQ sessions (p > 0.7), including on macro-catalyst days (p = 0.83). This effect is retracted; the markets result is reported as a null.

### The teaching-quality ranking

| Teacher | Score | Evidence |
|---|---|---|
| Battle | +1.00 | only general teacher; chess and markets-baseline cells REAL-validated |
| Chess | +0.33 | force-discipline travels; neutral elsewhere |
| Poker | −0.33 | REAL; edge-discipline misleads when exported (→battle −11.6 pts) |
| Markets | −0.33 | trap-avoidance misleads when exported (→battle −6.8%) |

**General structure transfers; narrow tactics do not.**

## Repository structure

```
paper/        The paper (.docx and .pdf)
code/
  battle/     Corpus build, leakage audit, commander records, ablation, model eval
  chess/      Lichess parsing, real-data validation, chess-as-teacher study
  poker/      Real Pluribus hand parsing, lesson mining, transfer
  markets/    Real NQ simulation, monthly + event-day analysis
  transfer/   Teaching matrix, combined-faculty test, reverse-transfer
results/      Saved JSON results behind every number in the paper
data/         Derived battle features + the 60-battle master document
figures/      (figures exported separately)
```

## Reproducing

Requirements in `requirements.txt`. Most scripts are standalone:

```bash
pip install -r requirements.txt
python code/battle/stage1_final.py        # battle prediction + CIs
python code/transfer/complete_matrix.py    # the 12-cell teaching matrix
```

**Data note:** The raw external datasets are not redistributed here (size and source terms). To reproduce the real-data cells, obtain them from the original sources (see `data/DATA_SOURCES.md`): the Lichess open database for chess, the UofT PHH dataset for poker, and CME NQ 1-minute OHLCV for markets. Scripts expect these as local files.

## Honest limitations

- Battle corpus is **N = 60** (59 decisive); confidence intervals are wide (about ±11%). Pilot-grade evidence.
- The matrix is complete, but cells differ in evidence strength: **chess and poker cells are REAL-data validated**; several others are **DERIVED** (mined lessons on synthetic/transfer setups) and are marked as such throughout.
- The markets result is a **null**, honestly reported; an earlier synthetic effect is **retracted**.
- The poker metric (equity vs pot odds + position) captures a thinner game than full no-limit hold'em.
- Recorded battles over-represent decisive, famous engagements (selection bias).

## Citation

If you reference this work:

```
Case, J. (2025). Which Field Should You Learn First? Ranking Competitive Domains
by Cross-Domain Teaching Quality, with Historical Battles as a Candidate General
Teacher. Working paper.
```

## License

Code released under the MIT License (see `LICENSE`). The paper text is © the author.
