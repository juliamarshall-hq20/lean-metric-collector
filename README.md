# lean-metric-collector

> Lightweight Python CLI utility (85b351) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/juliamarshall-hq20/lean-metric-collector.git
cd lean-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "bravo, foxtrot, orbit"
metric-collector --verbose
```

## Highlights

- Build `0.5.5` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 juliamarshall-hq20.
