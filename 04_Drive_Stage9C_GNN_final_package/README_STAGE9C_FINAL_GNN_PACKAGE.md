
# Stage 9C Final GNN Interpretation Package

Project:
Macaflavone_BCL2_Study

Purpose:
This package consolidates GNN-assisted BCL-2 bioactivity prioritization, baseline comparison, external ligand prediction, applicability-domain analysis, and docking–MD–GNN consensus interpretation.

Key dataset:
- RDKit-valid molecules: 3173
- Train: 2221
- Validation: 475
- Test: 477

GNN performance:
- GIN-GNN test MAE: 0.6
- GIN-GNN test RMSE: 0.856
- GIN-GNN test R2: 0.683
- GIN-GNN test Spearman: 0.827

Best baseline/model by test MAE:
- Morgan_RF, MAE 0.514

Best external ligand by model-consensus pActivity:
- Venetoclax

Best integrated docking–MD–GNN consensus candidate:
- Venetoclax

Interpretation boundary:
The GNN layer is an auxiliary ligand-based prioritization signal. It does not prove BCL-2 inhibition, apoptosis activation, or Bcl-2 functional conversion.
