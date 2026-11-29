# Dots Party

[![test](https://github.com/rickpmpers/dots-party/actions/workflows/test.yml/badge.svg)](https://github.com/rickpmpers/dots-party/actions/workflows/test.yml)

A mobile-first, browser-based multiplayer **Dots and Boxes** game. One player hosts a room, up to **10 total players (host + 9 friends)** join using a six-character code or QR code, and moves update live over WebSockets.

Hosts and participants can refresh or reopen the site and use the saved-game card to return with the same identity, role, score, and game state. The last room is remembered on that browser even when the room query parameter is missing.

**[Play it](https://mm-game.selfserved.ai)**

![A two-player game in progress](docs/screenshot.png)

## Get started locally

Requires Node.js 20+.

```bash
npm install
npm start
```

Open `http://localhost:3000`. To play from other devices on the same Wi-Fi, open `http://YOUR_COMPUTER_LAN_IP:3000` (and allow the port through your firewall). For friends on the internet, deploy the server to a public HTTPS host with WebSocket support; **localhost and private Wi-Fi addresses will not work for remote friends**.

## Deploy online

The project is a standard Node.js HTTP + WebSocket server. Deploy it to any always-running Node host supporting WebSockets (e.g. Render Web Service, Railway, Fly.io, or a VM). Set the start command to `npm start`, set runtime to Node 20+, and expose `PORT` (automatically provided by most hosts). Use the HTTPS URL supplied by the host.

WebSockets should be proxied with `Upgrade`/`Connection` headers. Avoid purely static hosting, and avoid serverless platforms that do not maintain WebSocket connections. The server binds `0.0.0.0` and respects `PORT`.

## Rules

- 6 x 6 dots provide 25 boxes.
- Players take turns drawing a line between adjacent dots.
- Closing a fourth side claims that box and grants another turn.
- The game ends when all 25 boxes are claimed; highest score wins. Ties are supported.
- If a player disconnects on their turn, the next connected player goes. Returning players can resume with a stored browser token.

## Practical limitations

- Rooms and active games live in **server memory**; restarting the server loses games. Scale this deployment to **one instance**, unless you add Redis or another shared store and cross-instance WebSocket messaging.
- Room codes are invitation codes, **not** strong authentication. Join links should be shared only with intended players. Room creators can start new rounds.
- Currently up to **10 total players**, not 10 guests plus a host.
- The host starts a round once 2+ connected players are present. New players cannot join after the round starts (reconnects can).
- For reliable larger-scale production: add persistent rooms, edge WAF controls, and an optional host-transfer mechanism. The current server already applies per-socket message limits, per-IP room-creation limits, origin checks, and a global room cap.

## Deploy with Docker

```bash
PUBLIC_ORIGIN=https://your.host ALLOWED_ORIGINS=https://your.host docker compose up -d --build
```

Without those two variables the compose file uses the maintainer's hostname. Full steps, including Cloudflare Tunnel: [docs/deploy.md](docs/deploy.md).

## Contributing

Run `npm test`, then see [CONTRIBUTING.md](CONTRIBUTING.md). Released under the [MIT License](LICENSE).
