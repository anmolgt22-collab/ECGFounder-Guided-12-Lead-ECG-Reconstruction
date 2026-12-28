# ECGFounder-Guided 12-Lead ECG Reconstruction

Reproduction notebook for the proposed Gated Temporal Fusion (GT, originally R18-A) model. The model reconstructs the missing ECG leads from a measured Lead I using a U-Net, deterministic residual correction, ECGFounder-conditioned residual diffusion, and adaptive lead-wise temporal fusion. Physiological lead relationships are used to assemble the full 12-lead ECG.

## Repository contents

- `GT_Proposed_Model_Reproduction.ipynb`: frozen-checkpoint inference and evaluation for GT.
- `README.md`: setup and reproduction instructions.
- Preprocessing notebook (Notebook 01), if included: preparation of the original PTB-XL input cache.

The separate **GT_Reproduction_Bundle** contains the original locked checkpoints, configuration files, preprocessed inputs and reference evaluation outputs. Obtain access from the repository owner through the restricted Google Drive share. The bundle must be extracted before running the notebook.

## Data

- [PTB-XL](https://physionet.org/content/ptb-xl/1.0.3/)
- [Lobachevsky University Electrocardiography Database (LUDB)](https://physionet.org/content/ludb/1.0.1/)
- [ECGFounder](https://github.com/PKUDigitalHealth/ECGFounder)

PTB-XL uses the original patient-separated folds: 1–8 for development, 9 for validation and 10 for locked testing. LUDB is used for external evaluation without retraining. Cached, preprocessed PTB-XL data are included in the reproduction bundle; preprocessing does not need to be repeated when that cache is available. The notebook verifies the original preprocessing and checkpoint metadata. Consult the respective dataset and model licenses before redistributing inputs.

## Running the proposed model

1. Obtain the shared `GT_Reproduction_Bundle` folder. If supplied as a ZIP archive, extract it and upload the extracted folder to your own Google Drive. If supplied as a shared folder, add a shortcut to My Drive.
2. Confirm that `manifest.json` is directly inside the folder, alongside `weights/`, `config/`, `cache/`, `data/` and `reference/`. Do not rename individual files or directories.
3. Open [Google Colab](https://colab.research.google.com/), select **File → Upload notebook**, and upload `GT_Proposed_Model_Reproduction.ipynb`.
4. Select **Runtime → Change runtime type → GPU**. Internet access is required for retrieving the pinned ECGFounder artifacts and, if needed, LUDB.
5. In the first code cell, set:

   ```python
   ACTION = "RUN"
   BUNDLE = "/content/drive/MyDrive/GT_Reproduction_Bundle"
   RUN_LUDB = True
   ```

   Adjust `BUNDLE` if your extracted folder or Drive shortcut is in a different location. Set `RUN_LUDB = False` to run only the internal PTB-XL test. Leave the remaining settings at their defaults.
6. Select **Runtime → Run all** and authorize the Drive mount. No new training is required. The notebook verifies input hashes and checks validation prediction replay before locked-test inference.
7. Download the generated `GT_results_<timestamp>.zip` from the final cell.

### Outputs

The notebook evaluates seven independently reconstructed leads, all eleven missing leads and six chest leads. It generates reconstruction RMSE, MAE and PCC; lead-wise and cohort-level metrics; matched-patient morphology summaries; and downstream PVC, PAC and AFIB classification metrics and ROC plots. The results archive contains CSV reports, metric arrays, figures and a provenance JSON file. Optional LUDB results are saved in a separate directory.

The output ZIP is a report archive, not an input bundle. To reproduce inference, the extracted input bundle and notebook are both required.

## Reproducibility and scope

This notebook uses the original frozen M0, T2, R5 and R18-A checkpoints as components of GT, along with the frozen D12 classifier. It recomputes the proposed model's results from the original test recordings rather than using manuscript values. It also retains the original locked reference reports for comparison and audit. Baseline and ablation models are not independently evaluated by this GT-only notebook; their original notebooks and results are required for comparative claims.

If hashes or validation replay checks fail, locate the original artifacts rather than bypassing checks. Reconcile any discrepancy between newly computed results, the original reports and manuscript claims before reporting final results. The locked set was previously evaluated; this is a reproduction, not a new blind test.

This repository is intended for research and reproducibility, not clinical use.

