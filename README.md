# MA304 信用卡客户细分与多元统计分析项目

## 1. 项目简介

本项目用于 MA304 Multivariate Statistical Analysis 小组作业，主题为“基于信用卡用户消费行为的客户细分与多元统计分析”。项目重点不是普通机器学习预测，而是围绕多元统计方法展开，包括描述统计、PCA 主成分分析、因子分析、K-means 聚类、聚类验证和 LDA 判别分析。

## 2. 数据来源

数据集来自 Kaggle：

- Dataset: Credit Card Dataset for Clustering
- Kaggle slug: `arjunbhasin2013/ccdata`
- 原始文件名通常为：`CC GENERAL.csv`

## 3. 如何下载 Kaggle 数据

可以在 Kaggle 页面搜索 `Credit Card Dataset for Clustering`，下载后解压得到 `CC GENERAL.csv`。

如果使用 Kaggle API，可参考以下命令：

```bash
kaggle datasets download -d arjunbhasin2013/ccdata
```

下载后请解压，并将 `CC GENERAL.csv` 放入本项目的 `data/raw/` 目录。

## 4. 数据应该放在哪里

请确保原始 CSV 文件路径为：

```text
data/raw/CC GENERAL.csv
```

如果该文件不存在，`01_data_preprocessing.py` 和 `run_all.py` 会给出明确错误提示。

为避免数据许可和隐私风险，仓库默认不提交 `data/raw/` 和 `data/processed/` 中的 CSV 文件。数据目录说明见 `data/README.md`。

## 5. 如何安装依赖

建议在虚拟环境中安装依赖：

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

建议使用 Python 3.10 或更高版本。

依赖包括 `pandas`、`numpy`、`scikit-learn`、`scipy`、`matplotlib`、`seaborn` 和 `factor_analyzer`。

## 6. 如何运行全部代码

在 `credit_card_project/` 目录下运行：

```bash
python scripts/run_all.py
```

也可以按顺序单独运行：

```bash
python scripts/01_data_preprocessing.py
python scripts/02_pca_factor_clustering.py
python scripts/03_validation_visualization.py
python scripts/04_simulation_study.py
```

## 7. 项目结构

```text
credit_card_project/
├── data/
│   ├── README.md
│   ├── raw/
│   │   └── CC GENERAL.csv        # 本地数据文件，Git 默认忽略
│   └── processed/                # 生成的处理后数据，Git 默认忽略
├── outputs/
│   ├── figures/                  # 生成图表，Git 默认忽略
│   ├── tables/                   # 生成表格，Git 默认忽略
│   └── summaries/                # 生成总结，Git 默认忽略
├── scripts/
│   ├── 01_data_preprocessing.py
│   ├── 02_pca_factor_clustering.py
│   ├── 03_validation_visualization.py
│   ├── 04_simulation_study.py
│   └── run_all.py
├── .gitignore
├── requirements.txt
└── README.md
```

## 8. 每个脚本的作用

- `scripts/01_data_preprocessing.py`：读取原始数据，删除 `CUST_ID`，检查并填补缺失值，输出描述统计、相关矩阵、基础图表、清洗数据和标准化数据。
- `scripts/02_pca_factor_clustering.py`：基于标准化数据进行 PCA、因子分析和 K-means 聚类，输出主成分表、因子载荷、聚类指标、客户画像和中文总结。
- `scripts/03_validation_visualization.py`：计算最终聚类验证指标，使用 Kruskal-Wallis 检验比较组间差异，使用 LDA 验证聚类标签可判别性，并输出混淆矩阵和验证总结。
- `scripts/04_simulation_study.py`：生成带真实类别标签的模拟信用卡客户数据，检验 PCA + K-means 在受控条件下识别潜在群体的能力。
- `scripts/run_all.py`：按预处理、建模、验证、仿真实验的顺序一键运行全部脚本。

## 9. 主要输出文件说明

处理后的数据保存在：

- `data/processed/credit_card_cleaned.csv`
- `data/processed/credit_card_scaled.csv`
- `data/processed/pca_scores.csv`
- `data/processed/clustered_customers.csv`

表格结果保存在 `outputs/tables/`，主要包括：

- `descriptive_statistics.csv`
- `missing_values_summary.csv`
- `correlation_matrix.csv`
- `pca_explained_variance.csv`
- `pca_loadings.csv`
- `factor_analysis_tests.csv`
- `factor_loadings.csv`
- `factor_variance.csv`
- `clustering_model_selection.csv`
- `clustering_metrics.csv`
- `cluster_centers_scaled.csv`
- `cluster_profile_original_scale.csv`
- `cluster_size_summary.csv`
- `validation_metrics.csv`
- `group_difference_tests.csv`
- `confusion_matrix.csv`
- `lda_validation_metrics.csv`
- `simulation_single_dataset_preview.csv`
- `simulation_design.csv`
- `simulation_results_raw.csv`
- `simulation_results_summary.csv`
- `simulation_cluster_profile.csv`
- `simulation_pca_explained_variance.csv`

图表结果保存在 `outputs/figures/`，覆盖缺失值、相关矩阵、变量分布、PCA、因子分析、聚类选择、客户画像和 LDA 混淆矩阵。

中文总结保存在 `outputs/summaries/`：

- `data_description.md`
- `pca_summary.md`
- `factor_analysis_summary.md`
- `clustering_summary.md`
- `validation_visualization_summary.md`
- `classification_report.txt`
- `simulation_study_summary.md`

## 10. 核心统计方法说明

PCA 用于从多个相关变量中提取少数综合主成分，降低维度并减少多重共线性。因子分析用于识别潜在消费行为因子，并通过 varimax 旋转提高解释性。K-means 基于 PCA 得分进行客户细分，聚类画像再回到原始尺度变量进行解释。Kruskal-Wallis 检验用于验证不同客户群体在关键变量上的统计差异。LDA 判别分析用于检验聚类标签能否被原始变量较好地区分。

## 11. Simulation Study

`scripts/04_simulation_study.py` 是报告 Section 3: Simulation studies 的可选扩展。它会人工生成 4 类具有真实标签的信用卡客户数据，包括低活跃低消费客户、高消费高信用额度客户、取现依赖型客户和高频分期消费客户。模拟数据保留金额类变量右偏、频率变量 0 到 1 约束、变量相关性和随机噪声。

单独运行仿真实验：

```bash
python scripts/04_simulation_study.py
```

`run_all.py` 默认会在前三个实证分析脚本完成后继续运行仿真实验。如果只需要 Kaggle 实证分析，可以在 `scripts/run_all.py` 中注释掉 `04_simulation_study.py` 对应行。

仿真实验会输出以下表格：

- `outputs/tables/simulation_single_dataset_preview.csv`
- `outputs/tables/simulation_design.csv`
- `outputs/tables/simulation_results_raw.csv`
- `outputs/tables/simulation_results_summary.csv`
- `outputs/tables/simulation_cluster_profile.csv`
- `outputs/tables/simulation_pca_explained_variance.csv`

仿真实验会输出以下图表：

- `outputs/figures/simulation_true_clusters_pca.png`
- `outputs/figures/simulation_kmeans_clusters_pca.png`
- `outputs/figures/simulation_confusion_matrix.png`
- `outputs/figures/simulation_ari_by_noise.png`
- `outputs/figures/simulation_nmi_by_noise.png`
- `outputs/figures/simulation_silhouette_by_noise.png`
- `outputs/figures/simulation_metrics_by_sample_size.png`
- `outputs/figures/simulation_cluster_profile_heatmap.png`

中文总结保存在 `outputs/summaries/simulation_study_summary.md`，可直接作为报告 Section 3 的基础文本。该部分用于说明：当真实客户群体结构较明显时，PCA + K-means 能够较好识别潜在类别；当噪声升高或群体边界变模糊时，聚类效果会下降。

## 12. 报告撰写建议

成员 4 可以按照以下逻辑整合报告：

1. 介绍数据来源、样本规模和变量含义。
2. 使用缺失值表、描述统计表和变量分布图说明数据特征。
3. 将 `simulation_study_summary.md` 放入 Section 3: Simulation studies，说明方法在已知真实类别的人工数据上的表现。
4. 解释为什么需要标准化、PCA 和因子分析。
5. 引用 `pca_summary.md` 和 `factor_analysis_summary.md` 说明综合行为维度。
6. 引用 `clustering_summary.md` 说明最终客户分群、人数比例、客户命名和业务含义。
7. 引用 `validation_visualization_summary.md` 说明聚类结果的稳定性、组间差异和 LDA 判别效果。

写作时应突出多元统计分析方法，而不是只描述机器学习流程。

## 13. GitHub 上传说明

本项目适合公开上传代码、说明文档和依赖文件，但不建议上传原始数据、处理后数据、生成图表、临时文件、缓存文件或压缩包。

建议提交到 GitHub 的核心文件包括：

- `README.md`
- `requirements.txt`
- `.gitignore`
- `data/README.md`
- `scripts/*.py`

以下内容已通过 `.gitignore` 排除：

- `data/raw/*`
- `data/processed/*`
- `outputs/`
- `scripts/__pycache__/`
- `*.pyc`
- `*.zip`
- `temp_summaries.txt`
- `.env`、`*.env`、密钥文件和常见模型文件

上传前可运行以下命令检查 Git 将要提交的文件：

```bash
git status
git add --dry-run .
```

如果确实需要展示分析结果，建议只选择少量无敏感信息的图表或总结文件，并在 README 中说明它们是由脚本生成的示例输出。
