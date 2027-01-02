## Date: [06.12.26]
- What I tried: Set up the GitHub repository from the template and updated README.md.
- What happened: Repository is live and public.
- What's next: [Learn basic Git]
- ## 2026-12-31 to 2027-01-02: Week 3 (fit a transit, measure the radius)

**Tried**
- Notebook 03 on Kepler-10 b: quick estimate, second-pass detrending, chi-squared by hand,
  trapezoid fit, residuals, error propagation, bootstrap, batman with limb darkening, the b–k
  degeneracy, a stellar-density prior and supersampling.
- Repeated the chain on HAT-P-7 b (pass 1 vs pass 2, trapezoid, batman, pass-1 refit, period fit).
- Made the radius–period diagram with 6083 known planets from the NASA Exoplanet Archive.
- Drafted the Data and Methods sections in `report/report.tex`.

**What happened: Kepler-10 b (worked well)**
- Quick BLS estimate 1.41 R⊕. Masking the transits in pass 2 raised the depth from 174 to 186 ppm (+7%).
- Trapezoid: Rp = 1.49 ± 0.02 R⊕ (0.44σ from the published 1.47 ± 0.03). Residual rms 64 ppm vs
  61 ppm noise, and the bootstrap depth error (3.2 ppm) matched the covariance error (3.3 ppm).
- b fixed at 0 or 0.8 gave equally good fits (rms 65.11 vs 65.13 ppm) but radii of 1.41 and 1.61 R⊕.
  The implied stellar density (1.13 vs 0.36 g/cm³, catalogue 1.06 ± 0.04) picks b near 0.
- batman + density prior: Rp = 1.45 ± 0.02 R⊕ (0.53σ), b = 0.36, a/R★ = 3.40.
  Without supersampling Rp/R★ was 4% lower and b hit 0.

**What happened: HAT-P-7 b (unresolved)**
- BLS: P = 2.20529 d, depth 5859 ppm. Pass 1 to pass 2: 6439 to 6514 ppm (+1.2%).
- Trapezoid: Rp = 16.14 ± 0.44 R⊕, T14 = 4.73 h, but residual rms 519 ppm vs 65 ppm noise.
  The star's radius error dominates the error budget (2.72% vs 0.29% from the light curve).
- batman + prior: Rp = 17.34 ± 0.48 R⊕ (2.2σ high), b = 0.87, a/R★ = 2.48, implied density
  0.06 g/cm³ vs the catalogue 0.33 ± 0.03 g/cm³. The prior was not honoured, so I do not trust it.
- Pass-1 trapezoid fit: Rp changed by only −0.7% (0.2σ).
- Period fit: P = 2.204740 ± 0.000002 d, which is 0.4 s from the published value. The BLS period
  was 48 s too long, and the BLS peak half-width (0.00674 d) is far too wide to resolve that.

**Mistakes and dead ends**
- First guessed the coarse period grid (capped at 200,000 points) caused the bad fit. Re-running BLS on
  2.0–2.4 d barely changed the period or the residuals, so that was wrong.
- Current hypothesis (untested): BLS used a 2.88 h box inside a ~4.7 h transit, so its period is
  poorly pinned. The 48 s error would drift the fold by ~1 h over 77 transits. I did not refit to test this.
- Decided not to fix the 519 vs 65 ppm residual. Wrote up four possible causes as untested
  hypotheses instead (period error, limb darkening and model shape, weak density prior, R★ and detrending).
- A Colab gotcha: the `bm` lambda reads the global `e`, which I overwrote with HAT-P-7 values.

**Still to check**
- Several HAT-P-7 inputs are still unverified: R★ and M★, the published Rp and period, and the
  limb-darkening coefficients. Verify against the Archive and Claret & Bloemen (2011).

**Next**
- Finish upload of figures, README Week 3 table, Concept Checks, commit the Methods draft.
- Week 4 (notebook 04): injection–recovery. Freeze the pipeline settings first.
