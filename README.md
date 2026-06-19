# explora

A dependency-free PHP CLI for **Autonomous System lookups** — query an IP, CIDR,
ASN, or domain and get registration and routing data from **official sources only**.

- **IANA RDAP Bootstrap** routes each query to the authoritative RIR.
- **RDAP** (RFC 9082 / 9083), the IETF successor to WHOIS, returns registration data
  from ARIN, RIPE NCC, APNIC, LACNIC, or AFRINIC.
- **RIPEstat** (RIPE NCC / RIS) provides BGP routing data: the origin ASN of an
  IP/CIDR and every prefix announced by an ASN.

No API keys, no third-party aggregators, no Composer dependencies.

## Features

- Auto-detects the target type: IPv4, IPv6, CIDR (v4/v6), ASN (`AS15169` or `15169`), or domain.
- **IP / CIDR → origin ASN** and the announced BGP prefix.
- **ASN → all announced prefixes**, IPv4 and IPv6.
- Domain targets are resolved (A/AAAA) and each address is looked up.
- Multiple targets per invocation; reliable exit codes for scripting.
- `--json` for structured output, `--raw` for the underlying RDAP object.
- Retries transient HTTP errors (network, 429, 5xx); caches the IANA bootstrap for 24h.

## Requirements

- PHP 8.0+ (CLI)
- `ext-curl` recommended (falls back to a TLS stream wrapper)
- `ext-json` (bundled with PHP)

## Installation

```bash
git clone https://github.com/<you>/explora.git
cd explora
chmod +x explora
# optional: put it on your PATH
sudo ln -s "$PWD/explora" /usr/local/bin/explora
```

Or via Composer:

```bash
composer global require <vendor>/explora
```

### Windows

PHP from winget may ship without an active `php.ini`. Enable `openssl` and `curl`,
then run with `php explora <target>`. See the FAQ in the wiki for a ready-made
`php.ini` and a Windows CA bundle exported from the system certificate store.

## Usage

```text
explora [options] <target> [<target> ...]

Targets : IPv4 | IPv6 | CIDR | ASN | domain
Options :
  --json         Structured JSON output
  --raw          Raw RDAP response (single target)
  --no-prefixes  For ASNs, do not list announced prefixes
  --no-color     Disable ANSI colors
  --no-cache     Ignore the local IANA bootstrap cache
  -h, --help     Show help
```

### Examples

```bash
explora 8.8.8.8
explora 8.8.8.0/24
explora AS15169
explora google.com 1.1.1.1 AS13335
explora --json 8.8.8.8 | jq .
```

Looking up an IP shows the registry holder **and** the BGP origin AS:

```text
▸ 8.8.8.8 (ipv4)
  IP          8.8.8.8
  Origin AS   AS15169 (GOOGLE)
  BGP prefix  8.8.8.0/24
  Network     GOGL
  Holder      Google LLC
  Block       8.8.8.0/24
  Range       8.8.8.0 – 8.8.8.255
  RIR         ARIN
  Source      https://rdap.arin.net/registry/ip/8.8.8.8
```

## Data sources

| Data | Source |
|------|--------|
| Authoritative RIR routing | IANA RDAP Bootstrap (`data.iana.org/rdap`) |
| IP / CIDR / ASN registration | RDAP of the authoritative RIR (RFC 9082/9083) |
| Origin ASN and announced prefixes | RIPEstat (RIPE NCC / RIS), observed BGP |

> **Note.** The origin ASN of an IP and the prefixes of an ASN are *routing* data,
> not registry data — RDAP does not provide them. They are sourced from RIPEstat,
> RIPE NCC's official data API. The registry **holder** of a prefix may differ from
> its BGP **origin AS** (e.g. `1.1.1.0/24` is held by APNIC but announced by AS13335).

## Exit codes

- `0` — all targets resolved successfully
- `1` — at least one target failed, or invalid invocation

## License

[MIT](LICENSE)
