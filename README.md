# PDF effects in high-mass Drell-Yan SMEFT analyses across the flavour space

This repository hosts machine-readable ancillary files for the numerical results associated with this paper.

Authors:

- David Marzocca
- Manuel Morales-Alvarado

Affiliation:

- INFN, Sezione di Trieste, Via Bonomea 265, 34136 Trieste, Italy

The numerical files support the paper's study of high-mass Drell-Yan constraints on semileptonic SMEFT operators, comparing fixed and profiled parton-distribution treatments across quark-flavour scenarios and HL-LHC projections.

## Status

The repository currently contains:

- one-parameter 95% CL interval tables for all scenarios and analysis setups, in `results/`;
- quartic polynomial surrogates for the nuisance-profiled `chi^2`, in `approximate-chi2/`.

Paper identifiers:

- arXiv: [2607.07791](https://arxiv.org/abs/2607.07791)
- DOI: TBD
- Journal reference: TBD

## Likelihood

All files correspond to the revised analysis of the paper. In each bin, the SM, interference, and EFT-squared cross sections depend quadratically on the 80 Hessian PDF nuisance parameters, including all mixed nuisance terms, so PDF-EFT cross terms are retained. PDF variations rescale the Drell-Yan component of the background prediction, and experimental systematics enter through log-normal nuisance parameters. Fits to current CMS data use the 400-3500 GeV range (20 of the 24 bins), because the 3.5-10 TeV bins have no observed events; HL-LHC projections use all 24 bins.

## Repository layout

```text
metadata/
  paper.yaml            Paper metadata and citation placeholders.
  conventions.md        Naming, units, and scenario conventions.
  coefficients.yaml     Wilson-coefficient labels and flavour patterns.
  operator-map.md       LFU computer names and rendered LaTeX labels.
  operator-map.yaml     Machine-readable version of the LFU operator map.
  datasets.yaml         Dataset and projection labels.
  chi2-surrogates.yaml  Machine-readable description of the chi^2 surrogate bundles.

results/
  cms-current/          Current CMS high-mass dilepton results.
  hl-lhc/               HL-LHC sensitivity projections.

approximate-chi2/
  README.md                        Usage, coordinate ordering, and validation summary.
  quartic_chi2_approximation.pdf   Note on the construction and validation of the surrogates.
  mathematica/QuarticChi2CSV.nb    Mathematica loader for the surrogate chi^2 expressions.
  chi2_data/                       CSV bundles defining the six quartic surrogates.

notes/
  PDF_Impact_on_Flavourful_Drell_Yan_SMEFT_Constraints.pdf   Paper manuscript.
```

The result directories are organized by physics scenario and analysis setup. Empty directories are retained with `.gitkeep` files until numerical tables are added.

## Result categories

- `wy`: flavour-universal `W` and `Y` parameter scenario.
- `lfu`: lepton-flavour-universal SMEFT scenario with resolved quark flavour.
- `flavour-general`: separate electron and muon coefficient fits.

Dataset labels:

- `cms-current`: current CMS Run-II high-mass dilepton data.
- `hl-lhc`: high-luminosity LHC projections.

HL-LHC setup labels:

- `angular`: results using the two Collins-Soper angular bins.
- `no-angular`: results after merging angular bins (`lfu` scenario).
- `rsyst-0p2`: projected systematic covariance scaled by `r_syst = 0.2`.

## Approximate profiled chi^2

`approximate-chi2/` provides fast analytic approximations to the fully profiled likelihood, so that the constraints can be reused in external fits or global analyses without re-running the nuisance profiling. Each surrogate is a fourth-degree polynomial in 18 Wilson coefficients, fitted to exact profiled `chi^2` evaluations of the likelihood described above, in which both PDF and experimental systematic nuisances are profiled. Six surrogates are provided: the `lfu` scenario and the electron-only and muon-only sectors of the `flavour-general` scenario, each for `cms-current` and for the `hl-lhc` `angular`/`rsyst-0p2` projection.

The surrogates are finite-domain approximations with measured residuals of a few tenths to about one unit of `chi^2` in the 18-dimensional inference region, and larger tails; they are not precision replacements for exact profiling. The CSV bundles in `approximate-chi2/chi2_data/` are self-describing, and `approximate-chi2/mathematica/QuarticChi2CSV.nb` reconstructs the `chi^2` expressions in Mathematica. See `approximate-chi2/README.md` for the coordinate ordering, the evaluation formula, the supported domain, and the validation summary, and `approximate-chi2/quartic_chi2_approximation.pdf` for the full description.

## Citation

Please cite the paper associated with this repository, [arXiv:2607.07791](https://arxiv.org/abs/2607.07791). See `CITATION.cff` for a machine-readable citation. The DOI and journal information will be added once available.
