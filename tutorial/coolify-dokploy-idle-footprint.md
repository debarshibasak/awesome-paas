# Measure what Coolify or Dokploy costs on a fresh VPS

What you will build: a clean server running either [Coolify](https://coolify.io/) or [Dokploy](https://github.com/dokploy/dokploy), with a reading of how much RAM, CPU and disk the panel itself uses before you deploy anything. This tells you which VPS size to buy.

## Prerequisites

- A brand new Ubuntu VPS with root access and nothing on ports 80 and 443 (both panels run their own Traefik proxy, so do not use a server that already runs Nginx, Caddy or Apache).
- Docker installed. At least 2 GB of RAM (4 GB is more comfortable).
- Cost: the price of the VPS for the time of the test.

## Steps

1. Record the baseline: `free -m` and `df -h /`.
2. Run the official installer of one panel, from its documentation:
   - Coolify: `curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash`
   - Dokploy: `curl -sSL https://dokploy.com/install.sh | sudo sh`
3. Wait until the dashboard answers, then wait two more minutes so start-up work settles.
4. Read every container: `docker stats --no-stream` (repeat several times and average).
5. Run `free -m` and `df -h /` again and subtract the baseline.

## Verify

You should see about five or six containers for Coolify and about three Swarm services for Dokploy. In one published measurement on identical fresh servers (Coolify 4.7.10, Dokploy 0.31.4, 29 Nov 2026) the panels used 475 MiB and 522 MiB of RAM at idle and added about 600 MB to the system, which is why 2 GB is the floor and 4 GB the comfortable size. The full table, method and logs: https://selfhostlab.org/dokploy-vs-coolify/

## Troubleshooting

- The installer fails on ports 80 or 443: another web server is running. Use a fresh server.
- Dokploy enables Docker Swarm on the host: this is expected, do not run it on a server that already uses Swarm for something else.

## Clean up

Destroy the test server at your provider. Nothing else was created.

Last tested: 29 November 2026. Official documentation: [Coolify](https://coolify.io/docs), [Dokploy](https://docs.dokploy.com).
