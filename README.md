# Computational Theory

## Overview

This repository holds my submission for the Computational Theory assessment. In it, I build the SHA-256 hash function in Python from first principles, using the NIST Secure Hash Standard (FIPS 180-4) as the specification.

The notebook develops the algorithm one piece at a time. It starts with how SHA-256 data is represented in Python, then adds the bitwise functions, the round constants, message padding and parsing, and finally the compression function.

Problem 6 joins these pieces into one function, `sha256(msg)`. I test it against Python's `hashlib.sha256` and against digests published by NIST.

My goal was a clear, readable implementation that follows the standard step by step. It runs in Python loops, so it is far slower than `hashlib`, which is the right choice for real use.

## Repository Contents

| File | Description |
|---|---|
| `problems.ipynb` | The assessment notebook, with explanations, code and tests for Problems 1 to 6. |
| `README.md` | Project overview and instructions for running the notebook. |
| `.gitignore` | Keeps the virtual environment, caches and other generated files out of the repository. |
| `AGENTS.md` | Instructions for AI assistants to support my learning without completing the work. |

## Topics Covered

The notebook has one level 2 heading per problem, each with a Background section, numbered steps, tests, a summary and references.

| Problem | Title | Summary |
|---|---|---|
| 0 | Tracking with GitHub Issues | Each problem had its own GitHub Issue, closed once that problem was finished. |
| 1 | Representing SHA-256 Data | Words as `np.uint32`, messages as `bytes`, 512-bit blocks, the 256-bit digest and big-endian byte order. |
| 2 | SHA-256 Bitwise Operations | The six functions `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0` and `sigma1`, tested with hand-calculated values. |
| 3 | Generating the SHA-256 Constants | All 64 round constants calculated from the cube roots of the first 64 primes and compared with the published table. |
| 4 | Padding and Parsing Messages | A `block_parse(msg)` generator that pads a message and yields sixteen-word blocks, tested at the padding boundaries. |
| 5 | The SHA-256 Compression Function | The 64-word message schedule, the 64 rounds and `compress(state, block)`, checked against the NIST worked example. |
| 6 | Complete SHA-256 | `sha256(msg)`, tested with empty, ASCII, non-ASCII, boundary-length and long messages. |

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/BALCER1/computational_theory.git
cd computational_theory
```

A virtual environment is recommended:

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS and Linux
source .venv/bin/activate
```

Install NumPy and Jupyter:

```bash
pip install numpy notebook
```

Open the notebook:

```bash
jupyter notebook problems.ipynb
```

It can also be opened in VS Code with the Jupyter extension, using the `.venv` kernel.

Run the cells in order. For a clean run, restart the kernel and run all cells. Each section checks its results with `assert` statements, so a failed check stops the notebook with an error. The full notebook takes only a few seconds to run.

## Using the sha256() Function

After the notebook has been run, `sha256()` is available in the session. Pass it a `bytes` object and it returns the digest as 64 lowercase hexadecimal characters:

```python
sha256(b"abc")
# 'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad'
```

Text has to be converted to bytes first, for example `sha256("café".encode("utf-8"))`.

## Approach

- **Unsigned 32-bit words:** every word is a NumPy `uint32`, so additions wrap modulo 2^32 as the standard requires. I use `np.errstate(over="ignore")` to hide the expected overflow warnings.
- **Big-endian order:** blocks are read, and the digest is written, as big-endian words using NumPy's `">u4"` type.
- **Reuse:** each problem builds on the last. `sha256()` uses `H` from Problem 1, the Problem 2 functions, `K` from Problem 3, `block_parse()` from Problem 4 and `compress()` from Problem 5.
- **Testing:** each step is checked as it is built. Where possible, tests use values worked out by hand or published by NIST, not just `hashlib`. The final function matches `hashlib.sha256` for the empty message, ASCII and UTF-8 text, the 55/56 and 119/120 byte padding boundaries, and a 10,000-byte message.

## Requirements

- Python 3 (tested with Python 3.12 and 3.15)
- NumPy (tested with 2.5.5)
- Jupyter Notebook, or VS Code with the Jupyter extension

`hashlib` comes with Python and needs no installation.

## References

- NIST, [Secure Hash Standard (FIPS 180-4)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf). The specification this implementation follows.
- NIST, [SHA-256 worked examples](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf). Intermediate values and digests used in the tests.
- Eastlake and Hansen, [RFC 6234](https://www.rfc-editor.org/rfc/rfc6234.html). A second description of SHA-256.
- Python documentation, [hashlib](https://docs.python.org/3/library/hashlib.html). Used to check the output of `sha256()`.
- NumPy documentation, [NumPy](https://numpy.org/doc/stable/). Fixed-width integers and byte-order handling.
