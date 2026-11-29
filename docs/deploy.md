# Production deployment (Docker and Cloudflare Tunnel)

These are the maintainer's steps for the live instance. Replace `mm-game.selfserved.ai` with your own
hostname, and set `PUBLIC_ORIGIN` and `ALLOWED_ORIGINS` before `docker compose up`.

The live deployment uses **https://mm-game.selfserved.ai**.

1. Copy the project folder to the self-hosted machine and start the single app instance:

   ```bash
   docker compose up -d --build
   curl -fsS http://127.0.0.1:8821/health
   ```

2. In the Cloudflare Zero Trust dashboard, select the tunnel connected to your self-hosted machine, then add a **Public hostname**:

   - **Subdomain:** `mm-game`
   - **Domain:** `selfserved.ai`
   - **Type:** HTTP
   - **Service URL:** `http://127.0.0.1:8821`

Cloudflare Tunnel creates/uses an appropriate DNS route when managed through the dashboard. For this config-file-managed tunnel, add an ingress rule for `mm-game.selfserved.ai` to `http://127.0.0.1:8821` and ensure the hostname has a proxied CNAME to the tunnel UUID.

The account's wildcard Access application protects `*.selfserved.ai`. Run
`CLOUDFLARE_ACCOUNT_ID=<your-account-id> CLOUDFLARE_API_TOKEN=<token> python3 scripts/configure-public-access.py apply`
to create the more-specific
public bypass for this invitation-based game; this does not change Access on any
other hostname.

3. Visit `https://mm-game.selfserved.ai/` from a phone on mobile data. Create a room and scan the QR code from a second device. Cloudflare proxies WebSocket upgrades through the same tunnel route.

4. For this invitation-based public game, do not turn on Cloudflare Access identity login unless every guest can authenticate. Consider Cloudflare WAF/rate limits to reduce automated room creation or connection floods.

**Operational note:** Active rooms live only in memory; restarting this container ends ongoing games. Only run one replica until shared room/session state is implemented.

## Operations

```bash
docker compose ps
docker compose logs --tail 100
docker compose up -d --build
docker compose restart
```

The container binds only to Mac loopback on port 8821, runs as the unprivileged
Node user with all Linux capabilities dropped, uses a read-only filesystem, has
CPU/memory/PID limits, and restarts automatically unless deliberately stopped.

## Verified deployment state (2026-11-22)

- Unit and integration tests: 7/7 passing, including host and participant reconnection.
- Public HTTPS: HTTP 200 with a valid `*.selfserved.ai` certificate.
- WebSocket: public `wss://` create/join/start/move flow passed through Cloudflare.
- Capacity: 10 synchronized clients passed; player 11 was rejected as expected.
- QR: generated SVG matched the expected public join URL byte-for-byte.
- Refresh recovery: browser-tested “Resume as host” and “Rejoin as participant” paths restore the same identities without duplicate players.
- Recovery: terminating the Node process incremented the container restart count and returned to healthy automatically.
- Cloudflare: proxied tunnel CNAME plus hostname-specific public Access bypass; the wildcard Access protection for other services remains unchanged.

Re-run the public validation with:

```bash
npm run validate:deployment -- https://mm-game.selfserved.ai
```
