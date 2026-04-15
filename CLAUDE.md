# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

Two parallel, independent implementations of the same signal-processing toolbox, grouped by language then by topic:

- `Matlab/` — topics: `denoising/`, `filtering/`, `spectral analysis/`
- `Python/` — topics: `denoising/`, `event detection/`, `filtering/`, `interpolation and resampling/`, `signals comparison/`, `spectral analysis/`

Each topic directory contains standalone function files plus an `examples/` subdirectory. The Python and Matlab trees are not wrappers of each other — they are separate reimplementations that share the same algorithmic intent (e.g. `Python/denoising/gaussian_filter.py` mirrors `Matlab/denoising/gaussian_filter.m`). When adding or fixing a function, check whether the sibling language has the same function and keep behavior aligned where practical. Note the Python tree has additional topics (`event detection/`, `interpolation and resampling/`, `signals comparison/`) that do not exist under Matlab.

## Code conventions specific to this repo

- Every function is a single file named after the function (`gaussian_filter.py` defines `gaussian_filter(...)`). Examples live as separate scripts in `examples/` named `<function>_example.{py,m}`.
- Example scripts are **self-contained**: they inline a copy of the function under a `# DEPENDENCIES` section and then run an `# APPLICATION` section with synthetic data. When changing a function's signature or behavior, update both the standalone file *and* the inlined copy inside every corresponding example. Failing to sync the two is the most common source of drift here.
- Python functions use a pattern of `param=None` defaults that are reassigned to real defaults inside the body (see `Python/denoising/gaussian_filter.py:33-42`). Preserve this style when editing — do not convert to inline defaults, since examples and docstrings document the `None`-means-default contract.
- Docstrings follow a fixed `Input: / Output: / Dependencies:` block format. Keep that structure when modifying docs.
- Sample data for examples (`.mat` files like `emg_sample.mat`, `lstm_sample.mat`) lives alongside the example scripts in `examples/`.

## Running code

There is no build system, package manifest, test suite, or linter configuration. The toolbox is intended to be used by copying a function file into a user's own project, or by running an example script directly.

- Python examples: `python Python/<topic>/examples/<name>_example.py` (requires `numpy`, `matplotlib`, `scipy` depending on the example; some load `.mat` files via `scipy.io.loadmat`).
- Matlab examples: open the corresponding `.m` file in Matlab and run it.

## README sync

Each topic directory has its own `README.md` listing every function in a markdown table. When adding, removing, or renaming a function, update the topic-level `README.md` and (if the overall surface changes) the language-level README (`Python/README.md` or `Matlab/README.md`).
