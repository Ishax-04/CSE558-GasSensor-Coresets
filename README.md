# Scalable Gas Sensor Data Analysis Using Importance Sampling and Sensitivity-Based Coresets

**CSE558 – Data Science | End-Term Project | Monsoon 2026**

- **Student:** Ishwaani Batra
- **Roll Number:** MT26166
- **Institute:** IIIT Delhi

## 1. Project Overview

This project investigates the scalability of K-Means clustering on a large-scale gas sensor dataset using weighted data summarization techniques.

The objective is to reduce computational costs while preserving clustering performance and model fidelity.

Three data summarization methods are evaluated:

- Uniform sampling (baseline)
- Row-norm importance sampling
- Sensitivity-based weighted coresets

## 2. Dataset

The Gas Sensor Array Temperature Modulation dataset is obtained from the UCI Machine Learning Repository.

| Attribute | Value |
|---|---|
| Total observations | 3,843,160 |
| Original variables | 20 |
| Selected features | 14 |
| Training observations | 3,074,528 |
| Testing observations | 768,632 |
| Train-test split | Chronological 80:20 |
| Number of clusters | 5 |

Dataset source: https://doi.org/10.24432/C5S302

The raw dataset is not included in this repository due to its size.

## 3. Methodology

- Dataset inspection and chronological ordering.
- Exploratory data analysis.
- Feature selection and standardization.
- K-Means and MiniBatch K-Means comparison.
- Full-data reference model training.
- Uniform and row-norm importance sampling.
- Rough approximation generation using K-Means++.
- Sensitivity estimation and weighted coreset construction.
- Performance and computational efficiency evaluation.

Seven summary sizes are evaluated:

500, 1,000, 5,000, 10,000, 25,000, 50,000 and 100,000.

Five repetitions are performed at each summary size, and median results are reported.

## 4. Experimental Results

### Full-data K-Means baseline

| Metric | Value |
|---|---:|
| Median mean test loss | 2.235892 |
| Median training time | 17.168623 s |

### Comparison at a summary size of 10,000

The selected summary size represents approximately 0.3253% of the original training size.

| Metric | Uniform | Importance | Coreset |
|---|---:|---:|---:|
| Mean test loss | 2.236147 | 2.237073 | 2.237428 |
| Loss increase (%) | 0.0114 | 0.0528 | 0.0687 |
| Total time (s) | 0.0643 | 0.2356 | 9.3666 |
| Speed-up | 266.80x | 72.87x | 1.83x |
| Time saved (s) | 17.1043 | 16.9330 | 7.8021 |

### Coreset improvement over uniform sampling

At 10,000 observations:

| Metric | Relative Reduction |
|---|---:|
| Training approximation gap | 56.12% |
| Normalized test gap | 13.45% |
| Relative model difference | 34.39% |

## 5. Key Visualizations

### Test clustering loss

![Plot 1](figures/plot1_performance.png)

### Computational efficiency

![Plot 2](figures/plot2_execution_time.png)

### Training approximation gap

![Plot 3](figures/plot3_training_gap.png)

### Test approximation gap

![Plot 4](figures/plot4_test_gap.png)

### Relative model difference

![Plot 5](figures/plot5_model_difference.png)

### Sensitivity distribution

![Sensitivity Distribution](figures/sensitivity_distribution.png)

## 6. Key Findings

- All three summarization methods approach full-data clustering performance as summary size increases.
- Uniform sampling provides the greatest computational efficiency.
- Importance sampling achieves competitive test performance.
- Sensitivity-based coresets improve training-objective preservation and model fidelity at selected intermediate summary sizes.
- Coreset construction introduces considerable computational overhead.
- Training approximation gaps decrease faster than relative model differences.
- No single method consistently outperforms the others across all evaluation metrics.

## 7. Repository Structure

- `MT26166_GasSensor_Coreset.ipynb` – Complete implementation and documentation.
- `results/` – Experimental results and statistical summaries.
- `figures/` – Generated plots and visualizations.
- `requirements.txt` – Python dependencies.
- `README.md` – Project overview and execution instructions.

## 8. How to Run

1. Download or clone the repository.
2. Download the original dataset from the UCI Machine Learning Repository.
3. Place the dataset ZIP archive in the notebook's working directory.
4. Install the required Python libraries using `pip install -r requirements.txt`, if necessary.
5. Open the notebook in Google Colab or Jupyter Notebook.
6. Execute the notebook sequentially.

The notebook extracts the dataset, performs preprocessing, trains the models and generates experimental results and figures.

Execution times may vary depending on hardware and runtime conditions.

## 9. Limitations

- Experiments are conducted on a single dataset.
- The reference objective is an empirical K-Means solution rather than a guaranteed global optimum.
- Coreset approximation quality is evaluated empirically.
- The recommended summary size is based on retrospective experimental observations.
- Reported speed-ups are relative to standard K-Means.

## 10. AI Assistance and Transparency

OpenAI's ChatGPT was used as an assistive tool during the development of this project.

AI assistance included:

- Dataset exploration and methodology discussions.
- Python implementation guidance and code generation.
- Debugging and numerical precision investigations.
- Mathematical explanations.
- Interpretation of experimental results.
- Notebook organization and documentation.

The experiments were executed by the student in Google Colab using the original dataset. The reported results, tables and figures are derived from these executed experiments.

AI assistance is acknowledged to maintain transparency regarding the development of this project.

## 11. References

1. UCI Machine Learning Repository. Gas Sensor Array Temperature Modulation Dataset. https://doi.org/10.24432/C5S302

2. Burgués, J., Jiménez-Soto, J. M., and Marco, S. (2018). Estimation of the limit of detection in semiconductor gas sensors through linearized calibration models. Analytica Chimica Acta, 1013, 13–25.

3. Burgués, J., and Marco, S. (2018). Multivariate estimation of the limit of detection by orthogonal partial least squares in temperature-modulated MOX sensors. Analytica Chimica Acta, 1019, 49–64.

4. Arthur, D., and Vassilvitskii, S. (2007). K-means++: The Advantages of Careful Seeding.

5. CSE558 Data Science End-Term Project Guidelines, IIIT Delhi, Monsoon 2026.
