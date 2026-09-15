# Quartic approximation to the profiled Drell-Yan SMEFT chi^2

This directory provides fast analytic surrogates for the nuisance-profiled
Drell-Yan SMEFT likelihood used in the paper. Each surrogate is a fourth-degree
polynomial in 18 Wilson coefficients, fitted to exact profiled `chi^2`
evaluations in which both the PDF and the experimental systematic nuisance
parameters are profiled. They correspond to the `profiled` PDF treatment of the
interval tables in `results/`.

The construction, training, validation, and CSV conventions are documented in
the accompanying note, [`quartic_chi2_approximation.pdf`](quartic_chi2_approximation.pdf).
The surrogates are intended for use in the inference region around the best
fit; they should not be assumed to reproduce the far tails of the likelihood.

## Contents

```text
approximate-chi2/
  README.md                        This file.
  quartic_chi2_approximation.pdf   Note describing construction, validation, and CSV format.
  mathematica/
    QuarticChi2CSV.nb              Loader that reconstructs the chi^2 expressions from the CSV files.
  chi2_data/
    <dataset>_<space>_boxscan_v1_quartic_coefficients_<part>.csv
```

Six surrogate bundles are provided, one per combination of dataset and
coefficient space. The bundle stems and the corresponding repository labels are

| Bundle stem | Dataset | Coefficient space | Notebook symbol | Coefficient head |
| --- | --- | --- | --- | --- |
| `cms_lfu_boxscan_v1_quartic_coefficients` | `cms-current` | `lfu` | `chi2CMSLFU` | `CLFU[i]` |
| `cms_electron_boxscan_v1_quartic_coefficients` | `cms-current` | `flavour-general`, electron sector | `chi2CMSElectron` | `Ce[i]` |
| `cms_muon_boxscan_v1_quartic_coefficients` | `cms-current` | `flavour-general`, muon sector | `chi2CMSMuon` | `Cmu[i]` |
| `hllhc_lfu_boxscan_v1_quartic_coefficients` | `hl-lhc` (`angular`, `rsyst-0p2`) | `lfu` | `chi2HLLHCLFU` | `CLFU[i]` |
| `hllhc_electron_boxscan_v1_quartic_coefficients` | `hl-lhc` (`angular`, `rsyst-0p2`) | `flavour-general`, electron sector | `chi2HLLHCElectron` | `Ce[i]` |
| `hllhc_muon_boxscan_v1_quartic_coefficients` | `hl-lhc` (`angular`, `rsyst-0p2`) | `flavour-general`, muon sector | `chi2HLLHCMuon` | `Cmu[i]` |

In the electron-only and muon-only spaces, the coefficients of the other lepton
sector are set to zero. A surrogate for the full 36-parameter flavour-general
space is not provided; see the note for the reason.

Each bundle consists of five CSV files:

| Suffix | Content |
| --- | --- |
| `_variables.csv` | Coordinate ordering, coefficient names, rescaling factors `s_i`, metric centre `z0_i`, and physical centre `c0_i = s_i z0_i`. |
| `_l_factor.csv` | The `18 x 18` whitening matrix `L` in `y = L (z - z0)`. Rows are `y` coordinates, columns are `z` coordinates. |
| `_terms.csv` | One row per monomial (7315 rows). The `coefficient` column is the evaluation coefficient `a_k`; `power_1` to `power_18` give the exponent vector. `scaled_coefficient` and `column_norm` are least-squares diagnostics only. |
| `_hessian.csv` | The fitted quadratic metric `H_z = L^T L` in rescaled coordinates, for diagnostics; not needed for evaluation. |
| `_metadata.csv` | Dimensions, index bases, and a compact statement of the conventions. |

All indices in the CSV files are one-based.

## Coordinate ordering

The 18 coordinates follow the same order in all six bundles. The
`coefficient_name` column uses the `analysis_label` form of
`metadata/operator-map.yaml`; the lepton indices are `ll` for the LFU space and
`1,1` (electron) or `2,2` (muon) for the single-lepton spaces, following
`metadata/coefficients.yaml`.

| Index | LFU name | `computer_name` (LFU) | Electron name | Muon name |
| --- | --- | --- | --- | --- |
| 1 | `ClqM[ll,ll,1,1]` | `C_lq_m_ll11` | `ClqM[1,1,1,1]` | `ClqM[2,2,1,1]` |
| 2 | `ClqP[ll,ll,1,1]` | `C_lq_p_ll11` | `ClqP[1,1,1,1]` | `ClqP[2,2,1,1]` |
| 3 | `Cqe[1,1,ll,ll]` | `C_qe_11ll` | `Cqe[1,1,1,1]` | `Cqe[1,1,2,2]` |
| 4 | `Clu[ll,ll,1,1]` | `C_lu_ll11` | `Clu[1,1,1,1]` | `Clu[2,2,1,1]` |
| 5 | `Ceu[ll,ll,1,1]` | `C_eu_ll11` | `Ceu[1,1,1,1]` | `Ceu[2,2,1,1]` |
| 6 | `Cld[ll,ll,1,1]` | `C_ld_ll11` | `Cld[1,1,1,1]` | `Cld[2,2,1,1]` |
| 7 | `Ced[ll,ll,1,1]` | `C_ed_ll11` | `Ced[1,1,1,1]` | `Ced[2,2,1,1]` |
| 8 | `ClqP[ll,ll,2,2]` | `C_lq_p_ll22` | `ClqP[1,1,2,2]` | `ClqP[2,2,2,2]` |
| 9 | `Cqe[2,2,ll,ll]` | `C_qe_22ll` | `Cqe[2,2,1,1]` | `Cqe[2,2,2,2]` |
| 10 | `Cld[ll,ll,2,2]` | `C_ld_ll22` | `Cld[1,1,2,2]` | `Cld[2,2,2,2]` |
| 11 | `Ced[ll,ll,2,2]` | `C_ed_ll22` | `Ced[1,1,2,2]` | `Ced[2,2,2,2]` |
| 12 | `ClqM[ll,ll,2,2]` | `C_lq_m_ll22` | `ClqM[1,1,2,2]` | `ClqM[2,2,2,2]` |
| 13 | `Clu[ll,ll,2,2]` | `C_lu_ll22` | `Clu[1,1,2,2]` | `Clu[2,2,2,2]` |
| 14 | `Ceu[ll,ll,2,2]` | `C_eu_ll22` | `Ceu[1,1,2,2]` | `Ceu[2,2,2,2]` |
| 15 | `ClqP[ll,ll,3,3]` | `C_lq_p_ll33` | `ClqP[1,1,3,3]` | `ClqP[2,2,3,3]` |
| 16 | `Cqe[3,3,ll,ll]` | `C_qe_33ll` | `Cqe[3,3,1,1]` | `Cqe[3,3,2,2]` |
| 17 | `Cld[ll,ll,3,3]` | `C_ld_ll33` | `Cld[1,1,3,3]` | `Cld[2,2,3,3]` |
| 18 | `Ced[ll,ll,3,3]` | `C_ed_ll33` | `Ced[1,1,3,3]` | `Ced[2,2,3,3]` |

The authoritative ordering for each bundle is the corresponding
`*_variables.csv` file. A physical input vector must follow exactly that row
order.

## Evaluation

Given a vector of Wilson coefficients `C` in `TeV^-2` in the stored order, the
surrogate is evaluated as

```text
z_i = C_i / s_i
y   = L (z - z0)
chi2_approx(C) = sum_k a_k prod_i y_i^{p_ki}
```

with `s_i` and `z0_i` from `_variables.csv`, `L` from `_l_factor.csv`, and
`a_k`, `p_ki` from `_terms.csv`.

### Mathematica

Open `mathematica/QuarticChi2CSV.nb` and evaluate the loading cells. The
notebook resolves `chi2_data/` relative to its own location, so the directory
layout above must be preserved. It defines the six expressions listed in the
bundle table, in the physical coefficients `CLFU[i]`, `Ce[i]`, and `Cmu[i]`,
with the rescaling and whitening applied. Numerical evaluation is a standard
replacement, for example

```mathematica
chi2CMSLFU /. Thread[(CLFU /@ Range[18]) -> coefficientVector]
```

where `coefficientVector` contains the 18 physical coefficients in `TeV^-2`.
The notebook also contains worked examples: one-parameter 95% CL bounds, a
one-dimensional `Delta chi^2` scan, and a two-parameter 95% CL contour.

Statistical thresholds follow `metadata/conventions.md`: `Delta chi^2 = 3.84`
for one-parameter and `Delta chi^2 = 5.99` for two-parameter 95% CL regions,
measured from the minimum of the surrogate.

## Validation summary

Absolute residuals `|chi2_approx - chi2_full|` on 10000 independent validation
points per bundle with exact `Delta chi^2 <= 6` (Table 1 of the note):

| Dataset | Coefficient space | Median | 95th percentile | Fraction below 0.2 |
| --- | --- | --- | --- | --- |
| `cms-current` | `lfu` | 0.335 | 1.006 | 0.314 |
| `hl-lhc` | `lfu` | 0.199 | 0.548 | 0.502 |
| `cms-current` | electron | 0.191 | 1.096 | 0.514 |
| `hl-lhc` | electron | 0.144 | 1.197 | 0.584 |
| `cms-current` | muon | 0.186 | 0.740 | 0.526 |
| `hl-lhc` | muon | 0.092 | 0.780 | 0.690 |

The median agreement is typically a few tenths of a unit or better, but each
case has a non-negligible tail. Exact profiling remains necessary when
sub-unit `chi^2` accuracy must be guaranteed uniformly in 18 dimensions.
