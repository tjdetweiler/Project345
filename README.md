# Short squeeze screener

Files in this zip (upload all of them to your GitHub repo, keeping the folders):
- scan.py
- docs/index.html
- docs/data.json
- .github/workflows/scan.yml   (a hidden folder: if your browser skips it, create the file in GitHub with Add file > Create new file and name it .github/workflows/scan.yml)

Setup
1. Settings > Secrets and variables > Actions > New repository secret. Name: SEC_CONTACT. Value: your email. (Keeps your email out of the public code.)
2. Settings > Pages > Deploy from a branch > main > /docs.
3. Actions > daily-scan > Run workflow. After that it runs every weekday before the open and after the close.
4. Open https://<username>.github.io/<repo>/ on your phone.

History is saved by the scanner in docs/history/ (borrow fee, shares available, volume, short interest, implied volatility).
