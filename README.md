# clouddesk

A full Linux desktop (XFCE) reachable over **RDP**, running on GitHub Actions.
Free, public repo, no card, no KYC, 24/7 for as long as you want (jobs restart every 5h).

Runner: 4 vCPU / 16 GB RAM / 14 GB SSD, ubuntu-latest.

## Connect

1. Actions -> **desk** -> **Run workflow**.
2. Open the run, read one of:
   - `TAILSCALE TARGET: 100.x.y.z:3389` (needs the `TS_AUTHKEY` secret)
   - `serveo.net:PORT` (works with no account, public port)
3. On Windows: `mstsc /v:<target>`
4. User: `runner`
5. Password: your `RDP_PASS` secret

## Optional: private access via Tailscale (recommended)

Faster and nobody else can reach the port.

1. `login.tailscale.com/admin/settings/keys` -> Generate auth key
2. Tick **Reusable** and **Ephemeral**
3. Repo Settings -> Secrets and variables -> Actions -> `TS_AUTHKEY` = that key
4. Install Tailscale on your PC, log in with the same account

## Limits

- Job hard cap is 6h; the cron starts a fresh runner every 5h.
- Every restart wipes the disk. Push what matters.
- Actions minutes are unlimited for standard runners in **public** repos.
