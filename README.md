# mcp-fitbit-air

[![tests](https://github.com/arysuri23/mcp-fitbit-air/actions/workflows/ci.yml/badge.svg)](https://github.com/arysuri23/mcp-fitbit-air/actions/workflows/ci.yml)
[![python](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13-blue)](pyproject.toml)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

An MCP server that lets Claude answer questions about your Google Fitbit Air
health data, through the Google Health API.

Ask things like *"How did I sleep this week?"*, *"Is my resting heart rate
trending up?"*, or *"Was my HRV low after Tuesday?"*

**Why another Fitbit server.** Google deprecated the legacy Fitbit Web API in
2026 in favour of the [Google Health API](https://developers.google.com/health/migration),
with support for the old one ending on 30 September. Fitbit MCP servers written
against the legacy API and its OAuth do not carry over. This one was written
during that migration, in summer 2026, against the new API from the start.

## Tools

| Tool | What it does |
|---|---|
| `get_daily_summary` | Day-by-day table: sleep, resting HR, HRV, steps, active zone minutes, SpO2, skin temperature. Start here. |
| `get_metric_series` | One metric over time, daily or intraday. |
| `get_sleep_detail` | Full sleep-stage breakdown for one night. |
| `get_profile_and_devices` | Profile, plus device battery and last sync time. |
| `query_raw` | Escape hatch for any data type the others do not cover. |

Every value carries its unit. Daily results from `get_daily_summary` and
`get_metric_series` also carry a baseline drawn from up to 30 days before the
range you asked for, reported with the sample size it came from — a baseline
with a small `n` is not a settled norm. `baseline_window.trailing_days` says how
much of it genuinely precedes the range; when a request already fills a metric's
API range cap there is no room to reach back, and the response says so rather
than passing off the same days as a comparison.

Nothing is ever silently zero. Days the band recorded nothing come back as
`no_data`, metrics Fitbit has not computed yet as `warming_up`, and failures as
`error` with a remedy. A result that had to be cut short says so in
`truncated`.

## What it looks like

> **You:** How did I sleep this week, and was Tuesday unusual?

Claude calls `get_daily_summary("last week")` and gets back a table where every
value already carries its unit and a baseline, so it can answer the second half
of the question without a follow-up call:

```jsonc
{
  "state": "ok",
  "data": {
    "range": { "start": "2026-08-27", "end": "2026-09-02" },
    "baseline_window": { "start": "2026-07-28", "days": 37, "trailing_days": 30 },
    "days": [
      {
        "date": "2026-09-01",
        "metrics": {
          "sleep_duration": {
            "state": "ok", "value": 431, "unit": "minutes",
            "baseline": { "mean": 447.2, "n": 33 }
          },
          "hrv": {
            "state": "ok", "value": 41.8, "unit": "milliseconds",
            "baseline": { "mean": 63.6, "n": 35 }
          },
          "spo2": {
            // Never reported as zero. The band was off, or has not synced.
            "state": "no_data",
            "message": "No spo2 recorded for 2026-09-01."
          }
        }
      }
    ]
  }
}
```

An HRV of 41.8 against a 35-night mean of 63.6 is a finding. `41.8` on its own
is not, which is why no value is ever returned without its baseline and the
sample size behind it.

## How it works

```mermaid
flowchart TB
    claude["Claude Code / Claude Desktop"]
    claude -- "MCP over stdio" --> server

    subgraph pkg["mcp_fitbit_air"]
        server["<b>server</b><br/>5 tools, one error boundary"]
        dates["<b>dates</b><br/>last week → date range"]
        summary["<b>summary</b><br/>concurrent fan-out, per-day table"]
        baselines["<b>baselines</b><br/>trailing mean + sample size"]
        fetch["<b>fetch</b><br/>filter dialects, one value per day"]
        mapping["<b>mapping</b><br/>metric registry"]
        client["<b>client</b><br/>retry, backoff, bounded pagination"]
        auth["<b>auth</b><br/>silent token refresh"]

        server --> dates
        server --> summary
        summary --> baselines
        summary --> fetch
        fetch --> mapping
        fetch --> client
        client --> auth
    end

    client -- HTTPS --> api[("Google Health API v4")]
```

Each module has one job and is tested on its own. `mapping` is data plus pure
functions, `client` does HTTP and knows nothing about MCP, and `server` defines
tools and delegates. A few decisions shaped the rest:

- **The API was verified before anything was built on it.** A throwaway spike
  probed the live API first, and overturned most of what the plan had assumed:
  filters come in three per-type dialects, and the wrong one returns HTTP 200
  with zero rows rather than an error. [`docs/phase0-findings.md`](docs/phase0-findings.md)
  records what was found; `fetch.build_filter` is the one place that chooses a
  dialect, and its tests pin the exact strings.
- **Four result states, not two.** Every tool returns `ok`, `no_data`,
  `warming_up` or `error`. "The band was off" and "the request failed" are
  different answers, and a model given an empty list cannot tell them apart.
- **Tools are shaped like questions, not endpoints.** Dates are accepted as
  `"last week"` so the model never does date arithmetic, and one
  `get_daily_summary` call fans out to seven metrics concurrently. One metric
  failing never sinks the other six.
- **Auth never happens inside a tool call.** A stdio server cannot open a
  browser mid-request, and anything it printed would corrupt the protocol
  stream. Consent is a separate CLI command; the server only refreshes, behind
  a lock so the fan-out does not refresh the same token seven times.
- **Tests run on real response shapes.** Over 300 tests, 92% line coverage, no
  network. Fixtures are captured from the live API, then scrubbed: identifiers
  replaced, dates shifted, readings swapped for synthetic values of the same
  JSON type.

[`docs/design.md`](docs/design.md) has the full rationale.

## Requirements

- Python 3.11+
- A Fitbit device paired to a Google account
- A Google Cloud project with the Google Health API enabled

## Setup

### 1. Create a Google Cloud project

1. Create a project at [console.cloud.google.com](https://console.cloud.google.com/).
2. Enable the **Google Health API**.
3. Configure the OAuth consent screen (**External**) and add your own Google
   account as a **Test user**.
4. Create an **OAuth client ID** of type **Desktop app**. Note the client ID
   and secret.

> **Publishing status decides how often you re-authenticate.** Google Health
> scopes are *Restricted*. While the app sits in *Testing*, Google expires
> refresh tokens after **7 days**, so `mcp-fitbit-air auth` becomes a weekly
> chore and every tool will start returning an auth error until you run it.
> Moving to *In production* removes that; for personal single-user access there
> is an exception to the usual CASA security assessment.

### 2. Install

```bash
git clone https://github.com/arysuri23/mcp-fitbit-air.git
cd mcp-fitbit-air
python3.11 -m venv .venv && source .venv/bin/activate   # or any 3.11+
pip install -e .
```

Name the interpreter version explicitly. The `python3` on a stock macOS is
3.9, and its bundled pip fails an editable install with a misleading complaint
about setuptools rather than saying the Python is too old.

### 3. Authenticate

```bash
cp .env.example .env
# edit .env and fill in your client ID and secret
mcp-fitbit-air auth
```

A browser opens for consent. The refresh token is written to
`~/.config/mcp-fitbit-air/token.json` with `0600` permissions, and is refreshed
silently until Google expires it — weekly under *Testing* status, see above.

`.env` is gitignored and so is the token. Exported environment variables take
precedence over `.env`, so the `env` block in your MCP client config always
wins.

### 4. Register with Claude

Whichever client you use, give the **absolute path** to the console script
inside your virtualenv. MCP clients do not run your shell profile, so a bare
`mcp-fitbit-air` will usually not be found. `python -m mcp_fitbit_air serve`
works equally well, given the venv's own `python`.

#### Claude Code

```bash
claude mcp add fitbit-air -- /absolute/path/to/mcp-fitbit-air/.venv/bin/mcp-fitbit-air serve
```

Claude Code starts the server with your project directory as its working
directory, so `.env` is found automatically and **no credentials need to go
into any config file**. Confirm with `claude mcp get fitbit-air`, which should
report `Connected`.

The default scope is `local` — private to you, in this project. Add
`--scope user` to make it available in every project, or `--scope project` to
write a committed `.mcp.json` for anyone who clones the repo. A committed
`.mcp.json` must never carry credentials; leave them to each user's `.env`.

#### Claude Desktop and other clients

Add to the client's MCP configuration (for Claude Desktop, this is
`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "fitbit-air": {
      "command": "/absolute/path/to/mcp-fitbit-air/.venv/bin/mcp-fitbit-air",
      "args": ["serve"],
      "env": {
        "FITBIT_MCP_CLIENT_ID": "your-client-id",
        "FITBIT_MCP_CLIENT_SECRET": "your-client-secret"
      }
    }
  }
}
```

The `env` block is needed here because such a client generally launches the
server from somewhere other than the project directory, where `.env` will not
be found. Real environment variables take precedence over `.env` in any case.

Restart the client, then ask: *"Is my Fitbit synced?"*

## Configuration

Set these as environment variables or in a `.env` file at the project root.
Environment variables win where both are present.

| Variable | Required | Default |
|---|---|---|
| `FITBIT_MCP_CLIENT_ID` | yes | — |
| `FITBIT_MCP_CLIENT_SECRET` | yes | — |
| `FITBIT_MCP_TOKEN_PATH` | no | `~/.config/mcp-fitbit-air/token.json` |

## Notes on the data

**Ranges end yesterday.** "Last week" means the seven days ending yesterday.
Today is always partial, and including it skews any comparison against it.
Ask for `"today"` explicitly if you want the partial day.

**Intraday is bucketed.** The band samples heart rate every few seconds — a
single day is tens of thousands of readings, far more than is useful or even
transmittable. `granularity="intraday"` returns time buckets with min, max,
average and count, sized automatically to keep the response readable. Bucket
times are in your own timezone, which the response names, so they line up with
the calendar dates in `range`.

**Intraday can be slow.** A large pull is followed by aggressive server-side
throttling, so an intraday request may sit for a minute or more before
returning. It is not stuck.

**Everything is live.** There is no local database; each call hits the API.

## Troubleshooting

**Every tool says "Run `mcp-fitbit-air auth`."** The refresh token expired or
was revoked. If this happens weekly, the app is still in *Testing* publishing
status — see step 1.

**Tools return `no_data`.** Call `get_profile_and_devices` and check
`lastSyncTime`. A stale sync explains missing data more often than anything
else does.

**HRV or skin temperature says `warming_up`.** These need several nights of
wear before Fitbit computes them. Expected on a new device.

**The client shows no tools.** Check the command path is absolute and points
inside the virtualenv. The server logs to stderr; your client's MCP log will
have the startup error.

## Development

```bash
pip install -e ".[dev]"
pytest                                   # offline, runs against fixtures
ruff check . && mypy                     # lint and type check
python scripts/smoke.py                  # manual, hits the live API
python scripts/smoke.py --skip-intraday  # ...without the slow one
```

The test suite never calls the live API. Fixtures in `tests/fixtures/` are
scrubbed real responses; regenerate them with `scripts/capture_fixtures.py` and
**review the output before committing** — they originate in real health data.

`scripts/smoke.py` exits non-zero if any tool returns an error, so it doubles
as a post-change check that the API still behaves as the fixtures claim.

CI runs the lint, the type check, and the suite on Python 3.11, 3.12 and 3.13
for every push and pull request.

## Design

See [`docs/design.md`](docs/design.md) for the design rationale, and
[`docs/phase0-findings.md`](docs/phase0-findings.md) for the verified API
contract — filter dialects, payload shapes, and the failure modes that
return HTTP 200 with zero rows instead of an error.

## Limitations

- Read-only. No logging of workouts, weight, or food.
- No local storage or caching.
- Single user.
- Built on the Google Health API only. The legacy Fitbit Web API, deprecated
  as of 2026-09-30, is not used.

## License

MIT — see [`LICENSE`](LICENSE).
