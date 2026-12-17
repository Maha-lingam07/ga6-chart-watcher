# GA6 Chart Watcher

This repository runs `chart_watcher.py` through GitHub Actions. Before enabling it, save the GA6 URL, authenticated browser state, API key, GitHub token, and public output repository name as GitHub Actions repository secrets. Never commit these values.

See `../SETUP.md` in the prepared package for the setup commands. `capture_login.py` is run locally once to create the browser state secret; keep its output private and delete it after adding the secret.
