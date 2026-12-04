# Quest 2: Automatic Deploys, Scheduled Backups & Uptime Monitoring

## Live Production Environment
* **Live URL:** https://shayaankhan78.github.io/nexlevr-cloud-security-quests1/
* **Repository:** https://github.com/shayaankhan78/nexlevr-cloud-security-quests1

## 1. Automatic Deployment (CI/CD)
* **Workflow:** `.github/workflows/static.yml`
* **Trigger:** Every push to the `main` branch automatically builds and deploys the latest site files to GitHub Pages with zero manual intervention.

## 2. Automated Scheduled Backups
* **Workflow:** `.github/workflows/backup-and-uptime.yml` (`scheduled-backup` job)
* **Schedule:** Runs automatically every 6 hours (`cron: '0 */6 * * *'`) and supports manual `workflow_dispatch` triggers.
* **Mechanism & Retention:** Packages production files (`index.html`, `quest-1-hosting-plan.md`, `README.md`) into a timestamped `.tar.gz` archive and uploads it as a GitHub Actions artifact with a 30-day retention policy.

## 3. Uptime Health Check & Automated Alerting
* **Workflow:** `.github/workflows/backup-and-uptime.yml` (`uptime-monitor` job)
* **Mechanism:** Sends an HTTP status check to the live production URL every 6 hours. If the response code is anything other than `200 OK`, the workflow fails and automatically opens a high-priority GitHub Issue (`🚨 Uptime Alert: Production Site Unreachable`) to notify the engineering team.
