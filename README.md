# docker-hub-mirror

Grok skill for installing a Docker Hub pull-through mirror on a Debian host that already runs Caddy. The registry listens on localhost. Caddy terminates TLS, requires login for pulls, and serves a public status page.

## Install

Add this marketplace, then install the plugin:

```bash
grok plugin marketplace add yangjinlongpk/docker-hub-mirror
grok plugin install docker-hub-mirror --trust
```

Or copy `plugins/docker-hub-mirror/skills/docker-hub-mirror` to `~/.grok/skills/docker-hub-mirror`.

Use it with `/docker-hub-mirror`.
