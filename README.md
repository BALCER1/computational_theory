# Computational Theory

## Overview

This repository holds my submission for the Computational Theory assessment. In it, I build the SHA-256 hash function in Python from first principles, using the NIST Secure Hash Standard (FIPS 180-4) as the specification.

The notebook develops the algorithm one piece at a time. It starts with how SHA-256 data is represented in Python, then adds the bitwise functions, the round constants, message padding and parsing, and finally the compression function.

Problem 6 joins these pieces into one function, `sha256(msg)`. I test it against Python's `hashlib.sha256` and against digests published by NIST.

I aimed for a clear implementation that follows the standard step by step, so it is written for readability rather than speed. Because it runs in Python loops, it is much slower than `hashlib`, which is what you should use in real code.

## Repository contents

| File | Description |
|---|---|
| `problems.ipynb` | The assessment notebook, with explanations, code and tests for Problems 1 to 6. |
| `requirements.txt` | The Python packages needed to run the notebook. |
| `README.md` | This file: an overview of the project and how to run it. |
| `.gitignore` | Keeps the virtual environment, caches and other generated files out of the repository. |
| `AGENTS.md` | Instructions for AI assistants, required by the assessment brief, so that they support my learning without completing the work for me. |

The notebook doesn't need any data files or images, so there are no extra folders.

## Topics covered

Each problem has its own level 2 heading in the notebook, with a background section, numbered steps, tests, a summary and references.

| Problem | Title | Summary |
|---|---|---|
| 0 | Tracking with GitHub Issues | I tracked each problem with a GitHub Issue, commented on my progress and closed it when the problem was finished. |
| 1 | Representing SHA-256 Data | Words as `np.uint32`, messages as `bytes`, 512-bit blocks, the 256-bit digest and big-endian byte order. |
| 2 | SHA-256 Bitwise Operations | The six functions `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0` and `sigma1`, tested with values worked out by hand. |
| 3 | Generating the SHA-256 Constants | All 64 round constants calculated from the cube roots of the first 64 primes and compared with the table in the standard. |
| 4 | Padding and Parsing Messages | A `block_parse(msg)` generator that pads a message and yields sixteen-word blocks, tested at the padding boundaries. |
| 5 | The SHA-256 Compression Function | The 64-word message schedule, the 64 rounds and `compress(state, block)`, checked against the NIST worked example. |
| 6 | Complete SHA-256 | `sha256(msg)`, tested with empty, ASCII, non-ASCII, boundary-length and long messages. |

## Installation and usage

You need Python 3 and `pip`. These commands clone the repository, install the packages and open the notebook:

```bash
git clone https://github.com/BALCER1/computational_theory.git
cd computational_theory
pip install -r requirements.txt
jupyter notebook problems.ipynb
```

I'd recommend installing the packages in a virtual environment so they stay separate from the rest of your system. Create and activate it before running `pip install`:

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS and Linux
source .venv/bin/activate
```

You can also open `problems.ipynb` in VS Code with the Jupyter extension and pick the `.venv` kernel.

For a clean run, restart the kernel and run all cells. The cells are meant to run in order from top to bottom, and the whole notebook finishes in a few seconds. Every test uses `assert`, so if a check fails the notebook stops with an error instead of carrying on.

## Using the sha256() function

Once the notebook has run, you can call `sha256()` directly. It takes a `bytes` object and returns the digest as 64 lowercase hexadecimal characters:

```python
sha256(b"abc")
# 'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad'
```

Text has to be encoded to bytes first, for example `sha256("café".encode("utf-8"))`.

## Approach

Every word is a NumPy `uint32`, so additions wrap modulo 2^32 the way the standard requires. Overflow is expected here, so I use `np.errstate(over="ignore")` to stop NumPy warning about it.

Blocks are read, and the digest is written, as big-endian words using NumPy's `">u4"` type.

Each problem builds on the one before it. `sha256()` uses `H` from Problem 1, the functions from Problem 2, `K` from Problem 3, `block_parse()` from Problem 4 and `compress()` from Problem 5.

I tested each step as I built it. Where I could, I checked against values worked out by hand or published by NIST rather than relying only on `hashlib`. The final function matches `hashlib.sha256` for the empty message, ASCII and UTF-8 text, the 55/56 and 119/120 byte padding boundaries, and a 10,000-byte message.

## Requirements

The packages are listed in `requirements.txt`:

- NumPy, for the 32-bit unsigned integer arithmetic (tested with 2.5.5)
- Jupyter Notebook, to open and run `problems.ipynb`

I tested the notebook with Python 3.12 and 3.15. `hashlib` is part of the Python standard library, so it doesn't need installing.

## References

- NIST, [Secure Hash Standard (FIPS 180-4)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf). The specification this implementation follows.
- NIST, [SHA-256 worked examples](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf). Intermediate values and digests used in the tests.
- Eastlake and Hansen, [RFC 6234](https://www.rfc-editor.org/rfc/rfc6234.html). A second description of SHA-256.
- Python documentation, [hashlib](https://docs.python.org/3/library/hashlib.html). Used to check the output of `sha256()`.
- Python documentation, [pip requirements files](https://pip.pypa.io/en/stable/reference/requirements-file-format/). The format of `requirements.txt`.
- NumPy documentation, [NumPy](https://numpy.org/doc/stable/). Fixed-width integers and byte-order handling.
