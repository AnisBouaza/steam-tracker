# steam-tracker

## What it does
The goal of this project is to create a Steam tracker that fetches players, price, discount, reviews of a game, to save in a file, one line per game per run so you build up a history over time

## Usage 
⚠️ Not implemented yet
```bash uv run steam-tracker --games 730,570 --output snapshots.csv
```

## Status and roadmap
- [x] Project initialised with uv
- [x] `main` protected: every change goes through a pull request
- [ ] Fetch player counts, prices, discounts and review scores from the Steam API
- [ ] Save each run as a snapshot to CSV (one row per game per run)
- [ ] Command-line options (`--games`, `--output`)
- [ ] Logging, configuration through environment variables, type hints
- [ ] Tests (pytest) and code quality checks (ruff, pre-commit)
- [ ] CI with GitHub Actions on every pull request
- [ ] Docker image
- [ ] Load snapshots into BigQuery
- [ ] Scheduled runs on Cloud Run with Cloud Scheduler
- [ ] Infrastructure as code with Terraform