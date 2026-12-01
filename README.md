# Password/Secrets Generator CLI

A CLI to generate cryptographically secure random passwords, with configurable length and charset.


> Status: Phase 2 in progress (ruff + mypy done, tests next)

---

## What it does

By the end of this project:

- Passwords are generated with Python's `secrets` module (CSPRNG), not `random`, which is predictable and unsafe for cryptographic purposes
- Length, character categories (uppercase, lowercase, digits, symbols) and number of passwords are configurable via CLI flags
- Invalid input (non-positive length, every charset disabled) fails fast with a clear message and a non-zero exit code, not a traceback
- stdout carries only the passwords, logs and errors go to stderr, so output can be piped safely and the password value is never logged
- Code quality is enforced by tooling: ruff + mypy for lint and types, pytest for tests, pip-audit for dependency scanning, all wired into `just check` and pre-commit

---

## Why I'm building it

With a background in SRE/Cloud Engineering, I'm familiar with secrets management and credential rotation concepts in production, but had never written a generator myself. I'm building this to learn Python fundamentals (`secrets`, `argparse`) while connecting them to real-world security practices.

---

## Stack

| Component | Technology | Notes |
|---|---|---|
| Language | Python >= 3.13 | |
| Package manager | uv | |
| CLI parsing | `argparse` (stdlib) | |
| Random generator | `secrets` (stdlib) | CSPRNG, not `random` |
| Logging | loguru | Writes to stderr, never logs password values |
| Linting & formatting | ruff | Includes `S` (bandit) security rules |
| Type checking | mypy | `strict = true` |
| Testing | pytest + pytest-cov | Phase 2 |
| Dependency security scan | pip-audit | Phase 2 |
| Task runner | Just (`Justfile`) | Phase 2 |
| Pre-commit hooks | pre-commit | Phase 2 |

---

## Folder Structure

Current (Phase 1, small project):

```
password-generator/
├── main.py
├── pyproject.toml
├── uv.lock
├── .python-version
├── .gitignore
├── LICENSE
├── ROADMAP.md
└── README.md
```

Will grow in Phase 2 (`src/`, `tests/`, `Justfile`).

---

## Installation

Requires [uv](https://docs.astral.sh/uv/) and Python >= 3.13.

```powershell
git clone https://github.com/radivan15/password-generator.git
cd password-generator
uv sync
```

---

## How to Run

```powershell
uv run python main.py
```

By default it prints one 16-character password using lowercase, uppercase, digits and symbols.

| Flag | Description |
|---|---|
| `--length N` | Password length (default: 16) |
| `--no-lowercase` | Exclude `a-z` |
| `--no-uppercase` | Exclude `A-Z` |
| `--no-digits` | Exclude `0-9` |
| `--no-symbols` | Exclude symbols (`string.punctuation`) |
| `--count N` | Number of passwords, one per line (default: 1) |

Examples (output is random, yours will differ):

```powershell
PS> uv run python main.py
?g9BK})<)tPAsgl|

PS> uv run python main.py --length 24 --no-symbols
XWpHqd9prk0CQvB1tjuydwTW

PS> uv run python main.py --length 6 --no-lowercase --no-uppercase --no-symbols
768992

PS> uv run python main.py --count 3 --length 12
EutGW~U?W[1Q
OI5Rs4Wk8>Vp
/~|4z%g"X*!B
```

Passwords go to stdout, logs go to stderr (via loguru, with `diagnose=False` so variable values never appear in tracebacks). The password value itself is never logged. To get passwords only, e.g. for piping:

```powershell
PS> uv run python main.py --count 4
UvUXo{B6Hzy$|T4A
v`CNaP(C\HS:BIw*
]w,5wRG<0CavXmCk
DBF}!b>&\.^<.'Q#
2026-11-18 20:09:45.949 +07:00 | INFO     | __main__:main:68 - Generated 4 password(s) of length 16

PS> uv run python main.py --count 4 2>$null
9|5\`h9[@w26X\fB
G([N>']IG;o+{Y|Z
'*TnrU_w6jA7}W^_
nCfhb&[0IY0bwR9;
```

Invalid input is rejected with a message on stderr and exit code `2`, with no traceback:

```powershell
PS> uv run python main.py --length 0
usage: main.py [-h] [--length LENGTH] [--no-uppercase] [--no-lowercase] [--no-digits] [--no-symbols] [--count COUNT]
main.py: error: --length must be a positive integer

PS> uv run python main.py --no-lowercase --no-uppercase --no-digits --no-symbols
usage: main.py [-h] [--length LENGTH] [--no-uppercase] [--no-lowercase] [--no-digits] [--no-symbols] [--count COUNT]
main.py: error: at least one character set must be enabled
```

---

## Development

Lint, format, and type checks (config in `pyproject.toml`):

```powershell
uv run ruff check .           # lint (style, bugs, insecure patterns)
uv run ruff format --check .  # verify formatting; drop --check to apply
uv run mypy main.py           # strict type checking
```

---

## Roadmap

Detailed execution roadmap is in [ROADMAP.md](ROADMAP.md).

---

## License

MIT — see [LICENSE](LICENSE).