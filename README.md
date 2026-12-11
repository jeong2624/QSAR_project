# QSAR model for the relationship between PTP1B inhibitors and IC50 values

Quantitative Structure-Activity Relationship (QSAR) modeling of PTP-1B inhibitors

![Python](https://img.shields.io/badge/Python-3.9.10-3776AB?style=flat-square&logo=python&logoColor=white)
![RDKit](https://img.shields.io/badge/RDKit-2021.09.4-3EC6E0?style=flat-square)
![PaDEL](https://img.shields.io/badge/PaDEL-2.21-6C63FF?style=flat-square)

**Project period**: 2021.11.09 – 2021.12.17

## Background

- Diabetes and obesity are caused by a disrupted energy homeostasis, and existing treatments are limited by insulin and leptin resistance.
- PTP1B regulates the insulin and leptin signaling pathways, making it a candidate target for treating obesity and diabetes.
- **Goal**: build a model of the relationship between PTP-1B inhibitors and their IC50 values to support drug development.

## Workflow

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/workflow_dark.svg">
  <img src="./assets/workflow_light.svg" width="900" alt="QSAR workflow: data collection, descriptor calculation, model development with PyQSAR, model comparison with the reference model, and outlier analysis followed by remodeling">
</picture>

</div>

## Study Design

1. **Data collection**
   - 97 PTP-1B inhibitors reported in the reference paper ([Arthur et al., 2020](https://doi.org/10.1080/10799893.2020.1759092)) were used.
   - 3D SDF files were downloaded from PubChem using Substance ID (SID) numbers.
2. **Descriptor calculation**
   - 2D descriptors were calculated with PaDEL. Standardization and the MM2 force field step were skipped because the SDF files were 3D.
   - The end point was the pIC50 value from the reference paper.
3. **Model development**
   - Built in a Jupyter notebook (Python 3) with the PyQSAR module ([Kim & Cho, 2019](https://doi.org/10.1002/bkcs.11638)).
   - 10 descriptors, 1,000 training iterations, and 5-fold cross validation. Other parameters follow the PyQSAR tutorial.
4. **Model comparison**: compared with the reference model using the threshold values of the reference paper.
5. **Outlier analysis**: molecules with a squared prediction error greater than 3 were defined as outliers, and their common structure was examined with RDKit.
6. **Remodeling**: the model was rebuilt without the outliers and compared with the reference model.

## Results

| Metric | Reference paper (GFA-MLR) | PyQSAR model | PyQSAR model (outliers removed) |
|---|---|---|---|
| R² | 0.7604 | 0.8191 | 0.8981 |
| Q² | 0.6653 (LOO) | 0.8018 (5-fold CV) | 0.8811 (5-fold CV) |
| R² − Q² | 0.1251 | 0.0173 | 0.0171 |
| RMSE (CV) | – | 0.8772 | 0.6586 |

Thresholds used in the reference paper: R² ≥ 0.6, Q² > 0.5, R² − Q² ≤ 0.3.

<details>
<summary><b>PyQSAR model equation (10 descriptors)</b></summary>

```
pIC50 = 0.45134884
        - 1.7222851  (ATSC3c)
        + 3.17791184 (ETA_dEpsilon_A)
        + 7.69710481 (SpMin5_Bhv)
        + 1.71030924 (VR2_DzZ)
        + 1.65891677 (VR2_Dzp)
        + 2.1555729  (maxHBint3)
        - 2.54643557 (nHBint4)
        - 5.2441163  (nT8Ring)
        + 4.74055064 (nTRing)
        - 4.12663419 (piPC5)
```

</details>

### Outlier molecules

Seven molecules had a squared error greater than 3. Their common substructure was identified with RDKit.

<table>
  <tr>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/outlier_molecules_dark.svg">
        <img src="./assets/outlier_molecules_light.svg" width="480" alt="Structures of the seven outlier molecules with their SID numbers">
      </picture>
    </td>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/common_substructure_dark.svg">
        <img src="./assets/common_substructure_light.svg" width="300" alt="Common substructure of the outlier molecules">
      </picture>
    </td>
  </tr>
  <tr>
    <td align="center"><sub>Outlier molecules (SID)</sub></td>
    <td align="center"><sub>Common substructure</sub></td>
  </tr>
</table>

- **Remodeling**: the model built without outliers showed higher R² and Q² and a lower cross-validation RMSE than the initial model.

## Discussion

**Limitations**
- **Small dataset**: only 97 compounds were available, which is small for model training and limits how well the results can be generalized.
- **No separate test set**: given the small sample size, the data were not split into training and test sets beforehand. The validation folds of the 5-fold cross validation were used in place of a test set, so the performance was not assessed on a fully independent set.
- Some of the 97 entries had duplicated PubChem CIDs, and some CIDs were not available in PubChem.
- PubChem did not provide 2D SDF files for the SIDs, so the reference conditions (2D SDF with the MM+ force field) could not be reproduced.

**Future work**
- Expand the dataset with additional PTP-1B inhibitors and evaluate the model on an independent external test set.
- Validate how the inhibitors actually bind to PTP-1B, including molecular docking of the outlier molecules.

## Conclusion

A QSAR model built with PyQSAR from 97 PTP1B inhibitors showed higher R² and Q² and a smaller R² − Q² gap than the reference model. Given the small dataset and the absence of an external test set, the results should be interpreted with caution, and the model may help in developing drugs for diabetes and obesity once validated further.

## Repository Files

| File | Description |
|---|---|
| `QSAR_project.ipynb` | Main notebook (QSAR model building) |
| `PTP-1B_inhibitors.sdf` | PTP 1B inhibitor structures (SDF) |
| `QSAR_raw_data.csv` | Raw data |
| `QSAR_input_file.csv` | Input file for model building |
| `chemoinformatics.yml` | Environment file |
| `assets/` | Workflow and structure figures used in this README |

## Software & Package Versions

- Python 3.9.10
- PaDEL 2.21
- PyQSAR
- rdkit 2021.09.4

## References

1. David Ebuka Arthur, Stephen Ejeh, Adamu Uzairu (2020). *Quantitative structure-activity relationship (QSAR) and design of novel ligands that demonstrate high potency and target selectivity as protein tyrosine phosphatase 1B (PTP 1B) inhibitors as an effective strategy used to model anti-diabetic agents.* Journal of Receptors and Signal Transduction, 40(6), 501–520. [https://doi.org/10.1080/10799893.2020.1759092](https://doi.org/10.1080/10799893.2020.1759092)
2. Sinyoung Kim, Kwang-Hwi Cho (2019). *PyQSAR: A Fast QSAR Modeling Platform Using Machine Learning and Jupyter Notebook.* Bulletin of the Korean Chemical Society, 40(1), 39–44. [https://doi.org/10.1002/bkcs.11638](https://doi.org/10.1002/bkcs.11638)
