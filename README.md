<div align="center">
  <img src="assets/dcbot-banner.svg" alt="RootX — Discord Moderation Bot + Admin Dashboard" width="100%" />
</div>

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![discord.py](https://img.shields.io/badge/discord.py-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)

</div>

# RootX / dc-bot

**RootX** is a multipurpose Discord moderation bot with a web admin dashboard. It combines slash-command moderation, antibot protection, automod rules, audit logging and per-server custom commands in one deployable stack.

> RootX is the Discord bot project in this repository. It is independent and not affiliated with Discord Inc.

---

## Features

### Moderation
- `/ban`, `/kick`, `/purge` with permission checks
- `/userinfo`, `/serverinfo`, `/avatar`, `/ping`, `/help`
- Moderation audit logs

### Protection
- `/antibot` — anti-bot protection
- `/otokoruma` — automatic protection mode
- `/automod-setup`, `/automod-kurallar`, `/automod-stats` — rule setup and statistics

### Server management
- `/setlog`, `/logayarlari` — log channel configuration
- `/komutekle`, `/komutsil`, `/komutlistesi` — per-server custom `!` commands

### Admin dashboard
- Bot statistics and recent actions
- Moderation log viewer with filters
- Analytics and charts
- Runtime settings

---

## Commands

| Command | Description |
|---|---|
| `/ban` | Ban a member |
| `/kick` | Kick a member |
| `/purge` | Bulk delete messages |
| `/antibot` | Configure anti-bot protection |
| `/otokoruma` | Toggle automatic protection |
| `/automod-setup` | Set up automod rules |
| `/automod-kurallar` | List automod rules |
| `/automod-stats` | Show automod statistics |
| `/setlog` | Set the log channel |
| `/logayarlari` | Configure log events |
| `/komutekle` | Add a custom command |
| `/komutsil` | Delete a custom command |
| `/komutlistesi` | List custom commands |
| `/userinfo` | Show user information |
| `/serverinfo` | Show server information |
| `/avatar` | Show a user avatar |
| `/ping` | Check bot latency |
| `/help` | Show help |

---

## Tech stack

| Layer | Technology |
|---|---|
| Bot | Python, discord.py |
| Dashboard | Flask, HTML/CSS/JS |
| Storage | JSON-based local state |
| Deployment | Railway / Procfile / render.yaml |

---

## Quick start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Create the environment file

```bash
cp .env.example .env
```

Add your bot token:

```env
DISCORD_TOKEN=your_bot_token_here
```

> Never commit `.env`, tokens, cookies or production credentials.

### 3. Run the bot

```bash
python main.py
```

### 4. Open the dashboard

```text
http://localhost:5000
```

---

## Deployment

The repository includes `Procfile`, `runtime.txt` and `render.yaml`.

**Railway**

1. Push the repository to GitHub.
2. Create a Railway project and select the repo.
3. Add `DISCORD_TOKEN` as an environment variable.
4. Deploy.

See `DEPLOYMENT.md` for details.

---

## Security

- Secrets stay in `.env`; `.env.example` contains placeholders only.
- Moderation commands check Discord permissions.
- The dashboard should be protected before public deployment.
- Review `PRIVACY_POLICY.md` and `TERMS_OF_SERVICE.md` before publishing the bot.

---

## License

MIT License. See the repository for details.

---

<details>
<summary><b>🇹🇷 Türkçe</b></summary>

<br />

# RootX / dc-bot

**RootX**, web admin paneli olan çok amaçlı bir Discord moderasyon botudur. Slash komutları, antibot koruması, automod kuralları, log sistemi ve sunucuya özel komutları tek pakette birleştirir.

## Özellikler

- **Moderasyon:** `/ban`, `/kick`, `/purge`, `/userinfo`, `/serverinfo`, `/avatar`, `/ping`, `/help`
- **Koruma:** `/antibot`, `/otokoruma`, `/automod-setup`, `/automod-kurallar`, `/automod-stats`
- **Sunucu yönetimi:** `/setlog`, `/logayarlari`, `/komutekle`, `/komutsil`, `/komutlistesi`
- **Admin paneli:** bot istatistikleri, moderasyon logları, grafikler ve ayarlar

## Kurulum

```bash
pip install -r requirements.txt
cp .env.example .env
# .env içine DISCORD_TOKEN ekle
python main.py
```

Panel: `http://localhost:5000`

## Güvenlik

- `.env`, token ve çerezler commit edilmez.
- Moderasyon komutları Discord izinlerini kontrol eder.
- Panel public açılacaksa mutlaka korunmalıdır.

## Lisans

MIT License.

</details>

---

<div align="center">

**Built by [_rootx_](https://github.com/MARGINALBUTROOT)**  
[GitHub](https://github.com/MARGINALBUTROOT) · [Website](https://www.thisrootx.online/)

</div>
