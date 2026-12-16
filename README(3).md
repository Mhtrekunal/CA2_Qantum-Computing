# CA2 · Introduction to Quantum Computing

| Student details | |
| --- | --- |
| **Full name** | Kunal Govind Mhatre |
| **PRN** | 2503033111905034 |
| **Branch** | Computer Science and Engineering |
| **Semester** | III |
| **University** | Dr. Babasaheb Ambedkar Technological University, Lonere |

These two experiments use Qiskit’s ideal `BasicSimulator` to study how the measurement basis reveals relative phase and two-qubit correlations. Each measurement setting uses **1,024 shots**. The notebooks include circuit diagrams, statevectors, histograms and result tables.

## Notebooks

- [Experiment 1 · Single-qubit computing](Expiment_No.1.ipynb)
- [Experiment 2 · Multi-qubit computing](Experiment2.ipynb)

Open either notebook on GitHub to view the saved results.

## Run in Google Colab

1. Download the notebook you want to run.
2. Open [Google Colab](https://colab.research.google.com/) and select **File → Upload notebook**.
3. Choose the downloaded file and select **Runtime → Run all**.

The first code cell includes the installation command and imports. Run it before the experiment cells. The saved results use Qiskit 2.6.3 and fixed random seeds. Counts may change with other software versions.

## Experiment 1 · How does relative phase affect measurement?

Each circuit starts in $|0\\rangle$. The notebook plots the four states on the Bloch sphere. It measures a fresh copy directly for Z readout and applies H before measurement for X readout.

The counts below are from the saved run. Each pair gives **zeros / ones**. In the X basis, 0 represents the plus state and 1 represents the minus state.

| Gates in order | State | Bloch direction | Z counts | X counts |
| --- | --- | --- | ---: | ---: |
| None | Zero | +Z | 1,024 / 0 | 537 / 487 |
| X | One | −Z | 0 / 1,024 | 490 / 534 |
| H | Plus | +X | 514 / 510 | 1,024 / 0 |
| H → Z | Minus | −X | 502 / 522 | 0 / 1,024 |

Applying Z after H changes the sign of the second amplitude. Both states still have equal probabilities in the Z basis. The final H in X readout makes the amplitudes interfere, giving opposite outcomes with certainty.

## Experiment 2 · When do two qubits agree?

The product circuit applies H to q₀. The Bell circuit adds a CNOT from q₀ to q₁. The classical mixture combines 512 shots from state 00 and 512 from state 11 in each basis.

Qiskit displays bits in the order `c₁c₀`, so the right bit belongs to q₀. Agreement is the fraction of shots with outcome 00 or 11.

| Preparation | ZZ agreement | XX agreement |
| --- | ---: | ---: |
| Product state | 510 / 1,024 (49.80%) | 497 / 1,024 (48.54%) |
| Bell state Φ⁺ | 1,024 / 1,024 (100%) | 1,024 / 1,024 (100%) |
| Classical mixture | 1,024 / 1,024 (100%) | 503 / 1,024 (49.12%) |

The Bell state and the mixture agree perfectly in ZZ. In XX, the Bell state's amplitudes for 01 and 10 cancel. The mixture combines counts from separate runs, so those outcomes remain possible. Its expected agreement is 50%.
