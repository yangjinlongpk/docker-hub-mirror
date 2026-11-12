---
name: docker-hub-mirror
description: >
  Install or reconfigure a Docker Hub pull-through mirror on a Debian host
  that already runs Caddy. Covers the distribution registry on localhost,
  Caddy TLS, basic auth against abuse, a public status page, and a disk cap.
  Use when the user asks for a Docker image mirror, 镜像中转, 镜像加速,
  registry mirror, pull-through cache, or runs /docker-hub-mirror.
---

# Docker Hub mirror

Build a Docker Hub pull-through cache. Caddy terminates TLS and requires login for pulls. The registry listens only on localhost. Do not install Docker Engine.

The public origin must be the root of a hostname. `https://docker.example.com/v2/` is valid. A path prefix is not.

## Already installed

If `docker-registry.service` is active and `/etc/distribution/mirror-auth` exists, keep the registry secret and the login password. Change only the part the user asked for. Do not rotate credentials as a side effect.

## Decide these before writing files

Read memory for a DNS confirmation rule. If it says to confirm DNS changes, get the hostname approved before creating the record.

- `__MIRROR_HOST__`: `docker.<apex>` unless the user names another host.
- Cert: an existing cert that covers that name, otherwise Caddy's own ACME after the A record is live. On Caddy 2.6, prefer an existing full chain. Point `tls` at the files so Caddy does not start a second ACME order.
- `__MEMORY_MAX__`: `350M` when MemTotal is under 1 GiB, otherwise `1G`.
- `__GOMAXPROCS__`: the value of `nproc`.
- Cache cap: leave at least 6 GiB free for the OS. On a 20 GiB disk use limit `8589934592` and target `6442450944`. Lower both if the disk is smaller. The same limit goes in the prune unit and the status unit.

## Files

Paths below are relative to this skill's directory. Copy them, replace every `__PLACEHOLDER__`, then install:

| Skill path | Install path |
| --- | --- |
| `scripts/docker-mirror-status` | `/usr/local/sbin/docker-mirror-status` |
| `scripts/docker-registry-prune` | `/usr/local/sbin/docker-registry-prune` |
| `scripts/caddy-install-cert` | `/usr/local/sbin/caddy-install-cert` |
| `references/config.yml` | `/etc/distribution/config.yml` |
| `units/docker-registry.service` | `/etc/systemd/system/docker-registry.service` |
| `units/docker-registry-prune.service` | `/etc/systemd/system/docker-registry-prune.service` |
| `units/docker-registry-prune.timer` | `/etc/systemd/system/docker-registry-prune.timer` |
| `units/docker-mirror-status.service` | `/etc/systemd/system/docker-mirror-status.service` |
| `units/caddy-mirror-status.conf` | `/etc/systemd/system/caddy.service.d/mirror-status.conf` |

The Caddy drop-in uses `Wants`, not `Requires`, so a dead status page does not take down other sites.

`config.yml` mode `640` root:registry. Generate `__HTTP_SECRET__` with `openssl rand -hex 32` and write it only into that file. Do not print it.

These settings are load-bearing. Keep them if you edit the config:

- Listen on `127.0.0.1:5000` only. Auth is at Caddy. A public registry port bypasses it.
- `relativeurls: true` and `http.host` set to `https://__MIRROR_HOST__`. Blob redirects must stay on the public HTTPS name.
- `redirect.disable: true` so clients are not sent away from the mirror.
- `delete.enabled: true` with `proxy.ttl: 168h`. The scheduler only removes expired cache entries when delete is enabled.
- Do not set `storage.cache.blobdescriptor`. The in-memory descriptor cache has served empty blobs after a proxy TTL expiry.
- No `proxy.username` unless the user supplies a Docker Hub token. That account's private repositories would then be anonymously pullable through this mirror. Anonymous Hub pulls share this VPS IP's limit of 100 pulls per 6 hours. Cached blobs do not count again until the tag is rechecked.

`OTEL_TRACES_EXPORTER=none` stops the registry from dialing a local trace collector that is not there.

## Registry binary

Install the newest `distribution` 3.x release that is at least **3.1.2**. Earlier 3.x pull-through caches can store a substituted manifest for a digest-pinned request (CVE-2026-85747).

```bash
curl -fsSL https://api.github.com/repos/distribution/distribution/releases/latest
```

Download `registry_<version>_linux_<arch>.tar.gz` and the matching `.sha256`. The checksum file is the hash alone, not `hash filename`. Check it with `echo "<hash>  <file>" | sha256sum -c -`. The archive contains a single binary named `registry`. Install it to `/usr/local/bin/registry`.

Create system user `registry`, home `/var/lib/docker-registry`, shell `nologin`. That directory is mode `750` and owned by `registry:registry`.

## Auth

Generate a 24-character alphanumeric password. Username `mirror` unless the user chooses another. Store one line file:

```
username=mirror
password=<generated>
```

Path `/etc/distribution/mirror-auth`, mode `600`, owner root. Do not put the password on the status page, in Caddy access logs, or in memory.

Hash it without putting the password on a command line. Read the password from the auth file and pipe it to `caddy hash-password`. It prints a bcrypt string `$2a$14$...`. Write that hash to `/etc/caddy/mirror-auth.caddy`, mode `640` root:caddy:

```
basicauth bcrypt "Docker mirror" {
	mirror <hash>
}
```

On Caddy 2.6.2 the `$` in that hash does not need escaping. Confirm with `caddy validate --adapter caddyfile` before reload.

## Caddy site

Add a site block. Do not enable `encode` on this host. Do not use a `respond <<MARKER` heredoc; Caddy 2.6 treats the body as directives. Use backticks if you need a static body.

```
__MIRROR_HOST__ {
	tls __CERT__ __KEY__
	handle /v2/_catalog* {
		import /etc/caddy/mirror-auth.caddy
		respond "catalog disabled" 403
	}
	handle /v2* {
		import /etc/caddy/mirror-auth.caddy
		reverse_proxy 127.0.0.1:5000 {
			flush_interval -1
			header_up -Authorization
		}
	}
	handle {
		reverse_proxy 127.0.0.1:5001
	}
}
```

`header_up -Authorization` is required. The registry has no local user database; forwarding the client's Basic header makes pulls fail. Do not also set `X-Forwarded-Proto` or `X-Forwarded-Host`. Caddy 2.6 already passes them and warns on the duplicate.

`/v2/_catalog` stays closed after login. The status page is public and must not list cached repositories by name.

Validate, then reload:

```bash
caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
systemctl reload caddy
```

After reload, request every other hostname Caddy already serves.

## Certificate renewal

If the cert comes from acme.sh, replace both paths in `scripts/caddy-install-cert` and install that hook. `acme.sh --install-cert` runs the reload command with no extra arguments, so the paths have to be inside the script. Pass `--ecc` only when the cert directory is `*_ecc`.

```bash
acme.sh --install-cert -d <zone> --ecc \
  --key-file __KEY__ \
  --fullchain-file __CERT__ \
  --reloadcmd /usr/local/sbin/caddy-install-cert
```

The installed key stays mode `640` root:caddy. The full chain stays mode `644`.

## DNS

Create one A record for `__MIRROR_HOST__` to this machine's public IPv4. Do this before any client test that uses the public name. An existing wildcard cert does not require the record for Caddy to load, but clients do.

When the zone is on DNSPod and acme.sh has `SAVED_DP_Id` and `SAVED_DP_Key`, POST `https://dnsapi.cn/Record.Create` with `record_type=A`, `record_line=默认`, and `ttl=600`. TTL 300 returns code 32. Code 1 means success. Code 10 on `Record.List` means the name is empty. Do not print the login token. Query the authoritative nameserver (`host -t A __MIRROR_HOST__ pudding.dnspod.net`) rather than waiting for a recursive cache.

## Start order

1. Install the registry binary, config, and `docker-registry.service`. Start it and test `http://127.0.0.1:5000/v2/` locally before Caddy is changed. Pull `library/hello-world` through that port: the tag manifest, one platform manifest, and one blob must all return 200 and land under `/var/lib/docker-registry`.
2. Start `docker-mirror-status.service` and `docker-registry-prune.timer`.
3. Reload Caddy.
4. A log line `Registry does not implement RepositoryRemover` is expected. Prune deletes repository directories on disk and runs `registry garbage-collect` as user `registry`. It does not use the delete API. Garbage collection as root would leave root-owned files the service cannot replace. The prune script traps exit and starts the registry again.

`https://registry-1.docker.io/v2/` returning 401 means Hub is reachable. The status page treats 200 and 401 as up, and caches that check for 60 seconds so the public page cannot be used to hammer Hub.

## Prove it

Run these and keep the password out of the command output. Read it from `/etc/distribution/mirror-auth` inside a script.

- `GET /v2/` with no login, and with a wrong password: `401` and `WWW-Authenticate: Basic realm="Docker mirror"`.
- `GET /v2/` with the real login: `200` and body `{}`.
- A cached blob with the login: `200`. The same blob with no login: `401`.
- `GET /v2/_catalog` with the login: `403`.
- `GET /`: `200` HTML that contains `__MIRROR_HOST__` and does not contain the password. It should report the local registry up and Docker Hub reachable.
- Each pre-existing Caddy site still returns its previous status.

Then give the user the username, the password, and the auth file path once.

Client usage is login plus an explicit name. `registry-mirrors` does not send this password, so Docker falls back to Docker Hub and the mirror never sees the pull.

```bash
docker login __MIRROR_HOST__
docker pull __MIRROR_HOST__/library/nginx:stable
```

Official images need the `library/` prefix. Other images are `__MIRROR_HOST__/<owner>/<image>:<tag>`.

## Memory

Record the hostname, unit names, listen ports, auth file path, cert paths, cache cap, and that catalog is disabled. Do not record the password or the registry secret.
