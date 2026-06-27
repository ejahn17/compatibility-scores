# Evaluating bivariate causal statements based on mutual compatibility

A research codebase for producing the experiments presented in the paper "Evaluating bivariate causal statements based on mutual compatibility" by E. Jahn and D. Janzing (2026).


## Project Structure

```
compatibility-scores/
│
├── experiments_llm_linear.py          # Code for querying LLMs for linear causal statements
├── experiments_llm_graphical.py       # Code for querying LLMs for graphical causal statements
│
├── synthetic_experiments_linear.py    # Synthetic experiments with linear causal models
├── synthetic_experiments_graphical.py # Synthetic experiments with graphical causal models
│
├── llm_experiments_visualization_linear.py     # Visualization of linear LLM statements
├── llm_experiments_visualization_graphical.py  # Visualization of graphical LLM statements
├── visualize_statement_graph.py       # Visualization of a particular list of graphical causal statements
│
├── graph_functions.py                 # Core graph algorithms and incompatibility score
├── sensitivity_experiment.py          # Sensitivity analysis: empirical vs true covariance
└── README.md
```

## How to reproduce synthetic experiments

### Linear Models

Test the compatibility score for synthetic linear causal models with known ground truth:

```bash
python synthetic_experiments_linear.py
```

Experiments include:
- Varying number of hidden confounders (`m`)
- Varying number of observed variables (`n`)
- Varying edge density (`p`)

### Sensitivity Experiment

Evaluate how the compatibility score changes when using an empirical covariance matrix (from finite samples) instead of the true covariance, optionally with noisy causal statements:

```bash
python sensitivity_experiment.py
```

The script supports three experiment modes:

1. **Basic sensitivity** (`run_sensitivity_experiment`): A 1×3 plot showing relative error of the compatibility score as a function of sample size across three configurations (dense, sparse, confounded), with median, interquartile range, and 10th–90th percentile bands. Supports optional noise on causal statements (`sigma > 0`) and coefficient estimation from the covariance matrix (`estimate_coefficients=True`).

2. **Noise grid** (`run_sensitivity_grid`): A 3×3 grid plot where rows are configurations (dense, sparse, confounded) and columns are noise levels (σ = 0.33, 0.66, 1.0). Each subplot shows relative error bands and reports the median true compatibility score. Generates `sensitivity_rel_error_grid.png`.

3. **Same-sign grid** (`run_sensitivity_grid_same_sign`): A 3×3 grid plot with the same layout, showing the percentage of draws where the empirical and true compatibility scores agree in sign. Generates `sensitivity_same_sign_grid.png`.

By default, the script runs the noise grid and same-sign grid experiments with 50 models, 20 sample draws, and 10 noise draws per pair.

### Graphical Models

Test the graphical incompatibility score for synthetic ADMGs

```bash
python synthetic_experiments_graphical.py
```

## How to reproduce LLM experiments

### Dataset

The experiments use a dataset of 7 country-level socioeconomic indicators from 1950-2025 made available under the CC BY 4.0 license:

| Variable | Description | Source |
|----------|-------------|--------|
| `population_density` | Average people per square kilometer | United Nations, World Population Prospects (2024) |
| `literacy_rate` | Adult literacy rate (% ages 15+) | UNESCO Institute for Statistics (2024) |
| `daily_income` | Mean daily household income (intl. dollars) | Gapminder Data (2023) |
| `sanitation_access` | % using basic sanitation services | World Bank Group (2025) |
| `smoking` | % of adults (15+) who smoke | World Health Organization, Global Health Observatory (2026) |
| `happiness_score` | National happiness survey score (0-100) | Gapminder Data (2024) |
| `life_expectancy` | Average life expectancy at birth (years) | Gapminder Data (2019) |

Before running the scripts below, download the data for all 7 variables on https://www.gapminder.org/data as separate csv files and save them in a directory called `data/`. The expected filenames are listed in the `DATA_FILES` dictionary at the top of [experiments_llm_linear.py](experiments_llm_linear.py) and [experiments_llm_graphical.py](experiments_llm_graphical.py). The graphical script will additionally use a cached `data/correlation_matrix.csv` if present, otherwise computing it from the raw CSVs.

> **Note on reproducibility:** the LLM experiments require an AWS account with [Amazon Bedrock](https://aws.amazon.com/bedrock/) access to the specific model IDs listed in the source files (e.g. `us.anthropic.claude-opus-4-6-v1`, `mistral.mistral-large-3-675b-instruct`). Model IDs may be deprecated or relocated over time. 


### Linear Coefficient Estimation

Query LLMs to estimate causal coefficients between variable pairs:

```bash
python experiments_llm_linear.py                 # Run all models
python experiments_llm_linear.py list            # List available models
python experiments_llm_linear.py 1               # Run model #1 only
python experiments_llm_linear.py claude          # Run all models whose ID contains "claude"
python experiments_llm_linear.py --start-run 6   # Number runs starting at 6 (resume / extend)
```

The AWS region defaults to `us-east-2` and can be overridden via the `AWS_REGION` environment variable. The full list of model IDs is in `MODELS_TO_RUN` at the bottom of the script.

This uses a conversation-based approach where:
1. The LLM receives context (correlation matrix, variable descriptions) and proposes its own causal ordering of the variables
2. Each variable pair is then queried sequentially according to that ordering
3. Variable presentation order is randomized per run, and runs with parse failures are retried
4. Results are saved to `LLM_responses_linear/`

### Graphical Structure Discovery

Query LLMs to identify directed and bidirected edges:

```bash
python experiments_llm_graphical.py              # Run all models
python experiments_llm_graphical.py list         # List available models
python experiments_llm_graphical.py 1            # Run model #1 only
python experiments_llm_graphical.py claude       # Run all models whose ID contains "claude"
python experiments_llm_graphical.py --start-run 6
```

For each variable pair, the LLM determines:
- Whether there is a total causal effect (and its direction)
- Whether there is confounding between the variables

Results are saved as adjacency matrices in `LLM_responses_graphical/`.

### Supported Models

The experiments query models via AWS Bedrock. The exact set used in the paper is hard-coded as `MODELS_TO_RUN` in [experiments_llm_linear.py](experiments_llm_linear.py) and [experiments_llm_graphical.py](experiments_llm_graphical.py) and currently includes Anthropic Claude, Mistral, Qwen, Google Gemma, Moonshot Kimi, and OpenAI GPT-OSS variants. Edit those lists to add or remove models.

### Visualizing Linear Results

```bash
python llm_experiments_visualization_linear.py
```

Generates bar plots comparing LLM compatibility scores against baselines:
- Color-coded by performance (green = good, yellow = moderate, red = poor)
- Shows mean ± standard deviation across runs

### Visualizing Graphical Results

```bash
python llm_experiments_visualization_graphical.py
```

Visualizes:
- Compatibility scores by model
- FAS/TE/CPC score breakdown
- Edge count statistics

### Statement Graphs

Visualize individual statement graphs from LLM results:

```bash
python visualize_statement_graph.py <model_name> <run_number>
python visualize_statement_graph.py --list  # List available models
```

## Requirements

- Python 3.10+ (tested on 3.11)
- numpy, pandas, matplotlib, networkx, tqdm
- boto3 (only required for the LLM experiment scripts)

## Installation

```bash
pip install -r requirements.txt
```

For LLM experiments, configure AWS credentials with access to Amazon Bedrock (e.g. via `aws configure` or `AWS_PROFILE`).

## Citation

If you use this code, please cite:

```bibtex
@inproceedings{jahn2026compatibility,
  title     = {Evaluating bivariate causal statements based on mutual compatibility},
  author    = {Jahn, Erik and Janzing, Dominik},
  booktitle = {Proceedings of the 43rd International Conference on Machine Learning (ICML)},
  year      = {2026},
  note      = {To appear}
}
```

## License

This project is licensed under the Apache License 2.0 — see [LICENSE](LICENSE) for details.

