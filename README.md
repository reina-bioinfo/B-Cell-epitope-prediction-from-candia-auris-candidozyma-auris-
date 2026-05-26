# Epitope Prediction and Structural Analysis of Candida auris Cell Wall Protein

## Project Overview
This repository contains the data, structural models, and visualization outputs for predicting B-cell epitope candidates from a biologically relevant target protein in *Candida auris (Candidozyma auris)*. 

## Biological Target
* **Organism:** *Candida auris (Candidozyma auris)* 
* **Protein Target:** Hyphally regulated cell wall protein N-terminal domain-containing protein
* **UniProt Accession ID:** A0A0L0NZK7
* **Sequence Length:** 1375 amino acids (Structural and epitope analyses were performed on the processed protein region utilized for downstream modeling and visualization).

## Repository Contents
* `data/`: Contains the original FASTA sequences retrieved from UniProt (`big_protein.fasta`), along with processed segments (`cleaned_protein.fasta`, `prot310.fasta`).
* `structure/`: Contains the 3D atomic coordinates (`protein.pdb`) used for epitope mapping.
* `results/`: Contains high-resolution visualization exports (`.png`) of the mapping and top-scoring docked complexes.

## Tools & Methodology
1. **Sequence Retrieval:** Downloaded the full 1375 aa cell wall protein sequence from UniProt (ID: A0A0L0NZK7).
2. **Structural Visualization & Validation:** Handled the 3D coordinates using the `protein.pdb` file to evaluate surface accessibility.
3. **Epitope Mapping & Docking Analysis:** Identified candidate regions and evaluated structural interaction orientation and binding compatibility using molecular docking analysis.

## Results & Visualizations

### Predicted Epitope Localization (Epitope 1,2 and 3)
Below is the structural visualization mapping the candidate epitope regions on the protein target:

![Epitope 1,2&3 Selection Matrix](results/epitope1_2_3_visualization.png)

### Molecular Docking Conformations
Below are the molecular docking conformations for the top two predicted epitope candidates:

#### Docked Epitope 1
![Docked Epitope 1 Conformation](results/epitope1_docked.png)

#### Docked Epitope 2
![Docked Epitope 3 Conformation](results/epitope3_docked.png)

## Key Skills Demonstrated

- Immunoinformatics
- Epitope prediction
- Structural bioinformatics
- Protein visualization using PyMOL
- Protein-peptide docking analysis
- Computational workflow documentation

---

## Author

Reina Sharon S
