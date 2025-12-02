# multiagent_theorem_prover

Multiagent system for proving math theorems.

## Features

- Prover and checker run in loop until more or less certain (llms certain!?) or reaching max number of loop.

## Getting Started

1. Clone the repository:
    ```
    git clone https://github.com/Nanta-Sp/multiagent_theorem_prover.git
    ```
2. Install dependencies:
    ```bash
    uv sync
    ```
3. Install jupyter kernel
    ```bash
    uv run python -m ipykernel install --name=agentskernel --prefix=./.venv
    ```
4. Get .env file from me.

5. Open notebook `multiagent_proof_system.ipynb`. Then, select the kernel and run the notebook.
    