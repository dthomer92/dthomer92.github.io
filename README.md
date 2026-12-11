# Portfolio site (Jekyll + GitHub Pages)

Free hosting, no build tools needed — GitHub builds the site every time you push.

## 1. Put it on GitHub
1. Create a **public** repo (e.g. `portfolio`) on GitHub.
2. Upload these files (or `git init && git add . && git commit -m "init" && git push`).
3. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `/ (root)` → Save.
4. In ~1 minute it's live at `https://USERNAME.github.io/portfolio/`.
   - While testing on that URL, set `url: "https://USERNAME.github.io"` and `baseurl: "/portfolio"` in `_config.yml`.

## 2. Point crabro.net at it (optional, do it once you have 2–3 write-ups)
1. Settings → Pages → Custom domain → `crabro.net` → Save (this creates a `CNAME` file).
2. At your DNS provider add four **A** records for `@`:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   and a **CNAME** `www` → `USERNAME.github.io`.
   Leave your Fastmail **MX** records alone — email keeps working.
3. Set `url: "https://crabro.net"` and `baseurl: ""`, then tick **Enforce HTTPS**.

## 3. Add a write-up
1. Copy a file from `_templates/` into `_posts/` named `YYYY-MM-DD-short-name.md`.
2. Fill it in. Images go in `assets/img/`, referenced as `/assets/img/file.png`.
3. Commit + push. It appears on /writeups/ automatically.

## 4. Add a project
1. Create `_projects/<project-name>.md` with front matter:
   ```yaml
   ---
   title: 3-Node Proxmox HA Cluster
   category: homelab        # homelab | networking | ctf | tryhackme
   blurb: One or two sentences about it.
   stack: [Proxmox VE, Linux]
   order: 1                 # position on the home page
   ---
   ```
   It gets a card on the home page and its own page at `/projects/<project-name>/`.
2. To add a write-up to the project, put `project: <project-name>` in the post's
   front matter. Its parts are listed on the project page in date order (Part 1, 2, 3…),
   with previous/next links between them.
3. Write-ups without a `project:` line (CTFs, TryHackMe rooms) appear under
   "CTF & other write-ups" on the home page.

Starter drafts in `_posts/` have `published: false` — set to `true` when done.

## Before you publish anything
- Strip passwords, enable secrets, SNMP communities, public IPs, serials and real hostnames from configs.
- Don't name your employer's network or show its internal IPs/topology.
- TryHackMe: link the room and redact flags/passwords. CTFs: only after the event ends.
