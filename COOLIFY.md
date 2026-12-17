# Moving to Coolify

Two apps from this one repo, both on the Contabo server:

| App | Coolify base directory | Port | Domain |
| --- | --- | --- | --- |
| Portfolio (Spring Boot) | `/` | 8080 | `https://timothylweaver.com` (and `www`) |
| Games (nginx, static) | `/games` | 80 | `https://games.timothylweaver.com` |

Both use the **Dockerfile** build pack. Branch: `claude/games-hub` until it's merged, then `main`.

## 1. Games app
1. Coolify > Projects > New > add resource > Private Repository (GitHub App) > `tlweave2/tim-portfolio-website`.
2. Branch `claude/games-hub`, build pack **Dockerfile**, base directory `/games`, port `80`.
3. Domain: `https://games.timothylweaver.com`.
4. Cloudflare DNS: add an **A** record `games` pointing to the server's IP. Leave it **DNS only** (grey cloud) so Coolify can get its Let's Encrypt certificate. After the cert is up you can turn the orange cloud on, with SSL/TLS mode set to **Full (strict)**.
5. Deploy. Check `/`, `/signal-lost/`, `/snowball-siege/`, `/orientation-day/`.

## 2. Portfolio app
1. Same repo, add another resource. Branch `claude/games-hub`, build pack **Dockerfile**, base directory `/`, port `8080`.
2. Copy any environment variables from Railway (Variables tab) into Coolify's Environment Variables. The code reads `PORT`, `GOOGLE_MAPS_API_KEY` and `OPENAI_API_KEY`, all optional.
3. First give it Coolify's generated `sslip.io` address and check it loads. Railway stays live the whole time.
4. When it looks right: add `https://timothylweaver.com,https://www.timothylweaver.com` as its domains, then in Cloudflare point the root `@` and `www` records at the server's IP (DNS only first, same as above). This is the switch. Railway keeps running until you're happy, then you can stop it.

## Updating the games
The `games/site` folder holds built copies of each game. To refresh one, rebuild it and copy the output in:
- Signal Lost: `npm ci && npm run build` in `tlweave2/signal-lost`, copy `dist/` to `games/site/signal-lost/`.
- Snowball Siege: Godot 4.7 `--headless --export-release "Web" build/web/index.html` in `tlweave2/snowball-fight`, copy `build/web/` to `games/site/snowball-siege/`.
- Late Again: GitHub Actions builds it in `tlweave2/biggame` (branch `claude/web-hosting`) into `web/build/`; copy that folder to `games/site/late-again/`.
- Orientation Day: copy `index.html engine.js music.js scenes.json default_badge.jpg audio/` and the clips named in `scenes.json` from `tlweave2/game`.
