# Local Hermes upgrade guards

These patches preserve local fixes that may be overwritten by `hermes update`.

## codex-noninteractive-mcp-approvals.patch

Purpose: propagate noninteractive MCP approval routing into Codex app-server threads while retaining the normal sandbox.

Apply after updating Hermes:

```bash
git apply --3way local-patches/codex-noninteractive-mcp-approvals.patch
```

Then run:

```bash
scripts/run_tests.sh tests/agent/transports/test_codex_app_server_session.py -q
scripts/run_tests.sh tests/agent/test_codex_app_server_integration.py -q
```

Do not apply blindly if upstream has already implemented equivalent approval-policy propagation.
