# Lands Between Lab

A skill tree for building a small cloud at home on six machines:

| Machine | Hardware | Role |
| --- | --- | --- |
| erdtree | Router | DHCP, first DNS, the way out to the internet. |
| highlander | Proxmox host, 16 GB | Two VMs, including the first k3s server. |
| haligtree | Proxmox host, 16 GB | Two VMs; the host the Phase 1 boss powers off. |
| hester | Raspberry Pi 5, 16 GB, SD card (SSD optional) | ARM worker, Proxmox QDevice, third k3s server, DNS filter, device management server. |
| huang | Jetson Orin Nano, 8 GB shared CPU and GPU | GPU worker for `llm.home.arpa`. |
| NAS | Network storage | NFS shares, S3 buckets and VM backups. |

The bosses count only highlander, haligtree, hester and huang. erdtree and the NAS are single points of failure on purpose: a second router or NAS costs more than this lab is worth. Offsite backups cover the NAS.

Names use `home.arpa`, the domain reserved for home networks, such as `app.home.arpa`.

Size each Proxmox host so it can carry the whole cluster alone. Proxmox needs about 2 GB, so run two VMs of 5 to 6 GB each and keep total memory requests under 9 GB.

- **Phase 1: two hosts.** Network, Compute, Storage, Kubernetes, Automation and Platform. Boss: power off one host and keep serving.
- **Phase 2: all four.** Hester, Huang and Region. Boss: lose any one of the four and keep serving. Finish hester's Wi-Fi experiment before it takes on quorum and DNS.
- **Devices.** Hester plays Apple: a push service like APNs, an MDM server and an ownership directory like Apple Business Manager, all as containers. The devices are VMs on the Proxmox hosts and containers on huang, never the hosts themselves. Boss: Hester Falls, where hester dies mid-rollout and you restore it with no command lost or run twice.
- **Side quests:** Security, Privacy, Upkeep and Watch, which earn badges. Watch adds central logs, an audit trail and alerts on your phone.

In the Golden Order view, every skill says why it matters, what to do, how to prove it and how to break it. The Frenzied Flame view shows the same skill from an attacker's side, and the Age of Stars view shows how you would catch that attack. A skill is fully done once you have built it, probed it with no hole left open, and caught the probe.

## Mark progress

Each branch is one file in `data/`. Open it on GitHub, press the pencil icon and edit a skill:

- `"done": true` when you have built it.
- `"attack": { ..., "done": true, "result": "held" }` when you have probed it and it held.
- `"result": "open"` when the probe found a hole. The skill shows as an open hole and holds back its rune until you fix it, probe again and set `"held"`.
- `"defend": { ..., "done": true, "result": "caught" }` when you ran the probe again and your alert fired.
- `"result": "missed"` when no alert fired. It holds back the skill's Age of Stars rune until you fix the alert, test again and set `"caught"`.

Runes, badges, unlocking and every counter are worked out from `needs`. Commit, and the site updates in about a minute.

In the Frenzied Flame view the map lists what to probe next: open holes first, then skills you have built, highest surface first. A boss can be attacked once every rune it needs is built.

The Age of Stars view opens a skill once you have probed it, since the probe is the test for your alert. Its map lists what to catch next: missed alerts first, then skills you have probed.

## Add a skill

Copy a skill in its branch file and change `id`, `title` and `needs`. Ids must be unique across all files. Layout is automatic.

Writing rules:

- One sentence per field, 20 words at most.
- `proof` is a command and what you expect to see.
- `break` is one action and what to watch.
- `aws` only where the match is real; otherwise leave it out.
- `attack.surface` is `high`, `low` or `none`. A `none` skill still says why in `attack.why`.
- `attack.try` is one action and the safe result you expect, such as "expect it refused".
- Probe from a lab VM by default, since that is where most real breaches start.
- `defend.signal` is where the attack shows up, `defend.alert` is the rule that fires, and `defend.respond` is your first move.
- Every skill with an attack surface gets a `defend` block. Where the probe is a review, the alert covers the attack it guards against.

## Run it locally

The page fetches its data, so serve the folder:

    python3 -m http.server

Then open http://localhost:8000.

## Links

Add `#golden` for the Golden Order view, `#flame` for the Frenzied Flame view or `#stars` for the Age of Stars view, or a branch such as `#kubernetes`, `#kubernetes-flame` or `#kubernetes-stars`. Old `#engineer` links still open Golden Order.

## Keep out of this repo

Real IP and MAC addresses, passwords, tokens and keys. Hostnames are fine.
