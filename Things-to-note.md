> **Version:** applies to RCONductor 1.4. Parts marked (new in 1.4) are not in 1.3,
> parts marked (new in 1.1) are not in 1.0.

Notes for running RCONductor.

## Network

Run the panel only in your LAN or behind a VPN. Never publish the RCON port of
a game server; the panel reaches it over the Docker network or the LAN.

## HTTPS

The web port 8080 speaks plain HTTP. For anything beyond a test, put the panel
behind a reverse proxy with HTTPS
([Reverse proxy with Let's Encrypt](Reverse-proxy-with-Lets-Encrypt)) and set
`RCD_PUBLIC_URL` to the `https://` address: only then is the session cookie
marked `Secure`. Browsers also offer the clipboard only over HTTPS; over plain
HTTP the copy buttons select the text and ask for Ctrl+C.

The agent port 8443 never goes through a reverse proxy. It has its own TLS with
keys that panel and agents pin.

## The Docker socket

Access to the Docker socket is equal to root on the host. Only the agent has
it; the panel never does. Run agents only on hosts where that is acceptable.
The agent runs as a non-root user, which limits what a flaw in the agent
process itself can do, not what the socket allows. A socket proxy narrows the
Docker API further
([example](https://github.com/NightDragon1/rconductor/blob/main/docs/user/installation.md#agent-behind-a-socket-proxy)).

## Volumes

All state of the panel lives in three volumes; recreating the container with
the same volumes keeps all data.

| Volume | Holds |
| --- | --- |
| `/data` | the SQLite database `rconductor.db` (users, servers, settings, audit log) and your own game profiles in `profiles/` |
| `/secrets` | `master.key`, which encrypts the RCON credentials, and `panel.key`, which agents pin |
| `/backups` | automatic backups of the database |

The agent keeps its key and pairing in its own `/secrets` volume.

## Back up the master key

Store a copy of `/secrets/master.key` in a safe place, apart from the database
backups. Without it the panel still starts, but all RCON credentials have to be
entered again. Backups never contain the master key, so keep `/secrets` and
`/backups` apart.

Losing `/secrets/panel.key` means pairing all agents again.

## Back up the database

The panel writes a backup to `/backups` every 24 hours and keeps the last 7
(settings `backup.interval` and `backup.keep_auto`), and one before every
database migration, of which it keeps the last 3. Copy `/backups` off the host
regularly.

To restore a backup: stop the panel, remove `/data/rconductor.db-wal` and
`/data/rconductor.db-shm`, copy the backup to `/data/rconductor.db`, and start
the panel.

## Updates

The tag `1` follows all 1.x releases, so `docker compose pull` and
`docker compose up -d` update within the major version. To stay on one version,
use its exact tag such as `1.0`.

- Update the panel first, then the agents.
- On the first start after an update the panel migrates the database by itself
  and writes a backup first. Going back to an older version after a migration
  is not supported; to go back, restore that backup and start the old version.
- (new in 1.4) The update from 1.3 rebuilds the rights once, after the backup, all or
  nothing. Server groups and user groups are replaced by zones: each server admin scope
  becomes server admin of every server of the group; people with the same rights on the
  same servers share a zone, named after the group if one fits, otherwise Zone 1, Zone 2,
  and so on; each moderator and supporter gets one assignment per zone with the combined
  command list; servers nobody works on go to Unassigned. Accounts with neither a server
  admin role nor an assignment start their countdown to deletion at the update; nobody is
  deleted at once. The audit entry `model.migrated` and the log line
  `db.migrate.rights_model_report` list what went and what changed. Check the zones
  afterwards; see [Roles and rights](Roles-and-rights).
- A new major version (such as 2) can be incompatible. Read its release notes
  before you change the tag.

## Panel and agent versions

Panel and agents must have the same major version. If they differ, the panel
refuses the agent with the reason `version`; the hint is in both logs, and the
agent keeps trying until the versions match. RCON and the rest of the panel
keep working in the meantime.

(new in 1.1) Within a major version a panel works with every older agent: the agent
reports what it can do, and the panel hides what it cannot. A newer agent with
an older panel is not supported.

## The emergency admin

On the first start the panel prints the initial password of `admin` once to
its log. It stays readable there as long as the container and its logs exist,
so change it at the first sign-in; the panel asks for that. Lost the password?
Start the panel once with `RCD_EMERGENCY_ADMIN_RESET=true`, take the new
initial password from the log, and remove the variable again.

## Other RCON clients on Minecraft

Minecraft collects the RCON output of all connections in one place. If another
client sends at the same time as the panel, one of them can get the other's
output or an empty answer. Switch off old RCON tools after moving to
RCONductor, and expect single wrong or empty answers while backup containers
or bots send RCON commands.
