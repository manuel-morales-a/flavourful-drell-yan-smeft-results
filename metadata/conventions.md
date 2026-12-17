# Conventions

This file defines the labels used throughout the ancillary result archive.

## Paths

- Use lowercase directory names.
- Use hyphenated labels for multi-word categories.
- Organize result files by dataset, physics scenario, angular treatment, and systematic benchmark.
- Keep numerical data in `results/`; keep descriptive metadata in `metadata/`.
- Keep the profiled-likelihood surrogates and their loader in `approximate-chi2/`.

## Operator names

- Future LFU result files should use `computer_name` as the machine-readable operator key.
- The operator-name chain is `computer_name -> analysis_label -> latex`.
- In LFU computer names, `p` and `m` denote the `C_lq^+` and `C_lq^-` combinations.
- The `ll` token denotes lepton-flavour-universal lepton indices.
- For `C_qe`, the quark indices come first, for example `C_qe_11ll`.
- Use `metadata/operator-map.md` for a readable table of computer names and rendered LaTeX labels.
- Use `metadata/operator-map.yaml` for the machine-readable version of the same mapping.
- The `analysis_label` form (for example `ClqP[ll,ll,1,1]`) is the one used inside the surrogate CSV files in `approximate-chi2/chi2_data/`. In the single-lepton surrogates, the lepton indices `1,1` and `2,2` denote electrons and muons.

## Units

- Wilson coefficients are expressed in `TeV^-2`.
- The universal `W` and `Y` parameters are dimensionless.
- Dilepton invariant masses are expressed in `GeV`.
- Luminosities are expressed in `fb^-1` or `ab^-1`, as stated in the relevant metadata.

## Statistical convention

- Quoted one-parameter intervals are 95% CL intervals.
- The default one-parameter threshold is `Delta chi^2 = 3.84`.
- Two-parameter contours use the 95% CL threshold `Delta chi^2 = 5.99`.
- Bounds are reported with respect to the profiled best-fit point unless otherwise stated.

## Interval tables

- Each table lists one coefficient per row, in the order given by `coeff_index`.
- `n_intervals95` is the number of disjoint 95% CL components of the one-parameter interval.
- Component `k` is stored in `interval<k>_lower95` and `interval<k>_upper95`, ordered from left to right. Columns for components beyond `n_intervals95` are left empty.

## Dataset labels

- `cms-current`: current CMS Run-II high-mass dilepton dataset at `sqrt(s) = 13 TeV`.
- `hl-lhc`: high-luminosity LHC projection at `sqrt(s) = 14 TeV`.

## Scenario labels

- `wy`: flavour-universal `W` and `Y` parameter scenario.
- `lfu`: lepton-flavour-universal SMEFT scenario.
- `flavour-general`: flavour-general SMEFT scenario with separate electron and muon coefficients.

## Analysis setup labels

- `angular`: the two Collins-Soper angular bins are kept separate.
- `no-angular`: Collins-Soper angular bins are merged.
- `rsyst-0p2`: HL-LHC systematic covariance benchmark with `r_syst = 0.2`.

## PDF-treatment labels

- `fixed`: PDF nuisance parameters are fixed to their central values.
- `profiled`: PDF nuisance parameters are profiled in the likelihood.

## Likelihood-surrogate labels

- Surrogate bundle stems have the form `<dataset>_<space>_boxscan_v2_quartic_coefficients`.
- `cms` and `hllhc` in a stem correspond to the `cms-current` and `hl-lhc` datasets. The HL-LHC surrogates use the `angular` and `rsyst-0p2` setup.
- `lfu`, `electron`, and `muon` in a stem denote the 18-parameter coefficient space: the `lfu` scenario, or the electron or muon sector of the `flavour-general` scenario with the other sector set to zero.
- `boxscan_v2` identifies the fit version described in `approximate-chi2/quartic_chi2_approximation.pdf`, built on the revised likelihood. It replaces `boxscan_v1`, which was fitted to the likelihood of the first version of the paper.
- All surrogates use the `profiled` PDF treatment.
- Machine-readable bundle descriptions are kept in `metadata/chi2-surrogates.yaml`.
