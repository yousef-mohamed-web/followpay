# FollowPay security test environment

The CI workflow is intended for an authorized test copy of FollowPay. It runs PHP syntax checks, Gitleaks, Semgrep PHP rules, Trivy filesystem checks, then builds the app and MySQL in an internal Docker network.

## Before first run

Commit the application source under `followpay/`, preserving the supplied directory structure. The workflow deliberately fails closed if the source tree is absent.

## Run

Open **Actions → FollowPay Security Audit → Run workflow**, or push a commit / open a pull request.

The Docker Compose network is marked `internal: true`; the app and database cannot initiate external network connections. Only the app is published to loopback on port 8080 for the CI runner's HTTP smoke check. Test-only database credentials are defined in Compose and must never be reused in production.

## Scope and limits

This is a CI security baseline, not a full penetration test and not the Cloudflare AI audit skill. Semgrep and Trivy can report false positives and may require rule/image downloads from the GitHub runner. The application containers themselves run on an isolated internal network. No production data, real SMTP credentials, or external payment services should be used.

The workflow does not run the installer's database setup flow, send email, execute the public cron endpoint, or attempt destructive tests. Review findings manually and validate them only against this disposable environment.
