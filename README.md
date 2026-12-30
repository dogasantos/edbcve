<div align="center">

# edbcve

**Look up any CVE and get its public exploits from Exploit-DB, as plain JSON.**

[![Update dataset](https://github.com/dogasantos/edbcve/actions/workflows/update.yaml/badge.svg)](https://github.com/dogasantos/edbcve/actions/workflows/update.yaml)
[![Latest release](https://img.shields.io/github/v/release/dogasantos/edbcve?label=release)](https://github.com/dogasantos/edbcve/releases/latest)
[![CVEs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdogasantos%2Fedbcve%2Fmain%2Fdata%2Fstats.json&query=%24.total_cves&label=CVEs)](data/stats.json)

[Quick start](#quick-start) · [Files](#files) · [Schema](#schema) · [Latest exploits](#latest-exploits) · [Run it yourself](#run-it-yourself)

</div>

<!-- summary:start -->
| CVEs covered | Exploits with a CVE | Verified by Exploit-DB | CVE years |
|:---:|:---:|:---:|:---:|
| **28,160** | **30,250** | **76%** | **1999–2026** |

<sub>Data last changed on 2026-12-30.</sub>
<!-- summary:end -->

<img alt="Column chart of CVEs with a public exploit in Exploit-DB, by CVE year. The counts are in data/stats.json." src="assets/cves-by-year.svg" width="100%">

Exploit-DB publishes its index as a CSV keyed by exploit. This repository turns that index around and keys it by CVE. A GitHub Action checks the source every day at 02:00 UTC and publishes a release when the CVE data changes.

## Quick start

Check one CVE from the shell:

```bash
curl -s https://raw.githubusercontent.com/dogasantos/edbcve/main/data/2021.json |
  jq '.cves["CVE-2021-44228"].exploits[] | {date, description, url: .urls[0]}'
```

From Python, with no dependencies:

```python
import json
from urllib.request import urlopen

URL = "https://github.com/dogasantos/edbcve/releases/latest/download/exploitdb_cves.json"
cves = json.load(urlopen(URL))["cves"]

entry = cves.get("CVE-2021-44228")
if entry:
    for exploit in entry["exploits"]:
        print(exploit["date"], exploit["description"], exploit["urls"][0])
```

<details>
<summary>n8n Code node</summary>

Fetch `exploitdb_cves.json` once with an HTTP Request node named `Fetch Exploit-DB JSON`, then look up each item:

```javascript
const { cves } = $('Fetch Exploit-DB JSON').first().json;

return $input.all().map(({ json }) => ({
  json: { ...json, exploits: cves[json.cve_id]?.exploits ?? [] },
}));
```

</details>

## Files

| File | CVE years | Where |
|---|---|---|
| `exploitdb_cves.json` | Current year and the 10 before it | [Repository](exploitdb_cves.json), [release](https://github.com/dogasantos/edbcve/releases/latest/download/exploitdb_cves.json) |
| `data/<year>.json` | One year per file | [Repository](data) |
| `data/stats.json` | Counts by year, type and platform | [Repository](data/stats.json) |
| `exploitdb_cves_all.json.gz` | All | [Release](https://github.com/dogasantos/edbcve/releases/latest/download/exploitdb_cves_all.json.gz) |
| `exploitdb_cves.csv` | All, one row per CVE and exploit pair | [Release](https://github.com/dogasantos/edbcve/releases/latest/download/exploitdb_cves.csv) |

Each release also has a `SHA256SUMS` file, and its notes list the CVEs that were added.

## Schema

Every JSON data file has a `cves` object keyed by CVE ID:

```json
{
  "CVE-2021-44228": {
    "cve_id": "CVE-2021-44228",
    "exploit_count": 3,
    "exploits": [{ "edb_id": "50592", "...": "..." }]
  }
}
```

Exploits keep the order of the Exploit-DB CSV. Missing text values are empty strings.

These fields are in every JSON data file:

| Field | Type | Content |
|---|---|---|
| `edb_id` | string | Exploit-DB ID |
| `description` | string | Exploit title |
| `date` | string | Publication date, `YYYY-MM-DD` |
| `author` | string | Exploit author |
| `type` | string | `webapps`, `remote`, `local`, `dos` or `hardware` |
| `platform` | string | Target platform, such as `php` or `windows` |
| `port` | string | Target port |
| `file` | string | Path in the [Exploit-DB repository](https://gitlab.com/exploit-database/exploitdb) |
| `urls` | string array | Exploit-DB page |

`data/<year>.json` and `exploitdb_cves_all.json.gz` also have:

| Field | Type | Content |
|---|---|---|
| `date_added`, `date_updated` | string | When Exploit-DB added and last edited the entry |
| `verified` | boolean | Exploit-DB marked the exploit as verified |
| `tags` | string array | Exploit-DB tags |
| `aliases` | string | Other names for the exploit |
| `references` | string array | Other advisory IDs, such as OSVDB or ZDI |
| `application_url` | string | Vulnerable application download |
| `source_url` | string | Original publication |

In the `metadata` of `exploitdb_cves.json`, `total_exploits` counts CVE and exploit pairs, so an exploit that covers two CVEs counts twice. `generated_at` is the time the data last changed.

> [!NOTE]
> A CVE that is absent here can still have a public exploit elsewhere. Exploit-DB is the only source, and an exploit appears only when Exploit-DB links it to a CVE.

## Latest exploits

<!-- latest:start -->
| Added | CVE | Exploit | Type | Platform |
|---|---|---|---|---|
| 2026-11-11 | CVE-2026-59726 | [Ruflo MCP Bridge 3.16.2 - 'RufRoot' Unauthenticated Remote Code Execution (RCE)](https://www.exploit-db.com/exploits/52705) | remote | python |
| 2026-10-22 | CVE-2026-109618 +1 | [PHP &gt; 5.4 - 'PHP2Shell' Remote Code Execution (RCE)](https://www.exploit-db.com/exploits/52704) | remote | php |
| 2026-10-21 | CVE-2026-18963 | [Keycloak 26.7.2 - Unauthenticated Account Takeover](https://www.exploit-db.com/exploits/52699) | webapps | multiple |
| 2026-10-21 | CVE-2024-26503 | [GUnet Open eClass 3.15 - Remote Code Execution (RCE)](https://www.exploit-db.com/exploits/52698) | webapps | multiple |
| 2026-10-01 | CVE-2026-87902 | [WordPress 7.0.2 - Directory Traversal](https://www.exploit-db.com/exploits/52690) | webapps | multiple |
| 2026-10-01 | CVE-2026-100885 | [Krayin CRM 2.2.4 - Insecure Direct Object Reference (IDOR)](https://www.exploit-db.com/exploits/52687) | webapps | multiple |
| 2026-10-01 | CVE-2026-69137 | [SuiteCRM 8.10.1 - Authenticated Server-Side Request Forgery (SSRF)](https://www.exploit-db.com/exploits/52686) | webapps | multiple |
| 2026-10-01 | CVE-2026-40297 | [InvoicePlane 1.7.1 - Remote Code Execution (RCE)](https://www.exploit-db.com/exploits/52685) | webapps | multiple |
| 2026-09-30 | CVE-2026-67279 +1 | [MikroTik RouterOS 6.0.0/6.49.21/7.0.0/7.23.4/7.24/7.24.2 - Remote Code Execution (RCE)](https://www.exploit-db.com/exploits/52683) | remote | multiple |
| 2026-09-11 | CVE-2026-80428 | [ILIAS &lt; 9.22 / 10.0 &lt; 10.10 / 11.0 &lt; 11.3 - 'Shibboleth' Unauthenticated PHP Object Injection / Remote Code Execution (RCE)](https://www.exploit-db.com/exploits/52682) | remote | multiple |
<!-- latest:end -->

## Run it yourself

You need Python 3.10 or later. There is nothing to install.

```bash
git clone --depth 1 https://github.com/dogasantos/edbcve.git
cd edbcve
python3 process_exploitdb.py --dist dist
```

`--dist` also writes the release files. Use `--source` to read a local CSV and `--root` to write somewhere else. The script stops without writing when the source has lost more than 10% of its exploits since the last run, which usually means a truncated download. `--force` skips that check.

Run the tests with `python3 -m unittest discover tests`.

## Credits

The data comes from [Exploit-DB](https://www.exploit-db.com/), maintained by OffSec. Exploit authors are credited in the `author` field. This project is independent of both.
