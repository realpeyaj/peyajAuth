<div align="center">

<img src="https://raw.githubusercontent.com/realpeyaj/peyajAuth/main/assets/logo.png" alt="peyajAuth" width="76" />

# peyajAuth

**Hybrid Minecraft authentication for Paper, Folia, and Velocity.**<br />
Zero-friction auto-login for verified accounts. Memory-hard password security for everyone else.

<p>
  <a href="https://modrinth.com/plugin/peyajauth"><img src="https://img.shields.io/modrinth/v/peyajauth?style=flat-square&label=Modrinth&color=42a956&labelColor=141816" alt="Modrinth Version" /></a>
  <img src="https://img.shields.io/badge/Minecraft-1.21%E2%80%9326.4.1-42a956?style=flat-square&labelColor=141816" alt="Minecraft Versions" />
  <img src="https://img.shields.io/badge/Platform-Paper%20%7C%20Folia%20%7C%20Velocity-2b332e?style=flat-square&labelColor=141816" alt="Platforms" />
  <img src="https://img.shields.io/badge/Java-21%2B-2b332e?style=flat-square&labelColor=141816" alt="Java 21+" />
  <a href="https://bstats.org/plugin/bukkit/peyajAuth/32544"><img src="https://img.shields.io/bstats/servers/32544?style=flat-square&label=Paper&color=42a956&labelColor=141816" alt="bStats Paper" /></a>
  <a href="https://bstats.org/plugin/velocity/peyajAuth/34033"><img src="https://img.shields.io/bstats/servers/34033?style=flat-square&label=Velocity&color=42a956&labelColor=141816" alt="bStats Velocity" /></a>
</p>

<p>
  <a href="https://modrinth.com/plugin/peyajauth">Modrinth</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/realpeyaj/peyajAuth/wiki">Documentation</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/realpeyaj/peyajAuth/issues">Issues</a>
</p>

</div>

---

> [!IMPORTANT]
> Set `online-mode=false` in `server.properties` (or `velocity.toml`). peyajAuth verifies official Mojang sessions natively while protecting offline/cracked accounts with passwords.

---

### How Connections Route

| Account Type | Verification | Flow |
| :--- | :--- | :--- |
| **Premium Java** | Mojang Netty handshake (`1.21`–`26.4.1`, X25519 + RSA) | Auto-login on join, no password or limbo |
| **Bedrock (Floodgate)** | Floodgate / Geyser UUID detection | Auto-login bypass when enabled, no limbo |
| **Cracked / Offline** | Argon2id / BCrypt + optional 2FA & captcha | Restricted at spawn (or isolated in Velocity's embedded NanoLimbo) until verified |

---

### Core Capabilities

| Area | Included |
| :--- | :--- |
| **Authentication** | Premium auto-login, Floodgate bypass, Argon2id/BCrypt hashing, `/setpassword` for web portals, two-step `/unregister` |
| **Account Protection** | TOTP 2FA (Google Authenticator / Authy with QR maps & trusted IPs), SMTP email recovery, anti-bot captcha, brute-force lockouts |
| **Platform & UX** | Native 1.21.6+ Dialog UI (with chat fallback), embedded Velocity NanoLimbo void, Folia/Canvas region-safe scheduling, ViaVersion & ViaBackwards support |
| **Storage & Migration** | SQLite (zero setup) or MySQL/MariaDB (HikariCP), automated backups, AuthMe importer (`/auth import`), automatic offline/online playerdata, EssentialsX & LuckPerms sync |
| **Admin & Ecosystem** | In-game Admin GUI, hybrid `/auth whitelist`, alt & history lookup, force logout, Discord webhooks, PlaceholderAPI, Developer API |

---

### Quick Setup

**Paper / Folia / Canvas**
1. Drop `peyajAuth-Paper.jar` into `plugins/`.
2. Set `online-mode=false` in `server.properties`.
3. Restart and run `/auth status`.

**Velocity Proxy**
1. Drop `peyajAuth-Velocity.jar` into your proxy's `plugins/` folder.
2. Set `online-mode=false` in `velocity.toml`.
3. Restart — the embedded void limbo starts automatically with no extra server required.

---

### Commands

| Command | Description | Access |
| :--- | :--- | :--- |
| `/register <password> <confirm>` | Register an offline account | Player |
| `/login <password>` | Log into an account | Player |
| `/setpassword <password> <confirm>` | Set a password (works for Premium/Bedrock web login too) | Player |
| `/changepassword <old> <new>` | Change account password | Player |
| `/unregister [confirm <pass\|2fa>\|cancel]` | Two-step account deletion | Player |
| `/2fa <setup\|confirm\|disable>` | Manage TOTP two-factor authentication | Player |
| `/email <add\|confirm>` | Manage recovery email | Player |
| `/auth status` | Check database, Mojang API, and hook status | Admin |
| `/auth whitelist <add\|remove> <player> [online\|offline]` | Manage `whitelist.json` with online/offline UUIDs live | Admin |
| `/auth <force\|logout\|unregister\|changepassword> <player>` | Manage player sessions and accounts | Admin |
| `/auth <premium\|cracked\|info\|alts\|history> <player>` | Inspect and switch account modes | Admin |
| `/auth <gui\|reload\|backup\|import>` | Admin GUI, config reload, DB backup, AuthMe import | Admin |

Full configuration reference and developer API documentation live on the [Wiki](https://github.com/realpeyaj/peyajAuth/wiki).

---

### Hosting Partner

Looking for Philippine Minecraft hosting? Visit [mcziehost.fun](https://mcziehost.fun).

[![mcziehost](https://i.imgur.com/D5vYv0R.jpeg)](https://mcziehost.fun)

---

<div align="center">
  <sub>Built by <strong>peyaj</strong> &middot; All Rights Reserved (<a href="LICENSE">EULA</a>)</sub>
</div>
