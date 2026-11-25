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

The UCI repository reports 4,095,000 observations,
whereas the 13 supplied CSV files contain a total
of 3,843,160 parsed observations.

A separate row-count check using pandas confirmed
that the parsed row count matches the loaded
dataset size. This check confirms row-count
consistency but does not independently verify
CSV parsing accuracy.

The reason for the discrepancy in the reported
observation count is unknown.

The raw dataset is not included in this repository due to its size.

## 3. Methodology

- Timestamp inspection, chronological ordering and fixed 80:20 train-test split.
- Exploratory data analysis on the training set.
- Selection of the 14 sensor resistance features and standardization fitted on the training set only.
- K-Means and MiniBatch K-Means comparison.
- Five full-training-data K-Means runs; the model with the lowest training objective serves as the empirical reference.
- Uniform and row-norm importance sampling.
- Five rough approximations using K-Means++ for each coreset size and repetition.
- Sensitivity estimation and weighted coreset construction.
- Performance and computational efficiency evaluation.

Seven summary sizes are evaluated:

500, 1,000, 5,000, 10,000, 25,000, 50,000 and 100,000.

Five repetitions with distinct seeds are performed at each summary size, and median results are reported. All summaries are sampled with replacement and fitted using weighted K-Means. The fixed test set is used for evaluation. Test loss is reported per observation, using squared Euclidean distance to the nearest cluster center. Plot 1 includes minimum–maximum error bars across the five repetitions.

## 4. Experimental Results

### Full-data K-Means baseline

| Metric | Value |
|---|---:|
| Median mean test loss | 2.235886 |
| Median training time | 10.580356 s |
| Empirical reference training objective | 6,685,192.795588 |
| Reference seed | 43 |

In the initial model comparison, standard K-Means and MiniBatch K-Means achieved mean test losses of 2.235886 and 2.235908, with training times of 9.593519 s and 0.798025 s, respectively. Standard K-Means was retained to isolate the effect of external data summarization, not because it was the fastest algorithm.

### Comparison at a summary size of 10,000

The representative size is the smallest evaluated size at which both uniform sampling and sensitivity-based coresets have an absolute median training approximation gap below 0.1%. This criterion was introduced retrospectively and is not independently validated. The selected 10,000 sampling draws correspond to approximately 0.3253% of the training size, not necessarily 10,000 unique observations.

| Metric | Uniform | Importance | Coreset |
|---|---:|---:|---:|
| Mean test loss | 2.236147 | 2.237073 | 2.237868 |
| Loss increase (%) | 0.0117 | 0.0531 | 0.0886 |
| Total time (s) | 0.0500 | 0.1896 | 7.1716 |
| Speed-up | 211.80x | 55.80x | 1.48x |
| Time saved (s) | 10.5304 | 10.3907 | 3.4087 |
| Time reduction (%) | 99.53 | 98.21 | 32.22 |

Total time includes summary construction and model training, but excludes preprocessing and objective evaluation. Speed-up is relative to the median full-training-data K-Means time. Uniform timings here come from the sampling experiments; separate uniform timings are recorded in the coreset experiments.

### Coreset comparison with uniform sampling

At 10,000 observations:

| Metric | Relative change |
|---|---:|
| Training approximation gap | 56.22% reduction |
| Normalized test gap | 0.92% increase |
| Relative model difference | 34.55% reduction |

The maximum observed alpha is 2.244243, and the median total sensitivity is 7.853506. These empirical estimates do not establish a theoretical coreset guarantee.

## 5. Key Visualizations

### Test clustering loss

![Plot 1](figures/plot1_performance.png)

### Computational efficiency

![Plot 2](figures/plot2_execution_time.png)

### Training approximation gap

![Plot 3](figures/plot3_training_gap.png)

### Test approximation gap

![Plot 4](figures/plot4_test_gap.png)

Plot 4 follows the project guidelines by comparing the sampled model test objective with the full-data reference training objective. The reference model itself has a gap of approximately 0.742937 because the objectives use different data splits and numbers of observations. The supplementary [normalized test gap](figures/normalized_test_gap.png) instead uses the reference test objective.

### Relative model difference

![Plot 5](figures/plot5_model_difference.png)

### Sensitivity distribution

![Sensitivity Distribution](figures/sensitivity_distribution.png)

## 6. Key Findings

- All three summarization methods approach full-data clustering performance as summary size increases.
- Uniform sampling provides the greatest computational efficiency.
- Importance sampling achieves lower median test loss than uniform sampling at six of seven summary sizes, although these differences do not establish statistical significance.
- At 10,000 draws, uniform sampling achieves both the lowest median test loss and the shortest end-to-end time.
- Sensitivity-based coresets improve training-objective preservation and model fidelity at selected intermediate summary sizes.
- Coreset construction introduces considerable computational overhead.
- Empirical log-log fits over the same six sizes (500–50,000) show that training approximation gaps decrease faster than relative model differences for both methods. The fitting range was chosen retrospectively; the slopes are not theoretical convergence rates.
- No single method consistently outperforms the others across all evaluation metrics.

## 7. Repository Structure

- `MT26166_GasSensor_Coreset.ipynb` – Complete implementation and documentation.
- `results/` – Experimental results and statistical summaries.
- `figures/` – Generated plots and visualizations.
- `requirements.txt` – Python dependencies.
- `README.md` – Project overview and execution instructions.
- `.gitignore` – Excludes local and generated files as configured.

## 8. How to Run

1. Download or clone the repository.
2. Download the original dataset from the UCI Machine Learning Repository.
3. Place `gas+sensor+array+temperature+modulation.zip` in the notebook's working directory without extracting it.
4. Install the required Python libraries using `pip install -r requirements.txt`, if necessary.
5. Open `MT26166_GasSensor_Coreset.ipynb` in Google Colab (the environment used for the experiments), or adapt the notebook to a local Jupyter environment as necessary.
6. Execute the notebook sequentially.

The notebook extracts the dataset, performs preprocessing, trains the models and generates experimental results and figures.

Execution times may vary depending on hardware and runtime conditions.

## 9. Limitations

- Experiments are conducted on a single dataset.
- The reference objective is an empirical K-Means solution rather than a guaranteed global optimum.
- Coreset approximation quality is evaluated empirically.
- The recommended summary size is based on a retrospective training-gap criterion and is not independently validated.
- Five repetitions per setting limit the assessment of uncertainty.
- Sampling with replacement may produce repeated observations.
- Timing excludes preprocessing and evaluation, and coreset construction has substantial overhead.
- Temporal dependence is not explicitly incorporated into the clustering objective.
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

5. Feldman, D., and Langberg, M. (2011). A Unified Framework for Approximating and Clustering Data. Proceedings of the 43rd ACM Symposium on Theory of Computing (STOC). https://arxiv.org/abs/1106.1379

6. Bachem, O., Lucic, M., and Krause, A. (2017). Practical Coreset Constructions for Machine Learning. arXiv:1703.06476. https://arxiv.org/abs/1703.06476

7. CSE558 Data Science End-Term Project Guidelines, IIIT Delhi, Monsoon 2026.
