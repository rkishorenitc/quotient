# Quotient

**A fluid-reasoning IQ estimate, scored the way psychometricians score.**

Quotient is a free, installable web app (PWA) with 44 original items in five formats used by research tests such as ICAR and Raven's Progressive Matrices:

| Part | Items | What it targets |
|---|---|---|
| Number series | 9 | Inductive / quantitative reasoning |
| Letter series | 7 | Inductive reasoning |
| Matrix reasoning | 10 | Fluid reasoning (rule-generated 3×3 matrices) |
| Mental rotation | 6 | Visual-spatial reasoning |
| Verbal & logical reasoning | 12 | Verbal-deductive reasoning |

## Scoring

- 3-parameter logistic IRT model with the guessing floor set to 1 / number of options
- Expected-a-posteriori (EAP) ability estimate over a standard-normal prior
- IQ = 100 + 15θ, with a 95% interval from the posterior SD, percentile, Wechsler-style classification and rarity
- Subtest indices, response-quality checks (rushing, skipping, time-outs) and an item-by-item review

## Comparisons

- Population bands (deviation IQ, SD 15)
- Occupational averages from the Wisconsin Longitudinal Study (Hauser, 2002)
- Terman's gifted sample (1925)
- Cox's (1926) historiometric estimates for 25 historical figures, raw and Flynn-adjusted

## Limitations

Item parameters were set by design, not estimated from a norming sample. The result is an informed estimate for curiosity and self-reflection. It is not a clinical assessment. The useful range is roughly 57–142.

## Run locally

Any static server works, for example `python3 -m http.server`, then open http://localhost:8000. The service worker registers only over HTTPS (or localhost when served).

## Features

- Installable on Android, iOS and desktop; works offline after the first visit
- Light and dark themes (follows the system by default, with a manual toggle)
- Mobile-first layout, keyboard shortcuts (1–6 / A–F, Enter)
- Results and history stay in your browser only

## References

Condon & Revelle (2014), *Intelligence* 43:52–64 · Cox (1926), *Genetic Studies of Genius* Vol. II · Hauser (2002), CDE Working Paper 98-07 · Pietschnig & Voracek (2015), *Perspectives on Psychological Science* 10(3) · Trahan et al. (2014), *Psychological Bulletin* 140(5) · Embretson & Reise (2000), *Item Response Theory for Psychologists*.

---

Made with ♥ by [rkthsharma.netlify.app](https://rkthsharma.netlify.app)
