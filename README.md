# Short squeeze screener with a learning model

PUBLIC repo (this folder): scan.py, learn.py, docs/index.html, docs/journal.html,
  .github/workflows/scan.yml, .github/workflows/train.yml
PRIVATE repo (you create it): holds the logged scans, outcomes, trained model and your trades.

Setup
1. Create a private repo, for example squeeze-data, and tick "Add a README" so it has a main branch.
2. Create a fine-grained personal access token: Settings > Developer settings > Personal access tokens > Fine-grained.
   Repository access: only squeeze-data. Permission: Contents = Read and write. Set an expiry date.
3. In the PUBLIC repo: Settings > Secrets and variables > Actions > New repository secret. Add:
   DATA_REPO  = your-username/squeeze-data
   DATA_TOKEN = the token from step 2
   SEC_CONTACT = your email
4. Upload this folder to the public repo, keeping the folders (.github is hidden).
5. Actions > daily-scan > Run workflow. Look for "Logged for learning: True" in the log.
6. Outcomes are filled in 10 trading days after each scan. The weekly-training workflow runs on Sundays
   (or run it by hand) and writes model.json, report.json and docs/performance.json.

Journal: open journal.html on your site, log trades, and use Export to paste them into trades.json in the private repo.
