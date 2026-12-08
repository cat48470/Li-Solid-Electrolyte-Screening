
# Li Solid Electrolyte Screening

### High-throughput Screening and Machine Learning-Based Band Gap Prediction

**전고체전지용 리튬 고체전해질 후보 소재의 열역학적 안정성 및 전자 절연성 기반 스크리닝**

This project was conducted as an individual research project for the Artificial Intelligence Materials Design course.

## 1. Research Objective

This study aims to identify potential lithium solid electrolyte candidates for all-solid-state batteries using thermodynamic stability and electronic insulation as primary screening criteria.

A composition-based Random Forest model was also developed to evaluate the feasibility of machine learning-assisted band gap prediction.

## 2. Tools and Libraries

- Google Colab
- Python
- Materials Project REST API
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## 3. Research Workflow

1. Collect lithium-containing materials from Materials Project.
2. Perform data preprocessing.
3. Evaluate known solid electrolyte compositions.
4. Apply thermodynamic stability screening.
5. Apply electronic insulation screening.
6. Train and evaluate a Random Forest regression model.
7. Conduct sensitivity analysis.
8. Select representative candidates for further investigation.

## 4. Screening Criteria

| Property | Criterion |
|---|---|
| Energy above hull | ≤ 0.05 eV/atom |
| Band gap | ≥ 2.0 eV |
| Number of elements (additional screening) | ≥ 3 |
| Lithium atomic fraction (additional screening) | ≥ 20 at.% |

Selected hazardous and radioactive elements were excluded during additional screening.

## 5. Screening Results

| Screening Stage | Number of Entries |
|---|---:|
| Raw lithium-containing materials | 21,712 |
| Preprocessed materials | 21,703 |
| Thermodynamic stability screening | 9,057 |
| Electronic insulation screening | 3,463 |
| Additional screening and composition selection | 554 |
| Shortlisted candidates | 9 |
| Representative candidates | 3 |

The primary screening process reduced the search space by 84.04% relative to the preprocessed dataset.

Six of the seven retrieved structures corresponding to known solid electrolyte compositions satisfied both primary screening criteria.

### Screening Workflow and Results

![Screening Results](Figures/Fig2_Screening_Results.png)

![Thermodynamic Stability and Band Gap](Figures/Fig3_Stability_BandGap.png)

## 6. Machine Learning

A Random Forest regression model was trained using elemental atomic fractions as input features and Materials Project band gaps as target values.

### Model Configuration

| Parameter | Value |
|---|---|
| Model | Random Forest Regressor |
| Total samples | 9,057 |
| Input features | 84 |
| Unique compositions | 4,947 |
| Training samples | 7,375 |
| Test samples | 1,682 |
| Number of trees | 200 |
| Minimum samples per leaf | 2 |
| Random state | 42 |

Composition-based group splitting was applied to prevent identical chemical compositions from appearing in both the training and test datasets.

### Regression Performance

| Metric | Baseline | Random Forest |
|---|---:|---:|
| MAE (eV) | 1.3801 | 0.7005 |
| RMSE (eV) | 1.6348 | 0.9867 |
| R² | -0.0040 | 0.6342 |

The Random Forest model reduced the mean absolute error by approximately 49.24% compared with the mean-value baseline.

### Screening Performance

| Metric | Result |
|---|---:|
| Accuracy | 79.96% |
| Precision | 78.00% |
| Recall | 74.45% |
| F1-score | 0.7618 |

These metrics were evaluated against the Materials Project band gap threshold of 2.0 eV.

### Random Forest Prediction Performance

![Random Forest Parity Plot](Figures/Fig1_RF_Parity_Plot.png)

## 7. Sensitivity Analysis

The influence of screening thresholds was investigated using nine combinations of energy above hull and band gap criteria.

| E_hull (eV/atom) | E_g ≥ 1 eV | E_g ≥ 2 eV | E_g ≥ 3 eV |
|---|---:|---:|---:|
| 0.025 | 3,152 | 2,319 | 1,410 |
| 0.050 | 5,102 | 3,463 | 2,025 |
| 0.100 | 8,733 | 5,460 | 2,973 |

### Sensitivity Analysis Heatmap

![Sensitivity Analysis](Figures/Fig4_Sensitivity_Analysis.png)

## 8. Representative Candidates

| Material | Family | E_hull (eV/atom) | Band Gap (eV) | Li (at.%) |
|---|---|---:|---:|---:|
| Li3AlF6 | Halide | 0.000 | 7.6884 | 30.00 |
| Li8SiO6 | Oxide | 0.000 | 4.4497 | 53.33 |
| Li4GeS4 | Sulfide | 0.000 | 2.9683 | 44.44 |

These materials were selected as representative candidates for further investigation, rather than experimentally validated solid electrolytes.

### Additional Candidate Screening

![Additional Screening](Figures/Fig5_Additional_Screening.png)

### Distribution of Candidate Compositions

![Material Families](Figures/Fig6_Material_Families.png)

### Comparison of Shortlisted Materials

![Shortlisted Materials](Figures/Fig7_Shortlisted_Materials.png)

## 9. How to Run

1. Download the notebook in this repository.
2. Open the notebook in Google Colab.
3. Obtain a personal Materials Project API key.
4. Add the API key to Colab Secrets using the name `MP_API_KEY`.
5. Enable notebook access for the secret.
6. Run all code cells sequentially.

The API key is retrieved securely through Google Colab Secrets and should not be written directly into the source code.

## 10. Limitations and Future Work

- Band gap is an indirect indicator of electronic insulation.
- Lithium ionic conductivity was not evaluated.
- Electrochemical stability windows and electrode interface stability were not calculated.
- The composition-based machine learning model does not distinguish different crystal structures with identical compositions.
- Further computational and experimental validation is required.

Future work may include lithium-ion migration barrier calculations, electrochemical stability window analysis, and structure-based machine learning.

## 11. Data Source and References

- Materials Project: https://materialsproject.org/
- Materials Project Documentation: https://docs.materialsproject.org/
- Scikit-learn: https://scikit-learn.org/
- Google Colab: https://colab.research.google.com/

All material property values used in this study were obtained from Materials Project or derived from the collected dataset.

## 12. Conclusion

High-throughput screening identified 3,463 initial candidates from 21,703 lithium-containing compounds.

Additional screening yielded 554 unique candidate compositions, from which three representative materials were selected for further investigation.

The Random Forest model demonstrated the potential of composition-based machine learning as a supplementary tool for materials screening.
