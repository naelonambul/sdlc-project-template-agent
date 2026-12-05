# Host decisions

The supplied [ruleset](../.github/main-protection.json) preserves the corpus's owner-review trust stage. The owner provisions a separate agent identity and installs host protections. Local JSON validation cannot establish that a remote host applied them, that credentials belong to the agent, or that a reviewer is the owner.

`python3 scripts/policy.py --host-snapshot <file>` checks an offline capture with `ruleset`, `repository` and `agent_login` fields. It never contacts or modifies a host. Capture authenticity, permissions and provider compatibility need owner verification.

Do not fall back to owner credentials. Workflow pushes and any change to the owner-review trust stage remain owner handoffs. A local commit or a green test run is not authorization to push, merge or deploy.
