# NumPy Performance & Vectorisation Assignment

Practical benchmarks and exercises demonstrating NumPy vectorization speedups, memory views vs. fancy-indexing copies, broadcasting mechanics, and loop-free statistical transformations.

## Repository Structure

```text
numpy_vectorisation_assignment/
├── benchmark.py              # Compares Python loop, list comprehension, and NumPy on 1M floats
├── part_b_views_copies.py    # Demonstrates slicing views vs. fancy-indexing copies
├── part_c_broadcasting.py    # Verifies five NumPy broadcasting patterns
├── stats.py                  # Five loop-free vectorised statistical utilities
├── test_stats.py             # Test script for stats.py functions
└── README.md                 # Assignment notes
```

## Implemented Utilities (`stats.py`)

- `normalise(arr)` — Min-max scales values to `[0, 1]` (safe on constant arrays).
- `standardise(arr)` — Computes z-scores using population standard deviation.
- `replace_outliers(arr, n)` — Replaces values more than `n` standard deviations from the mean using `np.where`.
- `top_k_indices(arr, k)` — Returns indices of the `k` largest 1D elements in descending order.
- `moving_average(arr, w)` — Computes a valid `w`-element moving average via `np.convolve`.

## Setup & Run

```bash
python -m pip install numpy
cd numpy_vectorisation_assignment
python benchmark.py
python part_b_views_copies.py
python part_c_broadcasting.py
python test_stats.py
```
