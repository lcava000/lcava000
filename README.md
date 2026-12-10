<img src="./assets/header.svg" width="100%" alt="Ciao, I'm Lorenzo. I build SaaS and the cloud it runs on. Founder and CTO at Nextt, next to a postcard that says Saluti dalla Sicilia, with Etna puffing clouds as the region eu-etna-1." />

<img src="./assets/stats.svg" width="100%" alt="2 AWS certifications · 2 SaaS products, built and run · +45 businesses on our software · one Docker stack per customer." />

<p align="center">
  🌐 <a href="https://nextt.it"><b>nextt.it</b></a> &nbsp;·&nbsp;
  📅 <a href="https://calendix.it"><b>calendix.it</b></a> &nbsp;·&nbsp;
  💼 <a href="https://www.linkedin.com/in/lorenzo-cavallaro-neo/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  📍 Italy &nbsp;·&nbsp;
  🗣️ Italian · English
</p>

## 👋 About me

I'm the founder and CTO of **[Nextt](https://nextt.it)**, an Italian software studio that builds vertical SaaS.
I like owning the whole path a request travels: the product decision, the code, the database schema, and the infrastructure underneath.
That covers Cloudflare DNS, the Docker fleet on Hetzner and the Proxmox server that keeps the backups.

```yaml
lorenzo:
  role: Founder & CTO @ Nextt
  ships:
    - Calendix   # booking & management SaaS, live in production
    - Adempix    # accounting firms <-> their clients, adempix.it
  runs_on: [Cloudflare, Hetzner, Docker, Proxmox, Tailscale]
  certified: [AWS Solutions Architect – Associate, AWS Cloud Practitioner]
  favourite_problem: "multi-tenant isolation that fails closed"
  side_quests: [ESP32 & NFC hardware, home lab, game dev in Unity]
  deploys_on_friday: false
```

## 🚀 What I'm building at Nextt

<a href="https://calendix.it"><img src="./assets/calendix.svg" width="100%" alt="Calendix: the agenda that answers for you." /></a>

<a href="https://adempix.it"><img src="./assets/adempix.svg" width="100%" alt="Adempix: one workspace for the accountant and the client, shown with a compliance checklist." /></a>

## ☁️ Cloud & infrastructure

<p align="center">
  <a href="https://www.credly.com/badges/17f581f9-cb8d-411f-8e38-a8eeb997ba8a"><img src="https://images.credly.com/size/340x340/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="16%" alt="Official AWS Certified Solutions Architect – Associate badge" /><img src="./assets/cert-saa.svg" width="31%" alt="AWS Certified Solutions Architect – Associate. April 2025, valid until April 2028. Verify on Credly." /></a>
  &nbsp;
  <a href="https://www.credly.com/badges/1de36c43-77f6-46e9-921d-4a82441d3fee"><img src="https://images.credly.com/size/340x340/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" width="16%" alt="Official AWS Certified Cloud Practitioner badge" /><img src="./assets/cert-ccp.svg" width="31%" alt="AWS Certified Cloud Practitioner. March 2025, valid until March 2028. Verify on Credly." /></a>
</p>

<img src="./assets/cloud.svg" width="100%" alt="How the Nextt fleet runs: one codebase, one stack per customer. Cloudflare in front, an nginx origin on Hetzner, one isolated Docker stack per customer, shared WhatsApp, SMS, AI and payment services, releases via ghcr.io and backups over Tailscale to Proxmox and RustFS." />

<br>

| Area | What I run day to day |
|---|---|
| **Edge** | Cloudflare DNS and proxy, a wildcard subdomain per tenant on `*.nextt.it`, TLS, cache rules |
| **Compute** | Hetzner origin, one Docker Compose stack per customer, PM2 and systemd for long-running services |
| **Delivery** | Versioned images on ghcr.io, scripted releases, rolled out tenant by tenant |
| **Data** | MySQL / MariaDB, Redis, Qdrant for vectors, S3-compatible object storage |
| **Network & security** | Tailscale mesh for private access, VLAN segmentation, firewalls, defense in depth |
| **Backup & DR** | Per-tenant dumps, Duplicati, Plakar, Proxmox with RustFS and a USB replica |
| **Messaging** | WhatsApp and SMS for bookings and reminders, Meta WhatsApp Cloud API |

## 🧰 Stack

<img src="./assets/stack.svg" width="100%" alt="Tech stack across cloud and infra, backend and data, frontend and mobile, AI and integrations." />

## 🔓 Open source

| Repository | What it does |
|---|---|
| [**tailscale-duplicati**](https://github.com/lcava000/tailscale-duplicati) | One-command installer for a Duplicati backup server that is reachable only through your Tailscale network. amd64 · arm64 · armhf. |
| [**AWS-CLF-002 simulator**](https://github.com/lcava000/AWS-CLF-002-Cloud-Practitioner-Simulator) | Practice simulator for the AWS Certified Cloud Practitioner exam: timed mocks and explained answers. |
| [**state-space-control-toolbox**](https://github.com/lcava000/state-space-control-toolbox) | MATLAB toolbox for state-space control: stability, controllability, Kalman and Ackermann design. |

<br>

<a href="https://nextt.it"><img src="./assets/footer.svg" width="100%" alt="Got a SaaS idea or an infrastructure to tame? Get in touch at nextt.it" /></a>

<p align="center"><sub>Every graphic here is a hand-made, animated SVG in the calendix.it design language, with no third-party widgets. Up top, Etna has been running the island's oldest cloud region for about 500,000 years.<br>Emoji artwork by <a href="https://github.com/jdecked/twemoji">Twemoji</a>, licensed CC-BY 4.0.</sub></p>
