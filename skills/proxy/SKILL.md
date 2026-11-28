---
name: proxy
description: Route requests through the proxy6 proxies owned by this server without ever reading the proxy6 API key or the proxy login/password. Use whenever the user wants traffic to leave from another IP or country ("через прокси", "смени IP", "покажи сайт как из US", "проксируй запрос", "проверь с NL-адреса"), needs to dodge geo-blocks or rate limits, or asks about proxy6 balance, buying, prolonging or checking proxies.
---

# Proxy (px6)

`px6` is a CLI on this server that talks to the proxy6 API for you. It keeps the
API key and the per-proxy credentials inside its own process: **they are never
printed**, so you never need `sops` and never see a login, a password or a key.

Everything the agent sees is an id, a country code and a local address:

```
socks5h://127.0.0.1:7891
```

The CLI itself ships with this skill as `scripts/px6`; `~/.local/bin/px6` is a
symlink to it, so the whole skill is one directory and can be copied as is.

## Do this

```sh
px6 list                 # active proxies: id, cc, host:port, type, paid-until
px6 use us               # pick the US proxy with the longest time left, start relay
px6 test                 # prove it works: prints the exit IP
px6 off                  # stop the relay
```

`px6 use` takes a country code (`us nl ee pl ...`), a proxy id, or `best`
(the active proxy with the longest time left). The relay always lands on
`127.0.0.1:7891`, so once `px6 use` succeeded you can hardcode it.

Route one request:

```sh
curl -s -x socks5h://127.0.0.1:7891 https://api.ipify.org
```

Route a whole shell command:

```sh
source <(px6 env) && curl -s https://api.ipify.org
```

`px6 env` prints `ALL_PROXY/HTTP(S)_PROXY` exports plus `NO_PROXY` for localhost.
`source <(...)` keeps the agent's real shell untouched; if the process is not a
shell, pass the proxy explicitly.

Python needs PySocks for `socks5h://`; if it is missing, use `pycurl`,
`curl` in a subshell, or `requests` with an `HTTPAdapter` — do not install
anything just for this.

## Other commands

```sh
px6 current              # is the relay up, on which proxy
px6 check <id|cc>        # proxy6's own liveness check
px6 balance              # money left on the account
px6 countries --version 4
px6 buy --country us --count 1 --period 7     # spends real money — ask first
px6 prolong 12345,12346 --period 7            # spends real money — ask first
px6 delete 12345 --yes                        # irreversible — ask first
```

## Rules

- Never run `sops` for proxy6, never call the proxy6 API directly, never ask the
  user for the key or for `user:pass`. `px6` is the only door.
- `px6 buy`, `px6 prolong`, `px6 delete` and `px6 bind` change the account: state
  the price or the effect first and wait for an explicit "go".
- Do not print the relay's upstream host:port as if it were usable — it is not,
  it needs credentials. Always hand over `socks5h://127.0.0.1:7891`.
- Advertise the exit country, not the proxy identity: "идём из US", not the host.
- One relay at a time. Switching country is `px6 use <cc>` again — it restarts
  the same port. Concurrent requests to different countries need
  `px6 use us` in one shell, then `px6 use nl` after the first finishes.

## When it fails

```sh
px6 test                 # relay alive? upstream alive?
px6 current              # which proxy, which pid
tail -5 ~/.cache/px6/relay.log
px6 check <id>           # proxy6 says dead → px6 use <cc> again to pick another
```

- "сначала px6 use <id|xx>" — no relay; run `px6 use`.
- `exit ip` is not what you expected → the country pool has several proxies;
  `px6 use <id>` pins the exact one from `px6 list`.
- Relay died after a reboot or a long pause — just `px6 use <cc>` again; state is
  in `~/.cache/px6/current.json`.

## How it works, so you can explain it

`px6` pulls the proxy list from `px6.link`, picks one, and starts a local SOCKS5
listener on `127.0.0.1:7891` that authenticates upstream on every connection with
the proxy's own login/password. The client side of that listener is
authentication-free and bound to loopback, so credentials never leave the
process and never appear in a URL, a log line or `ps`.
