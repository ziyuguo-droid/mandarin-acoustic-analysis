# Mandarin Acoustic Analysis Toolkit

This toolkit accompanies my MA phonetics study comparing the Mandarin negator *bu* in sentential negation (SN) and negative potential complements (NPC). It includes Praat tools for reviewing speech annotations and R scripts for checking acoustic measurements, fitting mixed-effects models, and visualising fundamental frequency (F0) contours.

## How this repository relates to the thesis

The thesis analysis used a stepwise random-effects procedure. When simplification was needed, it removed the construction slope with the smallest estimated variance and retained the intercepts. The Writing Sample reports 95% confidence intervals for model coefficients based on the t distribution with Satterthwaite degrees of freedom.

The [historical public script](https://github.com/ziyuguo-droid/mandarin-acoustic-analysis/blob/ec053d16db0fdf6919a0044fce1287c1152f67b1/analyze_acoustics.R) illustrates the slope-removal procedure, but computes profile-likelihood intervals. The current toolkit also uses profile-likelihood intervals and keeps the chosen random-effects structure explicit. Its default fits retain construction slopes by speaker and item. Treat the public scripts as examples of the workflow. Exact reproduction of the thesis tables would require the original analysis inputs and the thesis interval calculation.

## Try it with synthetic data

Install R packages `lme4` and `lmerTest`. From the repository directory, run:

```sh
Rscript analyze_acoustics.R synthetic_measurements.csv results/demo --block
Rscript plot_f0_contours.R synthetic_measurements.csv results/contours
```

Use a new output directory for each run. The [example CSV](synthetic_measurements.csv) is simulated and contains no participant observations. For a small preview, the first five F0 bins of one synthetic token are shown below, in semitones relative to the reference.

| Position in vowel | 5% | 15% | 25% | 35% | 45% |
| --- | ---: | ---: | ---: | ---: | ---: |
| Synthetic F0 | 3.82 | 3.39 | 2.85 | 2.44 | 1.99 |

## Scripts and documentation

- `check_textgrids.praat`: inspect, replay and label intervals in Praat, then save reviewed TextGrid copies. Leave `Test_actions` set to `none` for manual use.
- `analyze_acoustics.R`: check token-level CSV inputs and fit crossed speaker/item models for supplied measurements.
- `plot_f0_contours.R`: plot descriptive, equally speaker-weighted F0 contours across ten time bins.
- `generate_synthetic.R` and `run_tests.R`: regenerate the example CSV and run the test suite.

See [USAGE.md](USAGE.md) for input formats, model settings and output interpretation. Acoustic measurements must be extracted and checked upstream. The scripts were developed with Codex assistance. Real participant recordings, annotations, data and fitted study models are not distributed. [MIT licence](LICENSE).
