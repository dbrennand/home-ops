# :material-lan: Home and Cloud Network Architecture

This diagram shows the home network, its NextDNS and Tailscale integrations,
and the Hetzner Cloud VPS intended to host Pangolin.

```mermaid
flowchart LR
    remote["Remote device"] -->|Encrypted tunnel| tailscale["Tailscale tailnet"]
    remote -->|HTTPS resource| pangolin

    subgraph cloud["Hetzner Cloud"]
        vps["ubuntu01.hetzner.dbren.uk<br/>Ubuntu 26.04"]
        pangolin["Pangolin<br/>remote access gateway"]
        vps --- pangolin
    end

    subgraph home["Home network · 192.168.0.0/24"]
        router["Home router<br/>192.168.0.1"]
        pi01["pi01.net.dbren.uk<br/>192.168.0.2"]
        pi02["pi02.net.dbren.uk<br/>192.168.0.3"]
        site["Pangolin site connector<br/>managed on pi01"]
        stirling["Stirling PDF<br/>127.0.0.1:8080"]
        koffan["Koffan<br/>127.0.0.1:8081"]
        vikunja["Vikunja<br/>127.0.0.1:3456"]

        router --- pi01
        router --- pi02
        pi01 --> site
        site --> stirling
        site --> koffan
        site --> vikunja
    end

    pi01 -->|DNS queries| nextdns["NextDNS<br/>45.90.28.138<br/>45.90.30.138"]
    pi02 -->|DNS queries| nextdns
    nextdns --> internet["Internet"]

    tailscale -->|Remote access| pi01
    tailscale -->|Remote access| pi02
    pangolin -.->|Encrypted site tunnel| site
```

See the [DNS documentation](dns.md) for details about NextDNS and its rewrite
records. [Tailscale](tailscale.md) provides encrypted remote access to the
Raspberry Pi devices from outside the home network.

The [Hetzner VPS](hetzner-vps.md) is the intended public host for
[Pangolin](pangolin.md), which provides access to selected services on remote
networks. The dotted connection shows the site tunnel managed by this
repository. The `stirling.apps.dbren.uk`, `koffan.apps.dbren.uk`, and
`tasks.apps.dbren.uk` public resources route to their applications on `pi01`.
