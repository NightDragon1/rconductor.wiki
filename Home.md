> **Version:** applies to RCONductor 1.4. Parts marked (new in 1.4) are not in 1.3,
> parts marked (new in 1.1) are not in 1.0.

# RCONductor

RCONductor is a self-hosted web panel for game servers that speak RCON. A team
gets one place to run commands, with exact rights per person: an admin has a
free console, a moderator only the commands of a list, as buttons with fields.
Everything is recorded in an audit log.

It is built for your own LAN or VPN, not for the open internet.

## Panel and agent

| Part | Runs | Does |
| --- | --- | --- |
| Panel | once | web interface, API, rights, RCON connections, audit, database |
| Agent | on each game host, optional | status, metrics and logs of containers; start, stop and restart |

The panel talks RCON to the game servers directly. Without an agent you still
have commands, player lists and server status; what you lose is everything that
needs the container: load, logs, start and stop.

The agent is the only part with access to the Docker socket. It opens no port,
connects out to the panel's agent port 8443, and manages only containers with
the label `rconductor.manage=true`.

## What it can do

- Local users with four roles (RCON admin, server admin, moderator, supporter),
  invitations and an emergency admin.
- Game servers over Source RCON, game profiles with a command catalog, command
  lists per area.
- Console for admins, command page with fields for moderators and supporters,
  history and audit log.
- Host agent for Docker: status, metrics, logs, start, stop and restart of
  labeled containers, paired with pinned keys.
- Web interface in dark and light design, also on a phone.
- Signed images for amd64 and arm64 on Docker Hub and ghcr.io, with SBOM.
- (new in 1.1) Two-factor sign-in with an authenticator app, mail over SMTP for its
  recovery.
- (new in 1.1) Command templates per server and one command to several servers at once.
- (new in 1.1) Game version, ports and volumes on the cards; topology page.
- (new in 1.4) Rights per server: server admins, areas, zones and assignments instead of server and user groups.

The full list per version is in the
[changelog](https://github.com/NightDragon1/rconductor/blob/main/CHANGELOG.md).

## Pages

| Page | For |
| --- | --- |
| [Installation with docker run](Installation-with-docker-run) | panel and agent with the Docker CLI only |
| [Installation with Docker Compose](Installation-with-Docker-Compose) | panel and agent in one Compose file |
| [Reverse proxy with Let's Encrypt](Reverse-proxy-with-Lets-Encrypt) | HTTPS with nginx and a free certificate |
| [Agent on another host](Agent-on-another-host) | game hosts apart from the panel |
| [Things to note](Things-to-note) | backups, keys, updates, versions, HTTPS |
| [Configuration](Configuration) | every environment variable and setting |
| [Supported games](Supported-games) | shipped game profiles with protocol, version, status and sources |
| [Roles and rights](Roles-and-rights) (new in 1.4) | who may do what, per server |
| [Areas and zones](Areas-and-zones) (new in 1.4) | how servers and server admins group, and what happens when admins change |
| [Assignments](Assignments) (new in 1.4) | moderators and supporters in zones, approval, leaving |
| [Invitations](Invitations) (new in 1.4) | links for new and existing accounts |
| [Accounts without assignment](Accounts-without-assignment) (new in 1.4) | countdown to deletion |

## Links

- Source code: https://github.com/NightDragon1/rconductor
- Images: https://hub.docker.com/r/nightdragon1/rconductor-panel and
  https://hub.docker.com/r/nightdragon1/rconductor-agent
- Releases: https://github.com/NightDragon1/rconductor/releases
- Guides for the code on `main`:
  https://github.com/NightDragon1/rconductor/tree/main/docs/user
- License: AGPL-3.0-or-later
