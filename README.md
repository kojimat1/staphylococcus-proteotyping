# MALDI-TOF MS classification of six staphylococcal species

English publication copy of the 261110 Random Forest analysis notebook.

## Contents

- `maldi_tof_species_classification_and_marker_selection.ipynb`: English notebook, with saved execution outputs cleared.
- `data/`: six input CSV files, copied without changing any bytes, identifiers, columns, intensities, or row order.
- `reference_results/`: historical output files supplied with the 261110 analysis, not newly computed results.
- `verification_report.json`: static checks, input SHA-256 hashes, and runtime-comparison status.
- `verification_results/`, if present: outputs from execution in the locally available verification environment.
- `recorded_original_environment.json`: versions printed in the source notebook. These are historical records, not an independently tested installation specification.

## Run in Google Colaboratory

1. Upload the six CSV files to a Google Drive folder, for example `MyDrive/staphylococcus_proteotyping/data`.
2. Open the notebook in Colab. Set `BASE_DIR` and `DATA_DIR` to the appropriate mounted Drive directory if different from the default.
3. Run the version-reporting cell.
4. Skip the optional TXT-conversion cell when using the supplied CSV files. Original TXT files are not included. If TXT species folders are present, this cell overwrites same-named CSV files.
5. Run the Random Forest classification and candidate-selection cell. The four output files are saved in `DATA_DIR`; existing outputs with the same names are overwritten.

The CSVs include 1,093 spectra from six species. They contain peak-intensity features at m/z 6000-15000. Species labels are inferred from input filenames; do not remove the species portion of the filenames.

## Changes from the source notebook

Japanese Markdown, comments, and the TXT-reader docstring were translated into English. Saved output, execution counts, and environment-specific notebook metadata were cleared. The private Japanese Google Drive directory was replaced by an English example directory. The classifier input prefix was changed from `260116_` to `261110_` to match the supplied files. The numerical inputs corresponding to the old and new prefixes were previously confirmed byte-identical; the current supplied files are also protected by the hashes in the verification report.

No model settings, split settings, numerical transformations, ranking rules, presence thresholds, or ROC/AUC calculations were changed. No extra quality filtering, normalization, binning, alignment, hyperparameter tuning, or strain grouping was introduced.

## Interpretation and limitations

The analysis uses 500-tree Random Forest models and five repeated stratified random 80:20 train-validation splits with random state 42. Features are defined over the full dataset before splitting. Replicate spectra from the same strain may occur in training and validation, so the AUC measures spectrum-level internal discrimination and does not establish generalization to previously unseen strains.

Candidate scores combine min-max-normalized mean RF importance and min-max-normalized mean absolute intensity differences with equal weights. A feature is eligible if positive intensity occurs in at least 5% of the target species' training spectra in at least one split. Up to five candidates per species are reported. The full-dataset detection counts are descriptive only. The historical AUC is approximately 0.97811653; it applies to the full-feature models, not a model restricted to the selected candidates.

The two all-zero S. aureus spectra remain included, as in the source analysis. No strain identifiers or measured peak values were translated or altered.

## Verification scope

Source-versus-English execution passed: all result CSV values and ROC image pixels matched. The historical mean AUC and SD were also reproduced exactly; candidate-score differences were limited to 1.3e-16. See `VERIFICATION.txt` and `verification_report.json`. The locally tested package versions are listed in `requirements-verification.txt`; they differ from the recorded historical Colab environment.

See `verification_report.json` for the checks actually completed and the runtime environment used. Static AST comparison ignores only translated docstrings and explicitly documented directory/filename substitutions. A static match is not itself a runtime result. Runtime status is stated separately, and a match between source and English reruns is distinct from a match to historical reference results.

Original TXT-to-CSV conversion cannot be numerically revalidated without the original TXT files. Its executable structure is included in the static comparison. Verification scripts run locally may bypass the Colab Drive mount and redirect file paths solely to isolate output writes.

No GitHub upload or publication was performed.
