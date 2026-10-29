# Developer setup

## Requirements and branch workflow

- Python 3.12 or 3.14; CI exercises both versions on Linux.
- Node.js 24 for JavaScript checks and accessibility tooling.
- Git, Make and Fish for the examples below.
- Playwright Chromium for browser checks.

Work on `tazio`, the personal development branch. Preserve `main` as the hackathon snapshot. Complete the changes and relevant checks before one final code commit and push to `tazio`.

For a new checkout:

```fish
git clone --branch tazio https://github.com/layhadarries/Avenra.git
cd Avenra
make set-up
source .venv/bin/activate.fish
```

For an existing checkout, check `git status` and use `git switch tazio` before editing. Preserve any existing local work.

`make set-up` creates `.venv`, installs the runtime using reviewed SHA-256 dependency locks and enables the repository's commit/push secret checks. The installer provisions pinned build tools for the source-only `http-ece` dependency. For the full process, see [dependency locking](https://github.com/layhadarries/Avenra/blob/tazio/docs/dependency-locking.md) and [secret protection](https://github.com/layhadarries/Avenra/blob/tazio/docs/secret-protection.md).

## Create a local runtime

Use a development shell without hosted database or provider credentials:

```fish
python tools/prepare_dashboard.py
source ~/.local/share/avenra-dashboard/runtime.fish
make run
```

Open `http://127.0.0.1:5050`.

The preparation tool creates a private runtime under `~/.local/share/avenra-dashboard/`, with a separate SQLite database, upload directory and persistent application secret. The new database has schema but no demo accounts or cases. If the original local database exists, the tool backs it up first; it preserves that database and its uploads. Re-running preserves an existing prepared runtime.

Source `runtime.fish` in each terminal used to run the app or provision local accounts. Keep its contents outside source control, logs and chat. Local database/upload paths must remain separate from hosted settings.

## Staff access

An empty login screen is expected until an account is invited and activated. Staff sign-in requires a password and authenticator TOTP; email recovery preserves MFA. Follow [staff accounts and email](https://github.com/layhadarries/Avenra/wiki/Staff-accounts-and-email) to configure the correct runtime, sender and invitation origin.

Local SQLite accounts do not appear on the hosted dashboard. Browser acceptance tests create temporary fictional accounts and use fake providers; they do not require inviting real staff into the demo.

## Development checks

Install the development profile before browser tests:

```fish
python tools/install_dependencies.py --profile dev
python -m playwright install chromium
npm ci --prefix tools/a11y --ignore-scripts --no-audit --no-fund
```

See [verification and status](https://github.com/layhadarries/Avenra/wiki/Verification-and-status) for unit, JavaScript, browser and release-check commands. On Linux, Playwright's `--with-deps chromium` option also installs required browser system libraries.

Existing clones can enable the local secret guard with `make security-setup`. `make secrets-check` scans the staged files and current Git history. Keep the local memory book and other operator-only notes outside Git and deployment bundles.
