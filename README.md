# Short squeeze screener
1. Upload everything in this folder to your GitHub repo, keeping the folders. Replace the old scan.py, docs/index.html and .github/workflows/scan.yml.
2. Open scan.py and put your email in the CONTACT line near the top (SEC asks scripts to identify themselves).
3. Settings > Pages > Deploy from a branch > main > /docs (skip if already set).
4. Actions > daily-scan > Run workflow for the first scan. After that it runs every weekday before the open and after the close.
5. Open https://<username>.github.io/<repo>/ on your phone.
History is saved by the scanner in docs/history/fees.json and docs/history/symbols.json.
