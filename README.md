# Epitope-Vaccine-Seed (Module M0)
![Screening Summary](fig_m0_workflow.png)
- **Antigens**: *S. aureus* α-enolase (`YP_499355.1`) & NY-ESO-1 (`NP_001318.1`), screened via `NetMHCpan-4.1 / NetMHCIIpan-4.0` (`%Rank_EL < 2.0`).
- **Triple-Server Safety**: `VaxiJen v2.1 (> 0.5)` + `AllerTOP v2.1 (Non-Allergen)` + `ToxinPred (Non-Toxin)`.
- **Construct & mRNA**: `AAY`/`GPGPG` linkers, `ProtParam Instability Index < 40` (Predicted stable), human optimal-codon mRNA CDS.
- **3D Docking**: Refined via `AlphaFold` + `GalaxyWEB` and docked in `Molegro Virtual Docker` (`1DUZ` & `3FXI`)
