# SDLC project template

Agree on the plan with the owner before coding. Edit [intent.md](intent.md) and [spec.md](spec.md) directly as product outcomes and requirements evolve. Record material choices in [DECISIONS.md](DECISIONS.md). Summarize the change, verification and rollback in the pull request.

Run the guardrails locally with the proposed files tracked and BASE set to the comparison commit.

```sh
python3 scripts/policy.py
python3 scripts/comment_ratchet.py --base "$BASE"
python3 -m unittest discover -s scripts/tests -p 'test_*.py'
```

Adopters maintain their own product checks. See [host setup](docs/host-setup.md), [template upgrades](.agents/skills/template-upgrade/SKILL.md), [review guidance](REVIEW.md) and [attribution](docs/attribution.md).
