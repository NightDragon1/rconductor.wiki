> **Version:** applies to RCONductor 1.0, the released version, and to 1.1
> on `main`. Nothing on this page differs between them.

Panel and agent on one host with the Docker CLI only, no Compose. For the same
setup in one file see [Installation with Docker Compose](Installation-with-Docker-Compose).

Run the panel only in your LAN or behind a VPN. The web port speaks plain HTTP;
for HTTPS see [Reverse proxy with Let's Encrypt](Reverse-proxy-with-Lets-Encrypt).
Never publish the RCON port of a game server.

## 1. Network

Panel and agent share a network, so the agent reaches the panel's agent port
8443 by name and the port stays unpublished:

```sh
docker network create rconductor
```

## 2. Panel

```sh
docker run -d --name rconductor-panel --network rconductor --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges:true \
  --pids-limit 256 --memory 1g \
  -p 8080:8080 \
  -e RCD_AGENT_PUBLIC_ADDR=rconductor-panel:8443 \
  -v rconductor-data:/data -v rconductor-secrets:/secrets -v rconductor-backups:/backups \
  docker.io/nightdragon1/rconductor-panel:1
```

`RCD_AGENT_PUBLIC_ADDR` is the address the agent reaches the panel under; it
goes into every pairing token. The three volumes hold all state, see
[Things to note](Things-to-note).

On the first start the panel prints the initial password of the emergency admin
`admin` once:

```sh
docker logs rconductor-panel 2>&1 | grep password:
```

If it finds nothing yet, wait a few seconds and run it again. Open
`http://<host>:8080`, sign in as `admin` with that password and set a new one.

## 3. Pairing token

In the panel, under **Agents**, choose **Pair an agent**, then **Make token**.
The token is valid once, for 24 hours.

## 4. Agent

```sh
docker run -d --name rconductor-agent --network rconductor --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges:true \
  --pids-limit 256 --memory 1g \
  --group-add "$(stat -c %g /var/run/docker.sock)" \
  -e RCD_PAIRING_TOKEN='rcd1....' \
  -e RCD_AGENT_NAME=game-host-1 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v rconductor-agent-secrets:/secrets \
  docker.io/nightdragon1/rconductor-agent:1
```

The agent runs as a non-root user and reaches the Docker socket through the
socket's group; `--group-add` with `stat -c %g` passes that group. After the
first connection it keeps its pairing in the volume `rconductor-agent-secrets`;
the token is not needed again. Check the connection:

```sh
docker logs rconductor-agent 2>&1 | grep "connected to the panel"
```

## 5. Game servers

Give your game containers the label `rconductor.manage=true`; the agent manages
only those. Under **Servers and groups**, choose **New server**: name, game
profile, host, RCON port and password, and optionally agent and container. A
game server in the network `rconductor` is reached by its container name.

## Updating

Update the panel first, then the agent. The tag `1` follows all 1.x releases:

```sh
docker pull docker.io/nightdragon1/rconductor-panel:1
docker rm -f rconductor-panel
# run the command of step 2 again
docker pull docker.io/nightdragon1/rconductor-agent:1
docker rm -f rconductor-agent
# run the command of step 4 again, with the same token or without
# the line -e RCD_PAIRING_TOKEN
```

The volumes keep all data and the pairing.

## Removing

```sh
docker rm -f rconductor-agent rconductor-panel
docker network rm rconductor
# only if you want to delete all data, keys and backups:
docker volume rm rconductor-data rconductor-secrets rconductor-backups rconductor-agent-secrets
```
