# Koffan

Koffan is hosted at [`koffan.apps.dbren.uk`](https://koffan.apps.dbren.uk).
Pangolin routes requests through its site connector on `pi01` to Koffan at
`127.0.0.1:8081`. The container listens on port `8080`; the host binding is
restricted to loopback.

Koffan authentication is disabled with `DISABLE_AUTH=true`. Access is
controlled by Pangolin's shared `uk-only` policy, which requires SSO for the
`Member` role and denies requests from outside the UK. Pangolin geo-blocking
requires its GeoIP database to be enabled.

The Compose project is managed under `/opt/compose/koffan`. Its database is
stored on the host at `/opt/compose/koffan/data/shopping.db`, bind-mounted to
`/data/shopping.db` inside the container.

The [`koffan_playbook.yml`](../koffan_playbook.yml) deploys Koffan. The
[`pangolin_site_playbook.yml`](../pangolin_site_playbook.yml) configures the
public resource blueprint. The public DNS record for
`koffan.apps.dbren.uk` must resolve to the Pangolin server.

Deploy Koffan from the repository root:

```shell
uv run ansible-playbook koffan_playbook.yml
```
