<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./figures/repo-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./figures/repo-banner-light.svg" />
    <img alt="Guanidine-Functionalized Leads vs. MRSA — In Silico Drug Design Dataset" src="./figures/repo-banner-dark.svg" width="100%" />
  </picture>
</div>

<br />

<div align="center">
  <img src="https://img.shields.io/badge/Targets-5%20MRSA%20Proteins-0284C7?style=for-the-badge" alt="5 MRSA Targets" />
  <img src="https://img.shields.io/badge/Excel%20Workbooks-9%20Files%20%7C%2037%20Charts-217346?style=for-the-badge" alt="9 Excel Workbooks" />
  <img src="https://img.shields.io/badge/Discovery%20Studio-2D%20%26%203D%20Complexes-1D4ED8?style=for-the-badge" alt="Discovery Studio" />
  <img src="https://img.shields.io/badge/GROMACS%20MD-100%20ns%20%2B%20PCA-0D9488?style=for-the-badge" alt="100 ns MD + PCA" />
</div>

---

## Study Overview

This repository archives the curated computational data, **Excel workbooks with live formulas & 37 embedded native charts**, **BIOVIA Discovery Studio & UCSF Chimera interaction packages**, **Gaussian DFT / GaussSum TDOS quantum profiles**, **PyMOL 3D renders**, and **100 ns GROMACS Molecular Dynamics (MD) & Principal Component Analysis (PCA)** datasets from my undergraduate computational drug design research at **North South University** investigating **biocompatible guanidine-functionalized compounds** against **Methicillin-Resistant *Staphylococcus aureus* (MRSA)**.

### Five MRSA Therapeutic Targets Evaluated
- **ClfA** (Clumping Factor A — `PDB: 1N67` / `AF-Q6GIK4`) — Host fibrinogen adhesion & virulence
- **PBP2a** (Penicillin-Binding Protein 2a — `PDB: 1VQQ` / `AF-A0A3Q9`) — β-lactam resistance transpeptidase
- **ClfB** (Clumping Factor B — `PDB: 4F1Z` / `AF-Q6GDH2`) — Nasal colonization & biofilm adherence
- **IcaA** (Intercellular Adhesin Protein A — `AF-Q6GDD8`) — Polysaccharide biofilm biosynthesis
- **AgrA** (Accessory Gene Regulator A — `PDB: 4G4K`) — Quorum-sensing virulence transcriptional regulator

---

## 1. Structured Excel Workbooks (`excel-workbooks/`)

All analytical tables, live spreadsheet calculations, and **37 native Excel charts** are organized into clean downloadable workbooks:

| Workbook | Contents & Embedded Charts |
| :--- | :--- |
| [`00_Master_Index_and_Compound_Registry.xlsx`](./excel-workbooks/00_Master_Index_and_Compound_Registry.xlsx) | Master directory & verified 15-compound registry (formulas, MW, canonical/isomeric SMILES) |
| [`01_Protein_Targets_and_Validation.xlsx`](./excel-workbooks/01_Protein_Targets_and_Validation.xlsx) | MRSA target metadata, SAVES v6.1 / MolProbity / WHATCHECK validation & Ramachandran raw data (**5 charts**) |
| [`02_Quantum_DFT_DOS_IR.xlsx`](./excel-workbooks/02_Quantum_DFT_DOS_IR.xlsx) | Gaussian 16W (`B3LYP/6-31G(d,p)`) frontier orbitals, live Hartree→eV formulas, GaussSum TDOS, IR & Mulliken charges (**10 charts**) |
| [`03_ADMET_Molsoft_PASS.xlsx`](./excel-workbooks/03_ADMET_Molsoft_PASS.xlsx) | SwissADME 49-parameter matrix, Molsoft drug-likeness, Way2Drug PASS & SwissTargetPrediction (**7 charts**) |
| [`04_MultiTarget_Docking.xlsx`](./excel-workbooks/04_MultiTarget_Docking.xlsx) | Complete 13-ligand × 5-target AutoDock Vina / PyRx affinity matrix & exact grid boxes (**2 charts**) |
| [`05_BIOVIA_Bond_Interactions.xlsx`](./excel-workbooks/05_BIOVIA_Bond_Interactions.xlsx) | BIOVIA Discovery Studio non-covalent interaction tables & pivot charts for PBP2a and ClfA (**4 charts**) |
| [`06_Bioassay_Correlation_and_ADMET_Radar.xlsx`](./excel-workbooks/06_Bioassay_Correlation_and_ADMET_Radar.xlsx) | Bioassay correlation, ADMET radar, biofilm scatter & RT-qPCR gene expression charts (**4 charts**) |
| [`07_Optimized_Coordinates_ZMatrix.xlsx`](./excel-workbooks/07_Optimized_Coordinates_ZMatrix.xlsx) | DFT-optimized Cartesian coordinates & Z-matrix tables for key compounds & Oxacillin |
| [`MRSA_Guanidine_Complete_Master_Workbook.xlsx`](./excel-workbooks/MRSA_Guanidine_Complete_Master_Workbook.xlsx) | Consolidated 11-sheet study workbook spanning Z-matrix, DFT, DOS, Ramachandran, ADMET, Toxicity, BIOVIA & MD/PCA (**5 charts**) |

---

## 2. Multi-Target Molecular Docking (`PyRx` / `AutoDock Vina`)

Across all five MRSA targets, the three guanidine-functionalized lead candidates (**5a / I9**, **5b / I10**, and **5c / I11**) consistently ranked **Top 3 in mean multi-target binding affinity**, outperforming clinical reference controls (**Oxacillin**, **Ceftobiprole**, **Delafloxacin**, **Linezolid**, **Chlorhexidine**, and **Clindamycin**).

| Lead / Control | ClfA (kcal/mol) | PBP2a (kcal/mol) | ClfB (kcal/mol) | IcaA (kcal/mol) | AgrA (kcal/mol) | 5-Target Mean (kcal/mol) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Lead 5c (`I11`, 4-F)** | `-11.7` | `-9.7` | **`-10.0`** | `-11.0` | `-7.2` | **`-9.92`** |
| **Lead 5a (`I9`, 4-Cl)** | **`-12.0`** | `-9.4` | `-8.7` | `-10.9` | `-7.3` | **`-9.66`** |
| **Lead 5b (`I10`, 2-Me)** | `-11.0` | **`-9.8`** | `-8.7` | **`-11.7`** | `-6.9` | **`-9.62`** |
| Ceftobiprole *(Control)* | `-10.8` | `-7.6` | `-6.4` | `-9.7` | **`-7.6`** | `-8.42` |
| Oxacillin *(Control)* | `-9.6` | `-7.6` | `-8.3` | `-9.2` | `-6.8` | `-8.30` |
| Chlorhexidine *(Control)* | `-8.9` | `-8.2` | `-7.1` | `-9.4` | `-7.4` | `-8.20` |
| Delafloxacin *(Control)* | `-9.8` | `-7.1` | `-8.0` | `-8.9` | `-6.3` | `-8.02` |
| Linezolid *(Control)* | `-9.3` | `-6.3` | `-7.4` | `-8.4` | `-6.4` | `-7.56` |

<div align="center">
  <img src="./figures/docking-and-pymol/PyRx_5Target_Docking_Affinities.png" alt="PyRx AutoDock Vina 13-Ligand x 5-Target Affinity Heatmap" width="100%" />
</div>

---

## 3. BIOVIA Discovery Studio & 3D Structural Interactions (`discovery-studio/`)

Full **BIOVIA Discovery Studio** and **UCSF Chimera** interaction packages—including 2D diagrams (`.png` & `.svg`), 3D H-bond donor/acceptor surface renders, non-bond interaction CSVs, and docked complex `.pdb` structures—are provided for all four lead complexes in [`discovery-studio/`](./discovery-studio/).

<div align="center">
  <img src="./discovery-studio/Composite_4Complexes_DS_2D_Diagrams.png" alt="BIOVIA Discovery Studio 2D Interaction Diagrams for Lead Complexes" width="100%" />
</div>

| BIOVIA Discovery Studio 3D H-Bond Surface (`PBP2a × Lead 5c`) | PyMOL 3D Active-Site Binding Pose (`ClfB × Lead 5c`) |
| :---: | :---: |
| <img src="./discovery-studio/PBP2a_Compound5c_i11/PBP2a_i11_DS_3D_HBond_Surface.png" alt="BIOVIA Discovery Studio 3D H-Bond Surface for PBP2a and Lead 5c" width="100%" /> | <img src="./figures/docking-and-pymol/ClfB_Lead_5c_I11_PyMOL_3D.png" alt="PyMOL 3D Binding Pose of Lead 5c in ClfB" width="100%" /> |

---

## 4. Quantum Chemical Analysis (`Gaussian 16W`, `GaussView`, `GaussSum`)

DFT (`B3LYP/6-31G(d,p)`) frontier molecular orbitals (**HOMO / LUMO**), **Molecular Electrostatic Potential (MEP)** surfaces, and **GaussSum Total Density of States (TDOS)** spectra reveal narrowed energy gaps (`ΔE = 0.869 – 0.871 eV`) and high electronic responsiveness in Leads **5a (`I9`)** and **5c (`I11`)** relative to Oxacillin (`ΔE = 5.446 eV`).

<div align="center">
  <img src="./figures/quantum-dft/Lead_5c_I11_HOMO_LUMO_MEP.png" alt="Lead Compound 5c (I11) HOMO, LUMO, and MEP Quantum Chemical Profile" width="100%" />
</div>

<div align="center">
  <img src="./figures/quantum-dft/Comparative_4Panel_GaussSum_TDOS.png" alt="Comparative 4-Panel GaussSum Total Density of States Spectra" width="92%" />
</div>

---

## 5. 100 ns Molecular Dynamics (GROMACS) & Principal Component Analysis (`molecular-dynamics/`)

All-atom **100 ns GROMACS Molecular Dynamics** simulations (`mdp` protocols, `.xvg` trajectory curves, OriginLab CSV exports, RMSD/RMSF/$R_g$ charts, and **PCA conformational clustering / eigenvalue scree / convergence plots**) confirm stable binding of the guanidine leads (`Cα RMSD ~ 0.20 – 0.22 nm`) compared to conformational drift in the **Oxacillin control**.

| 100 ns Cα Backbone RMSD (`OriginLab` Style) | 100 ns PCA Conformational Cluster Plot (`PBP2a × Lead 5c`) |
| :---: | :---: |
| <img src="./molecular-dynamics/figures/Figure_RMSD_OriginLab_Style.png" alt="100 ns Backbone RMSD Comparison" width="100%" /> | <img src="./molecular-dynamics/pca-analysis/Figure_PCA_Cluster_Plot_PBP2a_5c.png" alt="PCA Conformational Cluster Plot for PBP2a with Lead 5c" width="100%" /> |

| Per-Residue Fluctuation (`RMSF`) | Radius of Gyration (`Rg`) |
| :---: | :---: |
| <img src="./molecular-dynamics/figures/Figure_RMSF_OriginLab_Style.png" alt="Per-Residue RMSF Plot" width="100%" /> | <img src="./molecular-dynamics/figures/Figure_Rg_OriginLab_Style.png" alt="Radius of Gyration Plot" width="100%" /> |

- **Raw GROMACS Data Included:** [`mdp-parameters/`](./molecular-dynamics/mdp-parameters/) (`ions.mdp`, `minim.mdp`, `nvt.mdp`, `npt.mdp`, `md.mdp`), [`topologies/`](./molecular-dynamics/topologies/) (`.top`, `.itp`, `.ndx`), [`xvg-and-csv/`](./molecular-dynamics/xvg-and-csv/) (`rmsd_100ns.xvg`, `rmsf_residues.xvg`, `gyration_rg.xvg`, `hbond_count.xvg`, `sasa_surface.xvg`, `multitemp_rmsd_300K_320K.xvg`), and [`pca-analysis/`](./molecular-dynamics/pca-analysis/).

---

## 6. Protein Stereochemical Validation (`MolProbity` / `SAVES v6.1`)

| MRSA252 ClfA (`PDB: 1N67`) Ramachandran Plot | PBP2a (`PDB: 1VQQ`) Ramachandran Plot |
| :---: | :---: |
| <img src="./figures/protein-validation/ClfA_1N67_Ramachandran.png" alt="ClfA 1N67 Ramachandran Plot" width="100%" /> | <img src="./figures/protein-validation/PBP2a_1VQQ_Ramachandran.png" alt="PBP2a 1VQQ Ramachandran Plot" width="100%" /> |

---

## Repository Layout

```text
mrsa-guanidine-in-silico-drug-design/
├── README.md
├── LICENSE
├── excel-workbooks/                  # 9 structured .xlsx workbooks (37 native Excel charts + live formulas)
├── discovery-studio/                 # BIOVIA Discovery Studio 2D/3D diagrams, Chimera renders, CSVs & complex PDBs
├── molecular-dynamics/
│   ├── mdp-parameters/               # GROMACS .mdp simulation input configurations
│   ├── topologies/                   # Representative GROMACS .top, .itp & .ndx setup files
│   ├── xvg-and-csv/                  # 100 ns RMSD, RMSF, Rg, H-bond, SASA & multi-temp .xvg + OriginLab CSVs
│   ├── figures/                      # Publication-style RMSD, RMSF & Rg charts
│   └── pca-analysis/                 # PCA cluster plots, scree plot, convergence plots & CSV tables
└── figures/
    ├── quantum-dft/                  # HOMO–LUMO–MEP triptychs & comparative GaussSum TDOS spectra
    ├── docking-and-pymol/            # 5-target PyRx affinity heatmap & PyMOL 3D complex renders
    └── protein-validation/           # MolProbity & SAVES Ramachandran validation plots
```

---

<div align="center">
  <sub>Research Dataset Curated by <a href="https://github.com/irtizashafin"><strong>Irtiza Hassan Shafin</strong></a> · B.S. in Biochemistry &amp; Biotechnology, North South University</sub>
</div>
