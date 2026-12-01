# clouddesk

Free Linux desktop over RDP, running on GitHub Actions. No card, no KYC.

## 1. Add two secrets
Settings -> Secrets and variables -> Actions -> New repository secret:

| Name | Value |
|---|---|
| `RDP_PASS` | any password you want for the desktop login |
| `TS_AUTHKEY` | Tailscale auth key, tick **Reusable** + **Ephemeral** |

Tailscale key: https://login.tailscale.com/admin/settings/keys

## 2. Run it
Actions -> desk -> Run workflow. Open the `tailnet` step, read the
`RDP target` line. That is the IP.

## 3. Connect
Install Tailscale on your PC and log into the same account, then:

    mstsc /v:<ip>

user `runner`, password from `RDP_PASS`.

## Notes
- job cap is 6h, cron restarts it every 5h
- disk is wiped on every restart, push what matters
- runner: 4 vCPU / 16 GB / 14 GB ssd, ubuntu-latest