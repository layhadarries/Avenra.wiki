# Verification and status

## Verified application checkpoint — 2026-10-29

Commit [`bf26d70`](https://github.com/layhadarries/Avenra/commit/bf26d704e1b96b9eae6c20466d3f51b35ecebb28) on `tazio` passed [push run 40860446230](https://github.com/layhadarries/Avenra/actions/runs/40860446230):

| Job | Result |
| --- | --- |
| Secret and private-file guard | Passed |
| Security | Passed |
| Regression — Python 3.12 | Passed |
| Regression — Python 3.14 | Passed |

Both regression jobs completed Python tests, Node.js checks and the configured isolated browser journeys. The vault browser helper now waits for initialization before filling the setup/unlock form; this resolves the readiness race seen in the earlier PR run. Local verification also passed all six browser suites using that helper, including 54 automated accessibility scans.

Recent work includes cross-case authorization checks, explicit referral/capacity transaction boundaries, hash-verified Python dependency installs and secret/private-file checks before commits, pushes and dependent CI jobs.

The [workflow](https://github.com/layhadarries/Avenra/blob/tazio/.github/workflows/verify.yml) runs on pushes, pull requests and manual dispatch. PR #8 was closed without merging; development remains on `tazio` and `main` is preserved.

## Local checks

From the repository root with the virtual environment activated, use a local development shell without live database or provider configuration.

```fish
python tools/install_dependencies.py --profile dev
make security-setup
python -m pip check
python tools/security_gate.py --lock-check
make test
node --test tests/*.cjs
```

Unlike the release runner below, direct `make test` inherits the shell environment. Keep hosted settings out of that shell.

### Browser checks

```fish
python -m playwright install chromium
npm ci --prefix tools/a11y --ignore-scripts --no-audit --no-fund
npm audit --prefix tools/a11y --audit-level=moderate
python tests/stage5_pwa_browser.py
python tests/stage9_vault_browser.py
```

CI uses `python -m playwright install --with-deps chromium` to include Linux system dependencies. Individual `*_browser.py` scripts use temporary fictional fixtures; a filename containing `hosted` does not itself mean a live hosted test.

### Complete local release checks

Install both development and security dependencies in the local verification environment, then run:

```fish
python tools/install_dependencies.py --profile dev
python tools/install_dependencies.py --profile security
python -m playwright install chromium
npm ci --prefix tools/a11y --ignore-scripts --no-audit --no-fund
make security-setup
make release-check
```

The release runner removes provider/hosted settings from its subprocesses, disables notification sends, runs Python and Node tests, security gates and the configured browser journeys, and stops on failures. It does not deploy, apply hosted migrations or prove real provider delivery.

## Secret and dependency checks

- `make security-setup` installs the checksum-pinned Gitleaks release and enables the tracked hooks; `make set-up` includes this for new clones.
- Before commit, the guard scans exact staged Git blobs. Before push, it scans reachable history, including files subsequently deleted.
- `make secrets-check` runs staged and history checks manually. The guard reports locations/rule names without matched credential values.
- Python install profiles enforce reviewed artifact hashes. CI also checks dependency advisories and SBOM coverage.

See [secret protection](https://github.com/layhadarries/Avenra/blob/tazio/docs/secret-protection.md) and [dependency locking](https://github.com/layhadarries/Avenra/blob/tazio/docs/dependency-locking.md). Native GitHub protection settings are separate from these repository checks; the preserved `main` branch is not being reconfigured by this development workflow.

## Evidence boundaries and outstanding work

- The newest `tazio` revision and hosted dependency inventory have not been independently verified as deployed.
- A Twilio console test succeeded previously; custom Avenra SMS delivery remains unverified after trial rejection 572006.
- Supabase backup inventory access, an isolated restore target and measured hosted recovery remain outstanding.
- CI and Chromium mobile emulation do not establish universal physical-phone/background behaviour.
- Automated accessibility checks do not replace manual review; the local axe run retained a manual colour-contrast review item.
- Independent security review, governance and pilot requirements remain in the [roadmap](https://github.com/layhadarries/Avenra/wiki/Architecture-and-roadmap).

The [2026-10-26 authentication/SMS report](https://github.com/layhadarries/Avenra/blob/tazio/docs/final-auth-sms-verification.md) is historical. Its unavailable-browser result is superseded for the current application checkpoint by the successful browser CI above; its report does not establish hosted rollout or delivery.
