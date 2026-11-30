# Lands Between Lab

A skill tree for building a small cloud at home: erdtree (router), highlander and haligtree (Proxmox hosts), hester (Raspberry Pi 5) and huang (Jetson Orin Nano).

- **Phase 1: two hosts.** Network, Compute, Storage, Kubernetes, Automation and Platform. Boss: power off one host and keep serving.
- **Phase 2: all four.** Hester, Huang and Region. Boss: lose any one machine and keep serving.
- **Side quests:** Security, Privacy and Upkeep, which earn badges.

Every skill says why it matters, what to do, how to prove it and how to break it. The Frenzied Flame view shows the same skill from an attacker's side.

## Mark progress

Each branch is one file in `data/`. Open it on GitHub, press the pencil icon and edit a skill:

- `"done": true` when you have built it.
- `"attack": { ..., "done": true }` when you have probed it.

Runes, badges, unlocking and every counter are worked out from `needs`. Commit, and the site updates in about a minute.

## Add a skill

Copy a skill in its branch file and change `id`, `title` and `needs`. Ids must be unique across all files. Layout is automatic.

Writing rules:

- One sentence per field, 20 words at most.
- `proof` is a command and what you expect to see.
- `break` is one action and what to watch.
- `aws` only where the match is real; otherwise leave it out.
- `attack.surface` is `high`, `low` or `none`. A `none` skill still says why in `attack.why`.

## Run it locally

The page fetches its data, so serve the folder:

    python3 -m http.server

Then open http://localhost:8000.

## Links

Add `#flame` for the Frenzied Flame view, or a branch such as `#kubernetes` or `#kubernetes-flame`.

## Keep out of this repo

Real IP and MAC addresses, passwords, tokens and keys. Hostnames are fine.
