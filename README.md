# Quotient

**Measure how you think, who you are and how you love.**

Quotient is a free website (also installable as an app) with three assessments built on peer-reviewed instruments:

| Assessment | Instrument | Items | Output |
|---|---|---|---|
| Reasoning | Original ICAR/Raven-style items | 44 | IQ estimate with 95% interval, percentile, subtest profile |
| Personality | IPIP 50-item Big-Five markers (Goldberg, 1992) | 50 | Big Five percentiles vs. 15,657 adults |
| Couples | Couples Satisfaction Index CSI-4 + ECR-S attachment | 16 per partner | Satisfaction vs. cut-off, attachment map, pattern insights |

## Reasoning test

44 original items in five formats used by research tests such as ICAR and Raven's Progressive Matrices:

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

## Personality test

- Public-domain IPIP 50-item Big-Five factor markers (Goldberg, 1992), five-point accuracy scale
- Norms computed from the Open-Source Psychometrics Project IPIP Big Five dataset: adults 18–80 with complete answers (N = 15,657)

| Trait | Mean | SD |
|---|---|---|
| Extraversion | 30.40 | 9.14 |
| Agreeableness | 38.88 | 6.97 |
| Conscientiousness | 34.08 | 7.24 |
| Emotional stability | 29.48 | 8.63 |
| Openness / intellect | 39.21 | 6.19 |

## Couples test

- Both partners answer privately on one device (or one partner alone)
- Relationship satisfaction: CSI-4 (Funk & Rogge, 2007), 0–21, distress cut-off 13.5
- Attachment: ECR-S (Wei et al., 2007), anxiety and avoidance (6 items each, 1–7 scale), mapped to secure / anxious / avoidant / fearful
- Joint insights: both secure, anxious–avoidant pairing, satisfaction gaps, scores below cut-off

## Reasoning comparisons

- Population bands (deviation IQ, SD 15)
- Occupational averages from the Wisconsin Longitudinal Study (Hauser, 2002)
- Terman's gifted sample (1925)
- Cox's (1926) historiometric estimates for 25 historical figures, raw and Flynn-adjusted

## Limitations

Reasoning item parameters were set by design, not estimated from a norming sample. The result is an informed estimate for curiosity and self-reflection. It is not a clinical assessment. The useful range is roughly 57–142.

## Run locally

Any static server works, for example `python3 -m http.server`, then open http://localhost:8000. The service worker registers only over HTTPS (or localhost when served).

## Features

- Installable on Android, iOS and desktop; works offline after the first visit
- Light and dark themes (follows the system by default, with a manual toggle)
- Mobile-first layout, keyboard shortcuts (1–6 / A–F, Enter)
- Results and history stay in your browser only

## References

Condon & Revelle (2014), *Intelligence* 43:52–64 · Goldberg (1992), *Psychological Assessment* 4:26–42 · Funk & Rogge (2007), *Journal of Family Psychology* 21(4) · Wei et al. (2007), *Journal of Personality Assessment* 88(2) · Cox (1926), *Genetic Studies of Genius* Vol. II · Hauser (2002), CDE Working Paper 98-07 · Pietschnig & Voracek (2015), *Perspectives on Psychological Science* 10(3) · Trahan et al. (2014), *Psychological Bulletin* 140(5) · Embretson & Reise (2000), *Item Response Theory for Psychologists*.

---

Made with ♥ by [rkthsharma.netlify.app](https://rkthsharma.netlify.app)
