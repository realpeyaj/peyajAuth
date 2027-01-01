<div align="center">
  <img src="https://raw.githubusercontent.com/realpeyaj/peyajAuth/main/assets/logo.png" alt="peyajAuth" width="72" />
  <br /><br />
  <a href="https://github.com/realpeyaj/peyajAuth"><img src="https://tr7zw.github.io/uikit/social_buttons_icon/Github-Button-64.png" alt="GitHub" width="44" /></a>
  &nbsp;
  <a href="https://discord.gg/hZAaKgrHAW"><img src="https://tr7zw.github.io/uikit/social_buttons_icon/Discord-Button-64.png" alt="Discord" width="44" /></a>
  &nbsp;
  <a href="https://modrinth.com/plugin/peyajauth"><img src="https://tr7zw.github.io/uikit/social_buttons_icon/Modrinth-Button-64.png" alt="Modrinth" width="44" /></a>
  <br /><br />
  <p><strong>peyajAuth</strong> is a lightweight, secure authentication plugin for Minecraft servers and Velocity networks.</p>
</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Hybrid Auto-Login</strong><br />
      Verified Java (<code>1.21–26.4.1</code>) and Floodgate Bedrock players join straight in with no passwords or limbo.
    </td>
    <td width="50%" valign="top">
      <strong>Embedded Velocity Limbo</strong><br />
      Built-in NanoLimbo isolates cracked logins on proxies with no extra server to host.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Account Security</strong><br />
      Argon2id / BCrypt hashing, TOTP 2FA, email recovery, <code>/setpassword</code>, and two-step <code>/unregister</code>.
    </td>
    <td width="50%" valign="top">
      <strong>Native Dialog UI</strong><br />
      In-game <code>1.21.6+</code> modal login and registration screens with chat fallback for older clients.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Storage &amp; Sync</strong><br />
      SQLite or MySQL/MariaDB, AuthMe importer, and automatic offline/online playerdata, EssentialsX &amp; LuckPerms sync.
    </td>
    <td width="50%" valign="top">
      <strong>Moderation &amp; Hooks</strong><br />
      Captchas, brute-force lockouts, live <code>/auth whitelist</code>, Admin GUI, Discord webhooks, PlaceholderAPI, and Java API.
    </td>
  </tr>
</table>

<details>
<summary><strong>Quick Setup (Paper / Folia &amp; Velocity)</strong></summary>

<br />

**Paper / Folia / Canvas**
1. Place `peyajAuth-Paper.jar` in your `plugins/` folder.
2. Set `online-mode=false` in `server.properties` (peyajAuth handles Mojang verification natively).
3. Restart and run `/auth status`.

**Velocity Proxy**
1. Place `peyajAuth-Velocity.jar` in your proxy's `plugins/` folder.
2. Set `online-mode = false` in `velocity.toml`.
3. Restart — verified Premium and Bedrock players go straight to your lobby, and cracked players authenticate in the built-in NanoLimbo void automatically.

*SQLite works out of the box with zero setup. Switch `database.yml` to `mysql` or `mariadb` for multi-server networks.*

</details>

<details>
<summary><strong>Commands</strong></summary>

<br />

| Command | Description | Access |
| :--- | :--- | :--- |
| `/register <password> <confirm>` | Register an offline account (`/reg`) | Player |
| `/login <password>` | Log into your account (`/l`) | Player |
| `/logout` | End your active session | Player |
| `/setpassword <password> <confirm>` | Set a password (works for Premium/Bedrock web portals too) | Player |
| `/changepassword <old> <new>` | Change your password (`/cp`, `/passwd`) | Player |
| `/unregister [confirm <pass\|2fa>\|cancel]` | Two-step account deletion | Player |
| `/2fa <setup\|confirm\|verify\|disable>` | Manage Google Authenticator / TOTP 2FA | Player |
| `/email <show\|add\|change\|remove\|confirm>` | Manage recovery email | Player |
| `/auth status` | Check database, Mojang API, and active hooks | Admin |
| `/auth whitelist <add\|remove> <player> [online\|offline]` | Manage `whitelist.json` with online/offline UUIDs live | Admin |
| `/auth <force\|logout\|unregister\|changepassword> <player>` | Manage player sessions and passwords | Admin |
| `/auth <premium\|cracked\|info\|alts\|history> <player>` | Inspect and switch account auth modes | Admin |
| `/auth <gui\|setspawn\|spawn\|backup\|import\|reload>` | Admin GUI, spawn, backups, AuthMe import, reload | Admin |

</details>

<br />

<p align="center">
  <a href="https://github.com/realpeyaj/peyajAuth/wiki"><img src="https://img.shields.io/badge/Wiki-Documentation-42a956?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=141816" alt="Wiki" /></a>
  &nbsp;
  <a href="https://bstats.org/plugin/bukkit/peyajAuth/32544"><img src="https://img.shields.io/bstats/servers/32544?style=for-the-badge&label=Paper&color=42a956&labelColor=141816" alt="bStats Paper" /></a>
  &nbsp;
  <a href="https://bstats.org/plugin/velocity/peyajAuth/34033"><img src="https://img.shields.io/bstats/servers/34033?style=for-the-badge&label=Velocity&color=42a956&labelColor=141816" alt="bStats Velocity" /></a>
</p>
