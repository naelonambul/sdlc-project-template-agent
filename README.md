# SDLC Project Template

An agent-neutral repository control plane. Product outcomes, architecture trade-offs and acceptance of residual risk remain owner decisions.

The control plane uses Python 3 and Git. A source ZIP needs a Git checkout with symlinks and executable modes preserved before its tests can run.

```sh
python3 scripts/repo.py --help
python3 scripts/tests/run.py
python3 scripts/repo.py lint
python3 scripts/eval/harness.py --help
```

Host decisions: [host setup](docs/host-setup.md). Review judgments: [review policy](REVIEW.md). [Source acknowledgments](docs/attribution.md).
