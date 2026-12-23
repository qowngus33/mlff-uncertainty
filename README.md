# Uncertainty in molecular energy prediction

How reliable is an energy estimate for an unfamiliar atomic configuration? This project explores out-of-distribution detection for HfO structures using Gaussian process regression. The model takes atomic positions and atomic numbers as input and predicts energy and its variance.

![ROC curve for the uncertainty experiment](test/aucroc.png)

## Reproduce the baseline

Install the [dependencies](requirements.txt) in an isolated Python environment along with NumPy and scikit-learn. Supply the external data under `data/`. Training reads `Train_1400.xyz` and `Val_100.xyz`. Scoring also needs `Test.xyz` and `sample_submission.csv`.

```bash
mkdir -p weights logs csv
python train_gpr.py --model_name baseline --file_path ./
python uncertainty_calc.py --model_name baseline --file_path ./data/
```

Run both commands from the repository root. Training expects the project directory and scoring expects the data directory. Keep the trailing slashes.

## Interpret the output

[Training](train_gpr.py) saves the best validation checkpoint under `weights/baseline/`. [Scoring](uncertainty_calc.py) writes `csv/baseline.csv`.

- `energy` is the predictive mean.
- `energy_uncertainty` rescales predictive variance to the range 0–1 within the test set. Scores depend on which structures are included.
- `forces` contains zeros as placeholders.

See [the GP model](model/GP.py), [data loader](data/AtomDataset.py), and [alternative scoring experiments](test).

<details>
<summary>Model, molecular data, and experiment figures</summary>

<img width="349" alt="Gaussian process model" src="https://github.com/user-attachments/assets/2cdcdcf6-858a-46b8-bc22-0699d3de90e1">

<img width="405" alt="HfO data" src="https://github.com/user-attachments/assets/49aacebe-b865-412d-a8af-49bed55d0ac9">

<img width="325" alt="Experiment result 1" src="https://github.com/user-attachments/assets/5363a814-4d1c-4edd-b1c9-14c6a9877364">

<img width="567" alt="Experiment result 2" src="https://github.com/user-attachments/assets/1449ae58-89ba-418c-9ae2-887a419568fb">

</details>
