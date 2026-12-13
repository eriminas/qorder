# Results

## `h1_resplit/` — H1 experiment (new train–test split for every seed)

9 datasets × 6 orderings × L = 1 and 2 × 10 seeds = 1,080 trained models.

Each `exp8_<dataset>_resplit/` folder holds:

- `runs.csv`: one trained model per row.
  - `ordering`: heuristic, default, reversed, random, cone_reversed, cone_random
  - `m_n_layers`: circuit depth L
  - `seed` = `split_seed`: the seed sets both the initialization and the train–test split, so orderings with the same seed use exactly the same split (paired data)
  - `test_acc`: test accuracy of the circuit
  - `logreg_test_acc`: test accuracy of logistic regression on the same split (repeated across the rows of a seed)
  - `perm`: order of the features on qubits 0..7 (qubit 0 is the measured qubit)
- `dataset_info_split<s>.json`: for split s, mutual information and |correlation| of each feature (computed on the training set only), logistic-regression accuracy and AUC, n_train and n_test.
- `config.yaml`: experiment configuration.

## `figures/`

Figures 1–4 of the paper (PNG and PDF).

## `tables/`

- `table2.*`, `table3.*`: Tables 2 and 3 of the paper.
- `table2_logreg_paired_tests.csv`: per dataset and depth, mean accuracies, logistic-regression baseline and one-sided paired t-tests (Holm-corrected) of the heuristic against each alternative ordering.
