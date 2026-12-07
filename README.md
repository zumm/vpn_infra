# About
This repository contains the infrastructure for my personal VPN setup.

It is intended to be used with VLESS + Reality + Vision (self-stealing) tunnel and supports separate IP addresses for ingress and egress traffic.

# Installation
## Define environment variable
Create `3x-ui/.env` using `3x-ui/.env.example` as a template.

`$HOSTNAME` is the domain name pointing to your server. Some environments provide this variable by default, so it can be omitted.

`$OUTBOUND_IP` iis the server's IP address that should be used for outbound connections. *This variable must be set even if your server has only one IP address.*

## Configure the panel
Since 3x-ui does not support unattended installation, it must be configured manually.

Uncomment the `2053` port mapping in `3x-ui/compose.yml`, then configure the following settings through that port:
- Reality tunnel with self-stealing from `traefik:443`
- Panel URI path: `/3x-ui/`
- Subscription URI path: `/3x-ui-sub/` (and the corresponding Reverse Proxy URI)

Once done, do not forget to comment out port mapping again.

# Caveats
Newer versions of xray-core require a TLS fingerprint to support ML-KEM. This may cause compatibility issues with older clients.

If you experience this issue, pin the xray-core version to *v26.6.27* in the 3x-ui panel.

