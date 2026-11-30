# Computational Theory

## Overview

This repository contains my work for the Computational Theory assessment. It implements the SHA-256 hashing algorithm in Python, following the NIST Secure Hash Standard (FIPS 180-4), and tests the result against Python's `hashlib`.

## Repository Contents

| File | Description |
|------|-------------|
| `problems.ipynb` | Notebook containing explanations, implementations and tests for Problems 1–6. |
| `AGENTS.md` | Project guidance file required by the assessment. |
| `requirements.txt` | Python dependencies. |
| `.gitignore` | Files excluded from version control. |
| `README.md` | Project overview and setup instructions. |

## Problems

1. **Representing SHA-256 Data:** Python representations for words, blocks, messages and hash values.
2. **Bitwise Operations:** `Ch`, `Maj`, `Σ0`, `Σ1`, `σ0` and `σ1` using NumPy 32-bit unsigned integers.
3. **Constants:** Generating the 64 round constants from the cube roots of the first 64 primes.
4. **Padding and Parsing:** A `block_parse(msg)` generator yielding 512-bit message blocks.
5. **Compression Function:** The message schedule and the 64 rounds of compression.
6. **Complete SHA-256:** A `sha256(msg)` function tested against `hashlib.sha256`.

Progress on each problem was tracked using GitHub Issues.

## Setup

Requires Python 3.10 or newer.

```bash
git clone https://github.com/Roanbradley/Computational-Theory.git
cd Computational-Theory
pip install -r requirements.txt
jupyter notebook problems.ipynb
```

To reproduce a clean run, restart the kernel and select **Run All**. The notebook runs in under three minutes.

## References

- [NIST FIPS 180-4: Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4): the specification followed throughout, in particular sections 5.1.1, 5.2.1 and 6.2.2.
- [NumPy Documentation](https://numpy.org/doc/stable/): fixed-width integer types.
- [Python `hashlib` Documentation](https://docs.python.org/3/library/hashlib.html): reference implementation used for testing.