# Missing Items to Add Before Final GitHub Release

The following items were not clearly available in the currently downloaded package and should be added if they exist in Drive/Colab:

1. `scripts/` full Python and shell scripts:
   - receptor and ligand preparation scripts;
   - strict local docking script;
   - docking contact-residue analysis script;
   - pilot MD analysis scripts for RMSD, RMSF, Rg, SASA, H-bond, contacts, and minimum distance;
   - GIN-GNN training script;
   - Morgan RF and Morgan Ridge baseline scripts;
   - applicability-domain and atom-saliency scripts;
   - consensus-score calculation script.

2. `data/raw/`:
   - raw ChEMBL BCL-2 activity records;
   - original external ligand list with SMILES and identifiers;
   - receptor source metadata.

3. `data/processed/`:
   - cleaned ChEMBL BCL-2 dataset;
   - RDKit-valid unique molecule file;
   - train/validation/test split file;
   - graph-ready or descriptor-ready model input files.

4. `models/`:
   - `gin_gnn_best_model.pt`;
   - `morgan_rf_model.pkl`;
   - `morgan_ridge_model.pkl`;
   - training logs.

5. `docking/`:
   - prepared BCL-2 receptor PDB/PDBQT;
   - prepared ligand SDF/PDBQT files;
   - docking box parameters;
   - raw docking log files;
   - best pose files.

6. `molecular_dynamics/`:
   - MDP files;
   - topology files;
   - pilot trajectory files, preferably compressed `.xtc`;
   - raw time-series outputs.

7. `software_environment/`:
   - exact package versions from Colab or local environment;
   - random seeds;
   - hardware/GPU information if relevant.

## Stage9E caution

`Table_33_stage9e_molecular_docking_gnn_validation_matrix.xlsx` should be checked before use as a main table because earlier inspection indicated possible Macaflavone I/Macaflavone II duplication or mapping mismatch. Keep it as supplementary/check material until corrected.
