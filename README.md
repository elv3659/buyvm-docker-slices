# buyvm docker: Can You Actually Run Docker on a BuyVM Slice, How Much RAM Do You Need, and What Does DDoS Protection Cost?

Yes, Docker runs on every BuyVM KVM Slice. The official wiki FAQ answers it in one line: "Does Docker work on KVM Slices? Yes! Docker does work on all KVM Slices." What you don't get is Docker pre-installed. You reinstall Ubuntu 22.04 from the Stallion panel, run four commands, and you have a working engine.

The money part changed recently. BuyVM announced a price adjustment in October 2026, the first in the company's history, citing facility and bandwidth cost increases of more than 15%. New orders now start at **$3/mo** for the 512MB slice rather than the $2 that most reviews still quote, and the 2GB tier is **$10/mo**. If you're running a compose file with a database next to your app, that 2GB slice is where most people land.

Below: which slice fits which workload, how much RAM containers actually consume, the GRE tunnel a container needs before it can sit behind DDoS filtering, the storage add-on worth knowing about, and the cases where BuyVM is the wrong buy.

> **Quick pick:** a single lightweight container with no database → Slice 512 at $3/mo. A compose stack with Postgres, Redis or Grafana → Slice 2048 at $10/mo (Slice 1024 at $5 works if you cap container memory). A public game server or anything that needs filtering → add a DDoS Protected IP at $3/mo per IP, and read the GRE section before ordering.
>
> 👉 [Check current Slice pricing and stock](https://my.frantech.ca/aff.php?aff=7343)

## Every BuyVM slice, with the prices that apply now

All slices are full KVM virtual machines on AMD Ryzen hardware with NVMe storage, one IPv4 address, a /48 IPv6 block and an unmetered 1Gbps port.

| Slice | RAM | CPU | NVMe | Price/mo | Order |
| --- | --- | --- | --- | --- | --- |
| 512 | 512MB | 1 core, fair share | 10GB | $3.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 1024 | 1GB | 1 core, fair share | 20GB | $5.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 2048 | 2GB | 1 core, fair share | 40GB | $10.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 4096 | 4GB | 1 **dedicated** core | 80GB | $20.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 8GB | 8GB | 2 dedicated cores | 160GB | $38.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 12GB | 12GB | 3 dedicated cores | 240GB | $56.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 16GB | 16GB | 4 dedicated cores | 320GB | $75.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 20GB | 20GB | 5 dedicated cores | not listed | $95.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 24GB | 24GB | 6 dedicated cores | not listed | $115.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 28GB | 28GB | 7 dedicated cores | not listed | $130.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| 32GB | 32GB | 8 dedicated cores | not listed | $145.00 | [ Order](https://my.frantech.ca/aff.php?aff=7343) |

Three things the table doesn't show. The CPU split starts at Slice 4096, where "fair share" turns into a dedicated core; below that you're sharing. BuyVM deliberately limits overselling, which is why popular plans at popular locations go out of stock, Las Vegas most often. And existing customers renewing after the adjustment were moved to lower revised rates ($2.50, $4.50, $8.50 and $17 for the first four tiers) than new buyers pay, so the numbers above are what a fresh order costs. The 20/24/28GB tiers appear in the price notice with RAM and core counts only; disk sizes aren't published there, so confirm on the order page.

## Installing Docker on a BuyVM slice takes about five minutes

Docker is not in the OS templates, and BuyVM's own documentation is upfront about it: "We will need to setup Docker manually because there isn't a pre-setup Docker but it's really no trouble at all to setup." This is the step most "BuyVM + Docker" write-ups skip past.

In Stallion, the control panel BuyVM built in-house, open the server, hit **Reinstall**, pick **Ubuntu 22.04 LTS**, set a root password you actually save, tick the wipe confirmation, and let it run. Then over SSH:


sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable docker
sudo systemctl start docker


Confirm with `docker --version` and `docker compose version`. The second one matters. Compose v2 is invoked as `docker compose`, and a stack written for the old `docker-compose` binary will throw a "command not found" that costs twenty minutes of confused searching. Published TeslaMate-on-BuyVM guides list "Docker Compose mismatches" as one of the two most common failures, next to running out of RAM.

Then close the ports you opened. A container publishing 4000 or 3000 to the world is a container someone will find. Put Traefik, Caddy or Nginx in front with HTTPS and basic auth, or skip public ports entirely with a VPN or Cloudflare Tunnel. Keep `.env` files and volumes off any public path, since those hold API tokens and database passwords.

Backups of a containerised database are a one-liner, for example `docker exec -t teslamate-db pg_dump -U $DATABASE_USER $DATABASE_NAME`, and upgrades are `docker compose pull` followed by `docker compose up -d`.

👉 [Pick a slice and reinstall Ubuntu 22.04 from Stallion](https://my.frantech.ca/aff.php?aff=7343)

## How much RAM do containers actually need?

The honest answer is that the only published measurement for Docker on a BuyVM slice contradicts itself, and both halves are worth knowing.

The author of the TeslaMate guide ran a full stack (app, Postgres, Grafana) on the **512MB** slice and wrote: "I have used more memory before for hosting TeslaMate but found 512MB has been plenty adequate for running TeslaMate for one Model 3 and access for myself only." The same guide's troubleshooting section says to monitor with `htop` and "upgrade to 2 GB if needed", and its conclusion recommends 2GB as the reliable, future-proof choice.

Both statements come from one person's single-car, single-user deployment. Read together, they describe a range rather than a guarantee. Working rules that match that range:

- **One container, no database, low traffic** (a bot, a small API, a monitoring agent): 512MB is workable, but set a memory limit on the container so the kernel doesn't have to pick a victim.
- **Compose stack with Postgres, Redis or Grafana**: start at 1GB, plan on 2GB. The database cache alone will eat a third of a gigabyte once it warms up.
- **Anything with a JVM, Elasticsearch, or more than a couple of concurrent users**: 4GB, and once you're at 4GB you also get a dedicated core instead of fair share.

BuyVM sells full KVM, not OpenVZ containers, so the RAM you pay for is the RAM the kernel sees and a noisy neighbour can't take it from under you. That helps at 512MB more than at 8GB.

## Docker plus DDoS protection: the GRE tunnel and the $3 IP

This is the part almost nobody mentions before you buy, and it's the one that decides whether BuyVM works for a game server.

BuyVM's DDoS filtering is in-house, runs on their own equipment, and is rated at 500+ Gbps across Layer 4 to Layer 7. A container cannot simply be handed a filtered IP. The official path is a documented GRE tunnel setup for Pterodactyl and Docker workloads, and it requires you to buy a **DDoS Protected IP at $3.00/mo**. Without that add-on there is no tunnel to configure.

Two consequences come straight from the official documentation:

- "Once this is enabled you will no longer be able to directly connect to your backend server! You must connect through your DDOS protected IP." Your old address stops being a way in, which breaks saved SSH configs, monitoring checks and anything else pointed at it.
- The tunnel scripts are self-service. The wiki says not to ask for help with them "unless you're an active customer", with a blunt warning about the community chat. BuyVM is unmanaged hosting, and this is where that shows.

There's a lighter option for HTTP services specifically. If what you're exposing is a web app rather than a game protocol, a Cloudflare Tunnel or a WireGuard VPN gives you a public entry point without moving the container onto a protected IP or paying the $3. For Minecraft, Pterodactyl eggs and other raw-TCP workloads, the GRE tunnel is the supported route.

👉 [Add a DDoS Protected IP when you order](https://my.frantech.ca/aff.php?aff=7343)

## Block Storage Slabs: cheaper than growing the slice

Container images are small; the data they write is not. A Postgres volume, a media library or a backup target will fill an 80GB disk long before you need more CPU.

BuyVM's Block Storage Slabs are separate NVMe-cached volumes connected over InfiniBand RDMA, priced at **$1.25/mo for 256GB, $2.50 for 512GB, $5 for 1TB, $10 for 2TB, $20 for 4TB and $50 for 10TB**. They attach to a VPS like an external drive, and you can detach a slab from one server and reattach it to another in the same datacenter without downtime or a reboot. Moving a database volume between a staging slice and a production slice becomes a two-click operation rather than an rsync.

Worth being clear about what this is not. The slab mounts at the OS level, so pointing a Docker volume at it is something you configure yourself in the compose file or with a bind mount. It is not automatic, and it is not unlimited. Treat it as a way to keep data separate from the slice you might rebuild, which is exactly the situation you're in every time you reinstall the OS to change distributions.

## What 4GB actually costs elsewhere

Since the price adjustment, the 4GB comparison needs redoing. BuyVM's Slice 4096 is now **$20/mo** for 4GB, one dedicated core and an unmetered 1Gbps port.

| Provider | RAM | CPU | Bandwidth | Price/mo |
| --- | --- | --- | --- | --- |
| BuyVM Slice 4096 | 4GB | 1 dedicated core | Unmetered 1Gbps | $20.00 |
| Linode / Akamai | 4GB | 2 cores | 4TB | ~$20.00 |
| DigitalOcean | 4GB | 2 cores | 4TB | ~$40.00 |
| Vultr | 4GB | 4 cores | 4TB | ~$40.00 |
| AWS EC2 t3.medium | 4GB | 2 vCPU | Metered, extra | ~$37+ |

At $15 this was a walkover. At $20 the sticker price matches Linode, so the argument moves to what's inside the price. A 4TB monthly transfer cap is roughly 12 Mbps of sustained throughput; a container pulling images, syncing backups or serving media will notice the difference. DDoS filtering is included in the sense that the network filters by default, but actual protected IPs are $3/mo per IP, against roughly $10/mo for DigitalOcean's protection with a 10 Gbps ceiling. If your workload is bandwidth-heavy or needs filtered IPs on a budget, the gap survives the price rise. If you need four cores and 4TB is plenty, Vultr is cheaper per core.

## Who should not buy a BuyVM slice for Docker

BuyVM is unmanaged, self-service hosting with a small team behind it, and several things follow from that.

**Stock is not guaranteed.** Popular plans at popular locations sell out, Las Vegas first. If a plan shows zero available, New York and Miami run the same hardware at the same prices.

**Block storage has had reliability complaints.** Reviews mention occasional issues with slabs that some users found frustrating. Keep anything irreplaceable on a second copy somewhere else.

**Support is inconsistent.** Ticket experiences vary between fast and slow. The community Discord often answers faster than a formal ticket, which tells you something about where the team's attention goes. On Trustpilot the service sits around **3.9–4.0 out of 5 from nearly 920 reviews**, with long-term customers citing pricing that held steady for years and support that responds faster than expected. That pricing point is now history: October 2026 was the first increase, and it was framed as catching up with facility costs.

**There is no managed layer.** If you want someone to debug your compose file, this is the wrong provider. If you want a KVM box with root access, an unmetered port and a $3 filtered IP, it's a reasonable fit.

## FAQ

**Is Docker pre-installed on BuyVM slices?**
No. You reinstall Ubuntu 22.04 (or another template) from Stallion and install Docker yourself with `apt install docker.io docker-compose-plugin`. Roughly five minutes of work.

**Can I run docker compose on the 512MB slice?**
For a single small container, yes, and there's a documented case of a full TeslaMate stack running there. Add a database and concurrent users and you'll be swapping. Use Slice 1024 at minimum, Slice 2048 if you want headroom.

**How do I put a Docker container behind DDoS protection?**
Buy a DDoS Protected IP at $3/mo, run BuyVM's GRE tunnel scripts on both the protected side and the VPS, and accept that the backend IP stops accepting direct connections. HTTP-only services can avoid this with Cloudflare Tunnel.

**Snapshots or backups?**
Five snapshots per location are free and manual, which makes them useful before a `docker compose pull` that might break something. Automated nightly backups cost 10% of the base plan per month, with a $0.50 floor on the small slices, and retain 7 days.

**How long until the server is online?**
One to three hours during business hours. New accounts can take up to 24 hours, and weekend orders are activated on Monday.

## Which slice to order

One container, no database, no public traffic → **Slice 512, $3/mo**. It will run, and a memory limit on the container keeps it honest.

A compose file with Postgres or Redis in it → **Slice 2048, $10/mo**. This is the tier where a Docker stack stops being a science experiment. Slice 1024 at $5 is the compromise if you're disciplined about memory.

A public game server, or anything that needs a filtered IP → whatever RAM the workload needs, plus **$3/mo for a DDoS Protected IP**. Budget the GRE tunnel setup time as part of the project.

Two things to settle before you pay. Your account details have to match your payment details or the order can be cancelled outright. And weekend orders wait until Monday, so a Friday night purchase is not a Friday night server.

👉 [Compare the slices and place your order](https://my.frantech.ca/aff.php?aff=7343)
