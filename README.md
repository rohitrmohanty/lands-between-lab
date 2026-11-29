# Lands Between Lab

A skill tree for building a small cloud at home: erdtree (router), highlander and haligtree (Proxmox hosts), huang (Jetson) and hester (Raspberry Pi).

Every skill says why it matters, how to prove you did it, and how to break it on purpose. Flip to the Frenzied Flame view to see each skill from an attacker's side.

## Update progress

Each branch lives in its own file under `data/`. To mark something done, open the file on GitHub, press the pencil icon, and change a node:

- `"done": true` means you built it.
- `"hackerDone": true` means you probed it in the Frenzied Flame view.

Locked and available states, and every progress counter, are worked out from the `requires` lists. Commit, and the site updates in about a minute.

## Add or change a node

Copy an existing node in the branch file and change its `id`, `title`, `lane` (0 to 2) and `requires`. Ids must be unique across all branches. If a node has nothing to attack, give its `hacker` block `"surface": "none"` and say why in `why`.

## Run it locally

The page loads its data with `fetch`, so serve the folder instead of opening the file directly:

    python3 -m http.server

Then open http://localhost:8000.

## Links

Add `#flame` to open the Frenzied Flame view, or a branch name such as `#kubernetes` or `#kubernetes-flame`.

## Keep out of this repo

Real IP addresses, MAC addresses, passwords, tokens and keys. Hostnames are fine.
