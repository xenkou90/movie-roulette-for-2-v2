# Movie Roulette for 2 — Real-Time Movie Matching

[![CI](https://github.com/xenkou90/movie-roulette-for-2-v2/actions/workflows/ci.yml/badge.svg)](https://github.com/xenkou90/movie-roulette-for-2-v2/actions/workflows/ci.yml)

A real-time web app for two people who can't agree on what to watch, live at **[whatshouldwewatch.site](https://whatshouldwewatch.site)**. Each person uses their own phone, you both go through the same movies and tap **Nope** or **I'm in**, and the first one you both say yes to is tonight's movie. It's a ground-up rebuild of the original version, moving from a Next.js client and a separate server to one typed monorepo: **React, TypeScript and Vite** on the client, **Node.js, Express and Socket.IO** on the server.

> **Status:** live since November 2026. The original version's source remains at [movie-roulette-for-two](https://github.com/xenkou90/movie-roulette-for-two).

<p>
  <img src="docs/screenshots/home.jpg" alt="Home screen" width="240" />
  <img src="docs/screenshots/game.jpg" alt="Game screen with a movie poster and Nope and I'm in buttons" width="240" />
  <img src="docs/screenshots/match.jpg" alt="Match screen celebrating a movie both players liked" width="240" />
</p>

## Why rebuild it

The original version worked, but its design made it fragile and hard to change:

- Players were identified by their connection, so a page refresh or a brief network drop counted as leaving, and the room was deleted for both players.
- Screens passed the game to each other through the URL, including the player's name and the matched movie's title and poster.
- The client and server were separate projects with no shared types, so every event's name and payload was written twice and could drift apart.
- Liking a movie your partner hadn't reached yet left you waiting until they caught up.
- There were no tests and no CI, and it was never deployed.

The goal is the same idea and visual identity, with a server that owns the game, sessions that survive real-world connections, and a tested, accessible, deployed implementation.

## How it works

Create a room, share the code or an invite link, and pick together in real time. Your picks stay private; only the match is revealed. No accounts, no sign-up, no ads.

```
Browser ──HTTPS──► nginx ──┬── /           built client files (static)
                           └── /socket.io  ──► Node (127.0.0.1:3001) ──► TMDB
```

```
client/   React app: routes, components, a game state reducer, socket context
server/   Express and Socket.IO: rooms, the matching engine, TMDB integration
shared/   Types and constants used by both sides
deploy/   nginx configuration and the deploy script
docs/     Accessibility audit and screenshots
```

### Design decisions

- **The server is the source of truth.** Rooms, decisions and matches live on the server; clients only display state and send intents. The matching engine is a set of pure, unit-tested functions, and a like counts whenever your partner reaches the same movie, so nobody waits.
- **One typed contract for every event.** `shared/` defines each Socket.IO event and acknowledgement once, so the client and server can't disagree about a payload.
- **Players are identified by a stable ID, not a connection.** A random session token, compared in constant time, lets a player resume their seat after a refresh or network drop. A seat is held for 90 seconds after disconnecting.
- **Idle seats are released, with a warning.** Inactive players get an accessible "Popcorn break?" warning before their seat closes, so rooms never stay open forever.
- **The client game state is a reducer.** Every transition is an explicit, tested action, which avoids stale closures and impossible states.
- **TMDB is treated as unreliable.** Requests retry with exponential backoff and jitter, go through a rate limiter, and share an in-memory details cache with in-flight deduplication.
- **Accessible from the start.** Audited against WCAG 2.2 AA with a screen reader, keyboard, zoom, reduced motion and forced colours; see the [accessibility report](docs/accessibility.md).
- **Secure by default in production.** Node listens on localhost only behind nginx, with HTTPS, HSTS and a strict Content Security Policy.

### Shaped by real use

Before launch, the app was tested on real Android phones, in Firefox and in Messenger's in-app browser. That found posters cropped on phones and sessions lost when Android closed a background tab, and both were fixed.

After launch, the first person to open the live link asked: _"yeah but what does the app do?"_ The explanation had been hidden behind a "How it works" button. Now the home screen's button asks the visitor's own question — **Wait, what is this?** — invite links explain themselves on the Join screen, and the share message reads as a personal invitation.

### Known limitations

- Rooms live in memory, so a server restart ends active games.
- One seat per browser: opening the app in a second tab of the same browser takes over the seat.
- Room codes have about 100,000 combinations; they're short-lived and not a security boundary.
- Vibration isn't available on iPhone.

## Tech stack

- [React](https://react.dev) 19 and TypeScript, built with [Vite](https://vite.dev), with React Router
- Tailwind CSS 4 with a custom color palette, and self-hosted fonts (Archivo Black and Space Mono)
- [Node.js](https://nodejs.org) 24, [Express](https://expressjs.com) 5 and [Socket.IO](https://socket.io) 4, bundled for production with esbuild
- npm workspaces, with a shared package for the typed socket contract and constants
- Movie data from the [TMDB API](https://www.themoviedb.org/), called only from the server
- [Vitest](https://vitest.dev) and React Testing Library for unit and component tests
- ESLint and Prettier
- GitHub Actions CI

## Getting started

Requires [Node.js](https://nodejs.org) 24 and a free [TMDB API key](https://www.themoviedb.org/settings/api). With [nvm](https://github.com/nvm-sh/nvm), `nvm use` picks up the version from `.nvmrc`.

```bash
nvm use
npm ci
cp server/.env.example server/.env
cp client/.env.example client/.env
```

Add your TMDB key to `server/.env`, then start the server and the client in two terminals:

```bash
npm run dev:server
npm run dev:client
```

Then open http://localhost:5173 in two browsers, or in a normal and a private window, to play both sides.

| Command                              | What it does                                                                     |
| ------------------------------------ | -------------------------------------------------------------------------------- |
| `npm run dev:server`                 | Start the server with live reload on port 3001                                   |
| `npm run dev:client`                 | Start the Vite development server on port 5173, proxying Socket.IO to the server |
| `npm run format`                     | Format all files with Prettier                                                   |
| `npm run lint`                       | Check the code with ESLint                                                       |
| `npm run typecheck`                  | Check types with TypeScript in every workspace                                   |
| `npm test`                           | Run the unit and component tests                                                 |
| `npm run build`                      | Build the client into `client/dist/` and the server into `server/dist/`          |
| `npm start`                          | Run the built server                                                             |
| `npm run preview --workspace=client` | Preview the built client, proxying Socket.IO to the running server               |

## Deployment

The app runs on a Hetzner server running Ubuntu. nginx serves the built client and proxies Socket.IO to the Node server, which PM2 keeps running and restarts after a crash or a reboot. HTTPS certificates come from Let's Encrypt and are renewed automatically by Certbot.

On the server:

```bash
/var/www/whatshouldwewatch/deploy/deploy.sh
```

The deploy script fast-forwards to the latest `main`, so everything deployed has passed CI. It installs dependencies with `npm ci`, builds the client and the server, reloads the app with PM2, and fails unless the server's health check responds. The app runs on the Node version pinned in `.nvmrc`, independently of other apps on the same server.

```
nginx ──┬── /var/www/whatshouldwewatch/client/dist   static client
        └── 127.0.0.1:3001                           Node server (PM2: movie-roulette)
```

The nginx configuration is versioned in [`deploy/nginx/whatshouldwewatch.site.conf`](deploy/nginx/whatshouldwewatch.site.conf). To change it, copy it to the server, install it as `/etc/nginx/sites-available/whatshouldwewatch.site`, test with `sudo nginx -t`, and apply with `sudo systemctl reload nginx`.

### Changing settings or secrets

The TMDB key and other server settings live in `server/.env` on the server, which is never committed. After editing it, restart the app so it reads the new values:

```bash
pm2 restart movie-roulette
```

## Workflow

- `main` is protected and always deployable. All work happens on feature branches.
- Every pull request is checked by GitHub Actions: formatting, linting, type checking, unit and component tests, and production builds of the client and the server. A pull request can't be merged unless all checks pass.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org).
- Pull requests are merged with rebase merging, so every individual commit stays visible in a linear history.
- Milestones are tagged, starting with `v0.1-foundation`, up to the first release, `v1.0`.

## Roadmap

- [x] Project foundation: monorepo, shared types, linting and formatting
- [x] Rooms: create, join with a code or invite link, and leave
- [x] TMDB integration with retries, rate limiting and caching
- [x] Matching engine and the real-time game
- [x] Match celebration, Play again and finding a new partner
- [x] Session resume through refreshes and dropped connections
- [x] Idle timeouts with an accessible warning
- [x] Accessibility audit and real-device testing
- [x] CI, tests and a dependency audit
- [x] Deployment to production with HTTPS
- [ ] Android app with React Native
- [ ] iOS app

## Copyright

Code and design © Xeno. All rights reserved.

This product uses the TMDB API but is not endorsed or certified by TMDB. Movie data and posters are provided by [The Movie Database](https://www.themoviedb.org/).
