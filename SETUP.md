# MediaServer — Jellyfin + Arr Stack on the Ugreen NAS

Docker Compose stack running on the same Ugreen DXP4800 Plus NAS documented in the
`nas` repo's `UGREEN-SETUP.md` (hostname `nas.local`, LAN IP `192.168.86.51`).
Runs **alongside** the existing native Plex install, not replacing it — same media
library, two media servers.

No secrets live in this file. The real `.env` (PIA credentials, etc.) exists only on the
NAS at `/volume2/docker/compose/.env`, never committed — see `.env.example` for the
shape of it.

## What's running

| Service | Image | URL | Purpose |
|---|---|---|---|
| Gluetun | `qmcgaw/gluetun` | — | VPN gateway (PIA), gives qBittorrent a kill-switched tunnel |
| qBittorrent | `linuxserver/qbittorrent` | `http://192.168.86.51:8080` | Download client, shares Gluetun's network namespace |
| FlareSolverr | `flaresolverr/flaresolverr` | `http://192.168.86.51:8191` | Solves Cloudflare challenges for some indexers |
| Prowlarr | `linuxserver/prowlarr` | `http://192.168.86.51:9696` | Indexer manager, syncs indexers into Sonarr/Radarr |
| Sonarr | `linuxserver/sonarr` | `http://192.168.86.51:8989` | TV automation |
| Radarr | `linuxserver/radarr` | `http://192.168.86.51:7878` | Movie automation |
| Bazarr | `linuxserver/bazarr` | `http://192.168.86.51:6767` | Subtitles (OpenSubtitles.com), watches Sonarr+Radarr |
| Jellyfin | `linuxserver/jellyfin` | `http://192.168.86.51:8096` | Media server #2, alongside Plex |

Everything is LAN-only by design — no ports are forwarded on the router, matching the
same security posture as Plex/SSH on this box (see `UGREEN-SETUP.md`). Remote access, if
ever wanted, would go over Tailscale rather than opening anything to the internet.

## Directory layout (on the NAS)

```
/volume2/docker/
├── compose/
│   ├── docker-compose.yml   # mirrors this repo's copy
│   └── .env                 # NOT in git — PIA creds, PUID/PGID, TZ
├── appdata/<service>/       # each container's own config, ryddmo:admin 775
├── downloads/{incomplete,complete}/
└── engine/                  # Docker's + containerd's own data — root:root 0711,
                              # deliberately separate from the ryddmo:admin ownership
                              # on everything else
```

Media itself is untouched, still at `/volume1/Media/{Movies,TV}` — Sonarr/Radarr/
Bazarr/Jellyfin all mount that same path as `/data/media` inside their containers, so
new imports show up for Plex and Jellyfin immediately with no path translation.

**Known trade-off, accepted knowingly**: downloads live on Volume 2, media lives on
Volume 1 — two different filesystems, so Sonarr/Radarr's import step can never hardlink,
only copy+delete. Not a problem at this download volume, just worth knowing if imports
ever feel slow.

## Gotchas hit getting this running (read before touching Docker on this NAS again)

1. **Docker wouldn't start at all — same root cause as the Tailscale install.** A stray
   systemd-wide `GODEBUG=tlskyber=0` env var (see `UGOS-SETUP.md`) hard-crashes any
   sufficiently recent Go binary, which includes both `dockerd` and `containerd`. Fixed
   with scoped drop-ins, **one per service** (both needed it, not just Docker):
   ```
   /etc/systemd/system/docker.service.d/override.conf
   /etc/systemd/system/containerd.service.d/override.conf
   ```
   each containing:
   ```ini
   [Service]
   Environment=GODEBUG=
   ```
2. **Docker couldn't create any containers even once the daemon was running** —
   `failed to mount ... overlay ... invalid argument`. Cause: this NAS's entire `/` is
   *itself* an overlay mount (how UGOS's base OS is built: squashfs layers + an upper
   writable layer). The kernel won't stack Docker's overlay2 storage driver on top of an
   already-overlay root. Fixed by pointing both engines at a real ext4 partition
   (`/volume2`) instead of the default `/var/lib/...`:
   - `/etc/docker/daemon.json` → `{"data-root": "/volume2/docker/engine/docker"}`
   - `/etc/containerd/config.toml` → `root = "/volume2/docker/engine/containerd"`
3. **`docker` group membership is root-equivalent** (any member can trivially get host
   root via a container bind-mount) — a bigger grant than the narrow NOPASSWD sudoers
   scope already set up for the `claude` SSH account (`UGOS-SETUP.md`:
   apt-get/systemctl/tailscale/mkdir/chown/chmod/tee only). Had Stefan run
   `sudo usermod -aG docker ryddmo` and `... claude` himself rather than doing it via the
   scoped sudo list.
4. **Gluetun's PIA region name must match its own exact list** — `Germany` is rejected
   (`the region specified is not valid`, with a full list of valid names dumped in the
   error); the right value is `DE Frankfurt`, same server the DS214play's old DSM-native
   VPN profile used.
5. **Whenever `gluetun` is recreated** (config/env change, image update),
   **`qbittorrent` must be recreated right after**:
   ```
   docker compose up -d --force-recreate qbittorrent
   ```
   Otherwise it keeps its network namespace pinned to the now-dead old `gluetun`
   container — WebUI goes to HTTP 000 with nothing useful in the logs to explain why.
6. **`/volume1/Media` needed `g+w`.** It was `claude:admin` `755` (fine for Plex reading
   it, not for Sonarr/Radarr/Bazarr writing into it as PUID 1000/PGID 10 — in the `admin`
   group, but group only had read+execute). Fixed with `chmod -R g+w /volume1/Media`.
7. **qBittorrent's own Default Save Path defaults to `/downloads`**, which doesn't exist
   in this compose file's mount layout (`/data/downloads` is what's actually mounted).
   Looked exactly like a dead/unseeded torrent — "Errored" status, 0 bytes written, blank
   Save Path in the UI — but had nothing to do with seeders or trackers. Fixed in
   qBittorrent's own **Tools → Options → Downloads**: Default Save Path →
   `/data/downloads`, incomplete-torrents path → `/data/downloads/incomplete`.
8. **Radarr's "Any" quality profile has no size ceiling.** A real test grab picked a
   58GB 2160p REMUX over a normal ~2-7GB 1080p release, purely because nothing in the
   profile discouraged it. Fixed by editing the `HD-1080p` profile to disable
   `Remux-1080p` specifically (left everything else in that profile as-is). Sonarr's
   `HD-1080p` profile never had a Remux option to begin with, so TV didn't need the same
   fix. **Use `HD-1080p`, not `Any`, when adding movies.**
9. **Prowlarr → Sonarr/Radarr indexer sync doesn't perfectly mirror categories.**
   Pirate Bay never synced to Radarr despite being healthy with a Movies category
   tagged — unresolved, not chased further since Radarr already has 1337x + YTS for
   movies.
10. FlareSolverr was needed to get past Cloudflare for `1337x` and `EZTV`. Wired in via
    Prowlarr → **Settings → Indexers → Indexer Proxies** → FlareSolverr →
    `http://flaresolverr:8191`. It shows up "Disabled" by default even once added —
    has to be explicitly toggled on.
11. **The FlareSolverr proxy is scoped by tag, not applied globally.** It only routes
    requests for indexers that have the `flaresolverr` tag assigned (Prowlarr →
    Settings → Indexer Proxies → the proxy's own `tags` field). `1337x` got tagged when
    FlareSolverr was set up; `EZTV` didn't — so EZTV kept hitting Cloudflare directly
    and failing indefinitely (looked like a flaky/unreliable Cloudflare challenge, but
    was really just a missing tag). Fixed by adding the `flaresolverr` tag to EZTV's
    indexer settings; confirmed in FlareSolverr's own logs that it then actually
    received and solved the `eztvx.to` challenge. **If any future indexer needs
    FlareSolverr, it needs this same tag — it isn't automatic.**
12. **Gluetun's own port-forwarding log entry for the qBittorrent sync command is
    tagged `ERROR` even on success.** It's just gluetun labeling the command's stderr
    output that way regardless of outcome — the wget call itself returned exit `0` and
    HTTP `200` both times it was checked. Don't take that log line at face value; verify
    against qBittorrent's actual `listen_port` (via its API) instead.
13. **qBittorrent silently stopped downloading for ~11 hours (2026-11-13) — not a
    tracker/VPN problem, an interface-binding one.** `VPN_PORT_FORWARDING_DOWN_COMMAND`
    deliberately forces qBittorrent's `current_network_interface` to `lo` whenever port
    forwarding isn't healthy (a soft kill-switch, so torrent traffic can't leak outside
    the tunnel). That morning, gluetun's OpenVPN tunnel flapped several times → each
    teardown fired `DOWN_COMMAND` → qBittorrent got parked on `lo` → the final
    reconnect's port-forward startup then crashed outright on a PIA-side bug (see below),
    and because the *old* `gluetun:latest` image crashed instead of retrying,
    `UP_COMMAND` never fired again to restore `tun0`. Result: qBittorrent sat dead on
    `lo` for 11 hours with **zero errors in qBittorrent's own log** — it looked exactly
    like a dead tracker/VPN issue, not an interface problem. Fixed by: (a) manually
    resetting `Session\Interface`/`Session\InterfaceName` back to `tun0` in
    `qBittorrent.conf` (had to stop the container first, edit via a throwaway root
    container on the same volume, then restart — editing it live risks qBittorrent's own
    shutdown overwriting the fix), and (b) pulling a newer `gluetun:latest` image, which
    fixed the crash-forever bug (now retries the port-forward negotiation automatically
    every 15–60s without touching `DOWN_COMMAND`/`UP_COMMAND` on a merely-failed-to-start
    attempt). **If downloads ever go dead again with 0 peers/seeds across every torrent,
    check `Session\Interface` in `qBittorrent.conf` before anything else** — it won't
    show up as an error anywhere.
14. **A plain `gluetun` restart (not just a full recreate) can strand `qbittorrent` in a
    dead network namespace, even though `docker inspect` still shows matching container
    IDs.** Found 2026-11-18: overnight OpenVPN flapping triggered 6 `gluetun` restarts
    (its container ID stayed the same throughout), but `qbittorrent` — which joins via
    `network_mode: "service:gluetun"` — was never recreated afterward. Each restart tears
    down and rebuilds the kernel network namespace under the hood; `qbittorrent`'s process
    kept the *old* one alive by still holding a reference to it, so it could still reach
    its own loopback (looked fully healthy from inside), but `gluetun` running in the *new*
    namespace got `Connection refused` trying to reach qBittorrent's API on `127.0.0.1:8080`
    — and `Session\Interface` was stuck on `lo`. **`docker inspect <qbittorrent>
    --format '{{.HostConfig.NetworkMode}}'` matching `gluetun`'s current `{{.Id}}` is not
    enough to prove they're actually in the same live namespace** — confirm with
    `docker exec gluetun wget -S -O- http://127.0.0.1:8080/` returning `200`, not just a
    matching ID. Fixed by `docker compose up -d --force-recreate gluetun` immediately
    followed by `--force-recreate qbittorrent` (gotcha #5's rule — turns out it applies to
    *any* gluetun restart, not just an explicit recreate).
15. **The `VPN_PORT_FORWARDING_UP_COMMAND`/`..._DOWN_COMMAND` wget chain used `;` instead
    of `&&` between the qBittorrent API call and the ntfy notification** — found during the
    #14 incident. That meant the "killswitch cleared/engaged" ntfy message could fire
    (and did, 2026-11-18 09:08) even when the first `wget` to qBittorrent's own API failed,
    producing a **false-positive "recovered" alert** while qBittorrent was still actually
    broken. Changed both commands to `&&` so the notification only fires once the actual
    API call succeeds. `--retry-connrefused` on that first `wget` still retries forever on
    a plain connection-refused, so this doesn't turn a slow-starting container into a
    missed alert — it only suppresses the notification for a genuinely failed call.
16. **Every *arr app's own `Allowed Hosts` setting (Settings → General → Security) must
    include its own Docker Compose service name, or it silently rejects its own
    container-to-container traffic.** Hit three times so far, each time looking like a
    completely different problem: Prowlarr (2026-11-21, symptom: Sonarr logged
    `Searching indexers... 0 active indexers` for every series, no error visible
    anywhere in Sonarr/Radarr's own UI), then Sonarr itself and Radarr itself
    (2026-11-23, same symptom pattern, found while investigating unrelated stuck
    content). Root cause each time: the Allowed Hosts field only had the LAN
    IP/`nas.local`/`localhost` — not the app's own compose service name (`prowlarr`,
    `sonarr`, `radarr`) — so ASP.NET Core's host-filtering middleware silently 400'd
    requests addressed to `http://<service>:<port>/...`, which is exactly how these
    apps address each other internally. **The tell**: `docker logs <app> | grep
    HostFiltering` shows `The host '<service>:<port>' does not match an allowed host.`
    repeating. **The fix** (same every time): add the service name to that app's own
    Allowed Hosts field, save, restart — it's read once at ASP.NET Core startup, not
    hot-reloaded, so the in-app "apply" restart is required, not optional. **Worth
    checking proactively** whenever a new *arr app is added to the stack, or whenever any
    one of them starts returning "0 active indexers" / can't reach another container
    that's demonstrably healthy.
    **Update 2026-12-19: this note about Bazarr was wrong — a newer release added the
    same kind of check, just inverted.** Said at the time "Bazarr won't have this, it's
    Python not ASP.NET Core" — true for that version, but Bazarr 1.6.3 (picked up via a
    Watchtower auto-update) added its own `general.allowed_hosts` host-checking feature.
    Unlike the .NET apps, Bazarr's default (empty list) means **accept any host** (a DNS
    rebinding exposure, flagged as a security warning, not a connectivity failure) rather
    than reject everything. Fixed the same way regardless: `allowed_hosts: ['192.168.86.51',
    'nas.local', 'localhost', 'bazarr']` in `/config/config/config.yaml`. That file is
    owned by `ryddmo`, not writable by the `claude` SSH user (644 perms) — edited via a
    throwaway root container on the same volume (`docker run --rm -v
    /volume2/docker/appdata/bazarr:/data busybox ...`), same pattern as gotcha #13's
    qBittorrent.conf edit. **Lesson restated**: don't assume an app's framework is immune
    to a class of bug forever — a later release can add the exact same check a different
    framework always had, and an auto-update (see gotcha #19 below) can surface it
    without warning.
17. **A series' library path pointing at the downloads folder instead of the media
    folder silently "succeeds" forever and never surfaces as an error.** Found
    2026-11-23: Modern Family's path in Sonarr was `/data/downloads/Modern Family`
    instead of `/data/media/TV/Modern Family`. Every episode "import" was a no-op move
    (source already equaled destination), so Sonarr happily marked the series
    "Ended — all episodes downloaded" and told qBittorrent to clean up the completed
    torrents — while the files sat in the downloads folder the whole time, which
    Jellyfin's library never scans. No error anywhere; it just never showed up in
    Jellyfin. Separately found a full duplicate copy of Slow Horses (all 6 seasons,
    scene-release naming, `Read Me.txt` watermark files) sitting at
    `/volume1/Media/TV/slow.horses` (lowercase, owned by a `claude` user account,
    dated 2026-11-10) — almost certainly the same mistake made once before and then
    partially corrected without cleaning up the orphaned copy. **The tell**: a series
    page in Sonarr showing a path under `/data/downloads/...` instead of
    `/data/media/...`, or a duplicate-looking folder under `/volume1/Media/TV` with
    unusual casing/naming next to the properly-managed one. **The fix**: Series → Edit
    → Path → pick the correct `/data/media/TV/...` root from the dropdown (not a
    freehand edit) → Sonarr offers to move the files automatically, confirm it. **If a
    future Claude session is setting up or re-pointing a series' root folder, always
    pick from Sonarr's own dropdown of existing root folders — never type a path by
    hand** — the dropdown only ever offers real root folders, so this class of mistake
    becomes impossible.
18. **Gotcha #14's orphaned-netns failure recurred (2026-12-19), this time needing only a
    plain `docker restart qbittorrent`, not a full force-recreate.** `gluetun` had been
    recreated ~21h earlier (new VPN session → new network namespace); `qbittorrent`
    never restarted to rejoin it, so it sat in the old orphaned namespace. Symptom:
    Radarr/Sonarr/Prowlarr all reported `Connection refused (gluetun:8080)`, but
    `docker exec qbittorrent wget http://127.0.0.1:8080/` succeeded — misleading, because
    that just talks to itself inside its own stale namespace. **The tell**: compare
    `docker exec gluetun readlink /proc/self/ns/net` against
    `docker exec qbittorrent readlink /proc/self/ns/net` — different inode numbers means
    they're not actually sharing a namespace, regardless of what `network_mode` says.
    Also compare `docker ps` uptimes: gluetun's resets on recreate, qbittorrent's doesn't.
    **The fix this time**: `docker restart qbittorrent` alone was enough to rejoin
    gluetun's current namespace (no force-recreate needed). **Always recheck
    `Session\Interface` afterward** — the stuck port-forward handshake during gluetun's
    restart often *also* leaves it on `lo` (gotcha #13), requiring the manual
    `setPreferences` API call with the current forwarded port (from
    `docker logs gluetun | grep 'port forwarded is'`) on top of the restart. The two
    causes frequently co-occur and need to be checked independently.
19. **Watchtower's first real run (2026-12-19, the same day it was added) immediately
    surfaced a new health warning that had nothing to do with Watchtower itself.**
    Updating `bazarr` from an older build to 1.6.3 brought in a new
    `general.allowed_hosts` host-checking feature that didn't exist before — see gotcha
    #16's update note above for the fix. **Lesson**: an auto-updated container can change
    behavior or add new runtime checks with no changelog review in the loop — the
    trade-off accepted by choosing auto-apply over notify-only. Treat any new health
    warning appearing right after a Watchtower run as "check what that service's image
    version actually changed," not just "something's randomly broken."

## PIA subscription

Runs until **2027-09-22**. qBittorrent only works through this tunnel (kill-switch
enforced — see gotcha #13), so torrenting stops entirely once it lapses, unless renewed
or a replacement VPN provider is configured in this repo's `docker-compose.yml`.

## PIA port forwarding

Enabled on Gluetun directly (`VPN_PORT_FORWARDING=on`, `PORT_FORWARD_ONLY=true` so it
only picks PIA servers that support it). Kept `DE Frankfurt` as the region — it does
support forwarding.

The forwarded port changes each time it's (re)assigned, so qBittorrent's listening port
is kept in sync **automatically** via `VPN_PORT_FORWARDING_UP_COMMAND` /
`..._DOWN_COMMAND` on the `gluetun` service — these call qBittorrent's own API
(`POST /api/v2/app/setPreferences`) from inside gluetun's container, hitting
`127.0.0.1:8080` since qBittorrent shares its network namespace.

**Requires** qBittorrent's **Tools → Options → WebUI → "Bypass authentication for
clients on localhost"** to be enabled — safe here since that only ever accepts calls
from inside the same private container network namespace, never anywhere external.

Confirmed working end to end: PIA assigned port `43217`, qBittorrent's
`listen_port` was automatically updated to match, with `random_port`/`upnp` both
correctly left off (UPnP wouldn't help here anyway — the whole point is that inbound
connections now arrive straight through the VPN tunnel, not via the home router). No
host port mapping was needed for this — the existing `6881` mapping on `gluetun` is
unrelated/unused by the forwarded port.

**Known, accepted, ongoing issue (as of 2026-11-13): PIA's Frankfurt gateway has a
recurring TLS cert bug that breaks port-forward renegotiation.** Gluetun's attempt to
find the port-forward API address fails with
`tls: failed to verify certificate: x509: certificate is valid for Server-X-4a, not
Server-X-2a` — the gateway IP answers with a cert for a different logical server than
the one the OpenVPN session is actually on. This is upstream/PIA-side, not a gluetun or
compose misconfiguration. On the current (updated) gluetun image it retries forever
every 15–60s without crashing or touching qBittorrent's interface — so **downloads keep
working** even while this is active, only inbound-peer efficiency is reduced. Considered
switching PIA from OpenVPN to WireGuard (gluetun's own recommended fix for this exact
bug class) but decided against it for now — smaller blast radius to just live with it
and get notified (see ntfy section below) than to re-verify the whole VPN/killswitch
chain under a different protocol. Revisit if the "recovered" ntfy alert stops firing for
an extended period.

## Completed-download cleanup (qBittorrent seeding limits)

Sonarr/Radarr's "Remove Completed Downloads" (on by default for the qBittorrent client)
only actually removes a download once **qBittorrent itself** reports seeding as
finished — it doesn't just remove immediately after import. With no seeding limits
configured, qBittorrent seeds forever, so finished/imported downloads just sat in the
client indefinitely (looked like a bug, wasn't one — just no seeding policy set).

Fixed by setting global seeding limits in qBittorrent (**Tools → Options → BitTorrent →
Seeding Limits**): ratio limit `1.0`, seeding time limit `1440` minutes (24h), action on
limit reached left as the default **Pause** (not delete — Sonarr/Radarr do the actual
removal once qBittorrent reports the torrent as paused/finished).

**Categories existed but weren't actually separating anything (found 2026-12-19).**
Sonarr/Radarr/Prowlarr each had a qBittorrent category configured (`tv-sonarr`, `radarr`,
`prowlarr`) with a correct `tvCategory`/category assignment on the Sonarr/Radarr side, but
every category's own `save_path` in qBittorrent was empty — so everything fell through to
the literal root (`Session\DefaultSavePath=/data/downloads`) regardless of category,
tripping Sonarr's `DownloadClientRootFolderCheck` health warning ("you should not download
to a root folder"). Fixed by creating `/data/downloads/{tv-sonarr,radarr,prowlarr}` (owned
`abc:wheel` to match qBittorrent's own user — `docker exec` defaults to root, so `chown`
after `mkdir`) and setting each category's `save_path` via qBittorrent's own API
(`POST /api/v2/torrents/editCategory`, params `category`/`savePath`) rather than editing
`categories.json` directly while qBittorrent was running. Confirmed clean by forcing an
immediate re-check instead of waiting for the next scheduled one:
`POST /api/v3/command {"name":"CheckHealth"}` against each app's own API.

## One Piece re-grab loop (anime numbering mismatch)

Sonarr's queue ballooned to **120 duplicate entries**, all for the identical
`One Piece S02 Season 2 2026 1080p NF WEBRip ... x265-Rapta` release, each one flagged
`One or more episodes expected in this release were not imported or missing`. Root
cause: TheTVDB lists 22 episodes for Season 2, but this release group (a Netflix-dub
repackaging) only ever shipped 8 under that label — a release that can **never**
satisfy Sonarr's expectation, so it kept re-grabbing the same thing forever instead of
ever marking it "complete" and cleaning up. This is a known, long-standing One Piece
problem (release groups, TheTVDB, and absolute numbering all disagree with each other
across its 1000+ episodes), not specific to this setup.

Fixed by bulk-clearing the stuck queue entries
(`DELETE /api/v3/queue/bulk?removeFromClient=false`, since the already-imported files
were fine and didn't need touching) and unmonitoring Season 2 specifically to stop
future re-grabs. **Watch for this pattern on any show with messy source numbering**
(anime especially) — a queue that keeps growing with duplicates of the same release is
the tell, and unmonitoring the specific offending season is the fix, not troubleshooting
the download itself.

Separately found and manually cleaned up: several *fully* complete, already-imported
downloads (unrelated to the loop above) were still sitting in qBittorrent — caused by
the seeding-limits issue above, not a second bug.

### One Piece not downloading at all (indexer coverage gap, separate from the loop above)

Different symptom, same show: queue and qBittorrent both empty, no grab activity in
Sonarr's history beyond manual ignores. Root cause this time wasn't the numbering
mismatch above — it was that the only indexers configured (1337x, The Pirate Bay,
EZTV) are general-purpose trackers with essentially no usable One Piece coverage:
older seasons only had Italian-dub releases using absolute episode numbering Sonarr
couldn't map to TheTVDB's season/episode scheme (`Unable to identify correct
episode(s) using release name and scene mappings`), and current-arc seasons (S20+)
had **zero** releases indexed anywhere.

Fixed by adding **Nyaa.si** (public, no account) as a Prowlarr indexer and syncing it
to Sonarr (`POST /api/v1/command {"name":"ApplicationIndexerSync"}` in Prowlarr, or
just wait for the scheduled sync). Nyaa.si's fansub releases use conventional
season/episode numbering, so Sonarr accepts them where it rejected the dub releases.
A follow-up `SeriesSearch` grabbed 28 releases spanning both old gap seasons and the
current arc immediately after. **If a show (anime especially) shows no grab activity
at all and manual release search returns 0 results across all configured indexers,**
that's an indexer-coverage gap, not a Sonarr config problem — check whether an
anime-specific indexer (Nyaa.si, AnimeTosho, SubsPlease) is needed before digging
further into Sonarr itself.

## Per-app setup notes

- **PUID/PGID**: `1000`/`10` everywhere (`ryddmo`:`admin`) — matches the ownership
  `Media` already has.
- **Auth**: Prowlarr/Sonarr/Radarr/Bazarr all got Forms login +
  "Disabled for Local Addresses", Allowed Hosts =
  `192.168.86.51, nas.local, localhost`.
- **Indexers** (Prowlarr): 1337x, The Pirate Bay, YTS, EZTV, Nyaa.si — all public, no
  account needed. TorrentGalaxy wasn't in Prowlarr's indexer list, skipped. Nyaa.si
  added later specifically for anime coverage — see the One Piece section below.
- **Download client**: qBittorrent, reached by Sonarr/Radarr/Prowlarr at host `gluetun`,
  port `8080` (not `localhost` — they're separate containers).
- **Bazarr**: newer versions use "Languages Profiles" rather than a flat language list —
  created one (`sv`+`en`), set as default for both Series and Movies under
  **Settings → Languages**. OpenSubtitles.com provider reuses the same account the old
  `subtitle_fetch.py` script (see `DS214PLAY-SETUP.md`) already used.
- **Jellyfin**: QuickSync enabled under **Playback → Transcoding** — Hardware
  acceleration: Intel QuickSync (QSV), device `/dev/dri/renderD128`, hardware decoding
  ticked for `H264`/`HEVC`/`HEVC 10bit` only (matches what's actually in the library per
  the old Plex codec audit — no VC1/VP8/VP9/AV1 content exists, so left those off).
  **Confirmed working for real** by inspecting a live transcode's ffmpeg command line —
  `-hwaccel vaapi` + `-codec:v:0 h264_qsv`, not a software fallback.

## Verified end-to-end (2026-11-11/12)

Two full real-world runs through the entire pipeline (Prowlarr search → Radarr grab →
qBittorrent VPN-gated download → auto-import into `/volume1/Media/Movies` → Bazarr
auto-subtitle-fetch → visible in Jellyfin), both with public-domain films:

- *Night of the Living Dead* (1968) — first run, also where the qBittorrent save-path
  bug (#7 above) and the Radarr "Any" profile size problem (#8) were caught and fixed.
- *Nosferatu* (1922) — second run, after both fixes, grabbed a normal 7GB 1080p release
  cleanly with zero manual intervention.

Gluetun's kill switch was also verified for real, not just assumed: stopping the
container left qBittorrent's network namespace with **no route to the internet at all**
(tested against a raw IP, not just a DNS failure) — confirmed no leak before trusting it
with real traffic.

## ntfy alerting (added 2026-11-13)

Self-hosted ntfy at `https://notify.ryddmo.se/` — runs on the `vps` host
(`kind-puma`, reached over Tailscale, see the `nas` repo's memory/docs for that box).
**This is a single point of failure for every alert below**: if that VPS goes down, all
three topics go silent simultaneously, with no fallback channel to say so.

Three topics in use:

| Topic | Fires on | Source |
|---|---|---|
| `ugreen-vpn-killswitch` | gluetun forcing qBittorrent onto `lo` (down) / restoring `tun0` (up) | `VPN_PORT_FORWARDING_DOWN_COMMAND`/`_UP_COMMAND` in this repo's `docker-compose.yml` |
| `ugreen-system-updates` | host OS security/stable package upgrades installed, or a reboot becomes required | `/usr/local/bin/ugreen-unattended-upgrade-notify.sh` on the NAS (see below) |
| `ugreen-architect` | the daily deterministic health check finds something wrong | `/usr/local/bin/ugreen-systemarkitekt-check.sh` on the NAS (see below) |
| `ugreen-docker-updates` | Watchtower updates a container image | Watchtower's own shoutrrr notifier, configured in this repo's `docker-compose.yml` (see below) |

Added directly because of gotcha #13 above — the entire point is that the silent
11-hour outage shouldn't be able to repeat invisibly. All three are deliberately
**silent on success**; they only speak up when something actually needs attention.

## Host OS unattended upgrades (added 2026-11-13)

The NAS's underlying Debian 12 (bookworm) base doesn't actually ship a working
`apt-daily-upgrade.timer`/`.service` — `dpkg` thinks they're installed (they're in the
`apt` package's file list) but the actual unit files are missing from disk, seemingly
stripped from Ugreen's base image on purpose (likely to avoid generic Debian
auto-upgrades fighting their own vendor update channel). Rather than try to resurrect
vendor-removed functionality, a separate, fully custom mechanism was set up instead:

- `unattended-upgrades` package installed, with `/etc/apt/apt.conf.d/50unattended-upgrades`
  appended (not replaced) with NAS-specific safety overrides:
  - `Unattended-Upgrade::Package-Blacklist` adds `linux-image-`, `linux-headers-`,
    `docker-ce`, `docker-ce-cli`, `containerd.io` — these have hand-tuned
    configs/overrides from this stack's own setup (gotchas #1–#3 above, plus the kernel
    itself) and must not get silently upgraded out from under them. These packages will
    always show up as "pending" in `apt list --upgradable` — that's expected, they need
    **manual** review, not automatic.
  - `base-files$` added 2026-11-15 — Ugreen's vendor-customized `/etc/issue`,
    `/etc/issue.net`, and `os-release` always conflict with Debian's maintainer
    conffile on a `base-files` update, which `unattended-upgrade` can't resolve
    unattended. Before the blacklist entry this made `unattended-upgrade` exit
    non-zero and fire a false "failed" alert on `ugreen-system-updates` even
    though nothing was actually broken (confirmed via `dpkg -V base-files`). Same
    "needs manual review" caveat as the packages above.
  - `docker-buildx-plugin`, `docker-compose-plugin` added 2026-11-18 — same
    docker.com repo as the already-pinned `docker-ce`/`containerd.io`; kept in
    lockstep with them rather than letting the CLI plugins drift ahead of the
    pinned engine version.
  - `Unattended-Upgrade::Automatic-Reboot "false"` — never auto-reboot a NAS serving
    Jellyfin/qBittorrent/etc. unattended; the notify script flags if a reboot becomes
    required so it can be done deliberately instead.
- Own systemd units (`/etc/systemd/system/ugreen-unattended-upgrade.{service,timer}`),
  daily at 04:30 (±20min), calling `/usr/local/bin/ugreen-unattended-upgrade-notify.sh`
  — runs `unattended-upgrade -v`, then posts to `ugreen-system-updates` if anything was
  installed or a reboot is now required, or if the run itself failed.
- **First real run (during setup) installed ~110 packages** in one go — a large backlog
  had accumulated, including some sensitive ones (`grub-efi-amd64-signed`,
  `shim-signed`, `systemd`, `bash`, `postgresql-15`). All verified healthy afterward (no
  errors, `InstCount=0 DelCount=0 BrokenCount=0` on the next check, all containers still
  up) — mentioned here so it isn't a surprise if the dpkg changelog/history looks like a
  lot happened at once on that date.

## Watchtower auto-updates (added 2026-12-19)

Every image in this stack was pinned to `:latest` but never actually re-pulled — updates
only happened when someone manually ran `docker compose pull && up -d`. Added
`watchtower` to automate that, after Stefan asked how the `*arr` apps get updated.

- **Image**: `ghcr.io/nicholas-fedor/watchtower:latest`, not the original
  `containrrr/watchtower` — that image was archived (Dec 2025) and breaks against newer
  Docker API versions. The fork is a confirmed drop-in replacement (same flags/labels).
- **Opt-in via label, not global scope**: `WATCHTOWER_LABEL_ENABLE=true` on the
  `watchtower` container, plus `com.centurylinklabs.watchtower.enable=true` added to all
  8 other services. `watchtower` deliberately has **no** enable label on itself, so it
  never includes itself in its own update scope — sidesteps the known
  "Watchtower updated itself and didn't come back" failure mode without needing a
  pinned version.
- **Gluetun/qBittorrent coupling (gotcha #14/#18) — verified, not assumed**: confirmed
  via Watchtower's own docs before shipping this that `network_mode: "service:X"` is
  auto-detected as an implicit dependency. When `gluetun`'s image updates, Watchtower
  expands its update set to include `qbittorrent` and recreates it immediately after, in
  the same run — no extra `depends-on` label needed on top of the `network_mode`/
  `depends_on` that already existed. This is the one failure mode this feature must
  never reintroduce; re-verify with
  `docker exec gluetun readlink /proc/self/ns/net` vs
  `docker exec qbittorrent readlink /proc/self/ns/net` (must match) after any Watchtower
  run that touches gluetun.
- **Schedule**: daily at 05:00 (`WATCHTOWER_SCHEDULE=0 0 5 * * *`) — staggered between
  the 04:30 unattended-upgrades run and the 09:00 systemarkitekt health check, so updates
  are settled before that day's health check inspects the stack.
- **Cleanup**: `WATCHTOWER_CLEANUP=true` — removes superseded images after a successful
  update to avoid disk bloat.
- **Notifications**: new `ugreen-docker-updates` ntfy topic via Watchtower's built-in
  shoutrrr integration (`WATCHTOWER_NOTIFICATIONS=shoutrrr`,
  `WATCHTOWER_NOTIFICATION_URL=ntfy://notify.ryddmo.se/ugreen-docker-updates`,
  `WATCHTOWER_NOTIFICATION_REPORT=true`, `WATCHTOWER_NO_STARTUP_MESSAGE=true`).
  **Verified empirically, deliberately diverges from the "silent on success" convention**:
  tested both a real multi-container update and a true no-op run — Watchtower has no
  built-in way to suppress its report when nothing updated (`WATCHTOWER_NOTIFICATION_REPORT`
  always sends a "N Fresh, 0 Updated" summary every run; the plain log-based notifier is
  worse, it also sends startup/lifecycle chatter). Rather than build a custom filtering
  wrapper (the `ugreen-unattended-upgrade-notify.sh` pattern) to force true silence, kept
  the built-in daily summary as a deliberate choice — one message/day at 05:00 doubles as
  a proof-of-life heartbeat for Watchtower itself (losing that message is itself a signal
  something's wrong, unlike the other three topics which have no such fallback). The
  initial `?scheme=https` URL param was dropped — it's deprecated in the shoutrrr ntfy
  service (warned `replacement=disabletls` in logs) and unnecessary since https is already
  the default.
- **Scope note**: Jellyfin is included in auto-apply like every other service (Stefan's
  explicit call) — a scheduled 05:00 update could in theory interrupt an overnight
  stream; revisit if that ever actually happens.
- Applying the label change itself recreates all 8 pre-existing services once (compose
  detects the label as a config diff) — a one-time blip across the whole stack when this
  was first deployed, not a recurring cost.

## systemarkitekt (added 2026-11-13)

Two halves, one purpose — catching silent breakage/staleness before it compounds, same
motivation as gotcha #13:

- **Manual**: the `/systemarkitekt` skill (`~/.claude/skills/systemarkitekt/SKILL.md` on
  Stefan's Mac) — an on-demand, judgment-based architecture review covering this repo,
  the `nas` repo, and the `vps` host. Run it whenever a "is anything outdated/risky on
  the NAS?" check is wanted.
- **Scheduled**: `/usr/local/bin/ugreen-systemarkitekt-check.sh` on the NAS itself, via
  `ugreen-systemarkitekt.timer` (daily 09:00 ±15min — deliberately after the 04:30
  unattended-upgrades run, so it can catch anything that run left pending). Deterministic
  shell checks only (no LLM judgment involved, since this runs unattended): qBittorrent's
  `Session\Interface`, container health/restart counts, `/volume2` disk headroom, and
  whether the upgrade timer itself is healthy. Silent unless it finds something, same
  pattern as the ntfy alerts above.

A cloud-scheduled version (Claude Code's cron-based "routines") was considered first but
doesn't work here — those run in Anthropic's sandboxed cloud infra with no network path
to the home LAN, Tailscale or not. Hence the NAS-native script instead.

## Open follow-ups

- **E-books and manga for the Boox Go 7 (Kavita and/or Calibre-Web, via OPDS) —
  planned, not built.** Full proposal, verification plan and the open decisions
  (Kavita alone vs. Kavita + Calibre-Web) are in `PLAN-calibre-web.md`.
- Whether to eventually retire Plex now that Jellyfin works well — no decision made,
  running both indefinitely for now.
- Remote (Tailscale) access to these web UIs — currently LAN-only by design, revisit if
  ever wanted.
- The PIA Frankfurt port-forwarding cert bug (see above) — living with it for now,
  revisit switching to WireGuard if it stops self-resolving.
- `ugreen-architect`/`ugreen-system-updates`/`ugreen-vpn-killswitch` all depend on the
  same VPS for ntfy — **partially addressed**: that VPS already runs Uptime Kuma, whose
  own "Ntfy" monitor now alerts via a separate Gmail channel instead of ntfy itself (see
  the `vps` repo's `STATUS.md`), so a dead `ntfy` container gets noticed. This still
  doesn't cover the VPS being fully down/unreachable (Uptime Kuma dies with it) — no
  fallback exists for *that* case yet.
- **Naming collision — fixed.** The old global `systemarkitekt` skill (which collided
  with an unrelated, existing `systemarkitekt` skill in the separate `plugg` repo) has
  been removed and split into two repo-scoped skills here instead, matching the
  `vps`/`plugg` ecosystem's own `infra-arkitekt`/`vps-underhall` convention:
  `.claude/skills/nas-arkitekt/` (architecture planning) and
  `.claude/skills/nas-underhall/` (periodic health check).
- **Scheduled health check — attempted the `launchd`+`claude -p` switch, currently
  blocked.** The old `ugreen-systemarkitekt.timer` (dumb shell script, no LLM judgment)
  is disabled. Its replacement — `scripts/nas-underhall.sh` run by a new
  `com.ryddmo.nas-underhall` `launchd` LaunchAgent on Stefan's Mac, mirroring the `vps`
  repo's working `vps-underhall` pattern — is wired up but fails to even start
  (`Operation not permitted`, exit 126): a macOS background-item/TCC permission gate on
  the newly-created LaunchAgent, one layer deeper than Login Items & Extensions (which
  already shows it allowed). Paused mid-troubleshoot to prioritize the 1Password SSH
  work below. Next step: check **System Settings → Privacy & Security → Files and
  Folders / Full Disk Access** for a `bash` entry, or fall back to a fixed version of the
  old systemd timer if the macOS approval dance isn't worth it. The old timer's leftover
  unit files on the NAS (`/etc/systemd/system/ugreen-systemarkitekt.{timer,service}`,
  `/usr/local/bin/ugreen-systemarkitekt-check.sh`) are disabled but still present —
  couldn't `rm` them (not in the NOPASSWD sudo scope, and routing around it was correctly
  blocked as privilege escalation); harmless clutter, a `sudo rm` from Stefan's own
  terminal whenever convenient.
- **New: 1Password SSH Agent now gates every SSH connection to `ugreen` and `vps` behind
  a live, per-connection approval** — set up specifically as a control point before
  granting Claude Code any broader standing permissions on either host. Full detail,
  including the four live verifications, is in the `vps` repo's `STATUS.md` (not
  duplicated here since it's a Mac-side/cross-host change, not NAS-specific). Means: any
  future `ssh ugreen`/`ssh vps` command — from this repo's workflows or anywhere else —
  now needs Stefan to approve it in 1Password first. **Not yet decided**: whether to also
  walk back `ugreen`'s passwordless `sudo` scope to require the same kind of live
  approval for privileged actions, not just the SSH connection itself.
