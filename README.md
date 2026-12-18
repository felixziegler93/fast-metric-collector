# fast-metric-collector

> Lightweight Python CLI utility (fb5e05) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/felixziegler93/fast-metric-collector.git
cd fast-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "pulse, nord, cobalt"
metric-collector --verbose
```

## Highlights

- Build `0.2.1` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 felixziegler93.
