<p align="center">
  <img src="assets/duck-usage-meter.svg" width="160" alt="The duck mascot with wide eyes beside a panel of rising green, yellow and orange bars">
</p>

<h1 align="center">codexbar-xfce-genmon</h1>

<p align="center">AI usage limits in the XFCE panel: Codex, Claude, Copilot and OpenRouter.</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3%20stdlib%20only-3776AB?logo=python&logoColor=white" alt="Python 3, standard library only">
  <img src="https://img.shields.io/badge/bash-entrypoint-4EAA25?logo=gnubash&logoColor=white" alt="Bash entrypoint">
  <a href="https://docs.xfce.org/panel-plugins/xfce4-genmon-plugin/start"><img src="https://img.shields.io/badge/xfce-genmon%20plugin-2284F2?logo=xfce&logoColor=white" alt="XFCE Generic Monitor plugin"></a>
  <img src="https://img.shields.io/badge/sources-Codex%20%C2%B7%20Claude%20%C2%B7%20Copilot%20%C2%B7%20OpenRouter-00205b" alt="Sources: Codex, Claude, Copilot, OpenRouter">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-00205b" alt="Licence: MIT"></a>
  <a href="https://github.com/finerbrighterlighter/codexbar-xfce-genmon/commits"><img src="https://img.shields.io/github/last-commit/finerbrighterlighter/codexbar-xfce-genmon" alt="Last commit"></a>
</p>


codexbar-xfce-genmon is a script for the XFCE Generic Monitor (genmon) plugin. It shows AI usage limits in the XFCE panel. It needs only Python 3 (standard library) and Bash.

## Features

| Feature | What it does |
|---|---|
| Providers | The script reads OpenAI Codex, Anthropic Claude, GitHub Copilot (AI credits) and OpenRouter (credits). Each provider is optional. You can show any combination. |
| Bar per window | Each rate-limit window has a bar. A `│` cursor marks the elapsed time. The text after the bar shows `used · elapsed · resets`. |
| Pace and ETA | Each window shows `↑`, `→` or `↓`. These mean faster than, equal to, or slower than an even pace. The window then shows `lasts` or a time such as `empty in 2h 30m`. |
| Claude scoped limits | The script reads Claude data from the `limits[]` array. A weekly limit for one model, such as `Fable (7d)`, gets its own row. This row counts toward the panel color. At 90% or more, the panel text gets `⚠Fable`. |
| Codex window labels | The labels come from the API (`5-hour`, `7-day`, `30-day`, …). The script hides each window that the API does not return. |
| Backoff | After HTTP 429 or another API error, the script waits before it calls that provider again. The wait starts at 60 s and doubles up to 1 h. On HTTP 429, the script honors `Retry-After`, up to 24 h. During the wait, the script shows cached data. The wait continues when genmon runs the script again. |
| Alerts | `notify-send` sends one alert when a window crosses 80, 90 or 100%. You can change these thresholds. The alert arms again when the window resets. |
| Popup | A click on the panel item shows a usage summary as a desktop notification. In a terminal, `--popup` prints the summary. |

## Files

| File | Purpose |
|---|---|
| `codexbar-xfce-genmon` | Bash entrypoint (flag parsing) for genmon |
| `codexbar_xfce_genmon.py` | Fetch, cache, backoff, formatting, alerts |
| `copilot.conf.example` | Template for `copilot.conf` |
| `openrouter.conf.example` | Template for `openrouter.conf` |
| `assets/duck-usage-meter.svg` | README header image |

`copilot.conf` and `openrouter.conf` hold secrets. Git ignores both files.

## Install

1. Install `xfce4-genmon-plugin`.
2. Add a **Generic Monitor** item to the panel.
3. Clone this repo.
4. Optional: symlink the entrypoint into a folder on your PATH:
   ```bash
   ln -sf "$(pwd)/codexbar-xfce-genmon" ~/.local/bin/codexbar-xfce-genmon
   ```
5. Set the genmon command. See [Panel command](#panel-command).
6. Set the genmon refresh period to 30–60 s.
7. Optional: install `libnotify` (`notify-send`) for alerts and the click popup.

## Provider setup

The script always tries Codex and Claude. It turns on Copilot and OpenRouter when their config file exists. It looks for each config file in the **repo directory first**. Then it looks in `~/.config/codexbar-xfce-genmon/`.

### Codex

Run `codex login`. The script reads the credentials from `~/.codex/auth.json` and never writes to that file. The script never refreshes an expired token. A refresh would rotate the refresh token that the codex CLI holds. Until the next `codex` run refreshes the token, the script shows the last cached data.

### Claude

The script reads the credentials from the first of these files that exists:

| Order | File | Written by |
|---|---|---|
| 1 | `~/.claude/.credentials.json` | Claude Code (`claude`). No extra setup. |
| 2 | `~/.config/claude-usage-bar/credentials.json` | The claude-usage-bar app |
| 3 | `~/.config/claude-usage-bar/token` | Legacy plain access token |

The script never writes to these files. It never refreshes an expired token. A refresh would rotate the refresh token that Claude Code holds. Until the next `claude` run refreshes the token, the script shows the last cached data.

### GitHub Copilot

1. Open <https://github.com/settings/personal-access-tokens>.
2. Create a **fine-grained** token with *User permissions → Plan: Read-only*. The token needs no repo access.
3. Create the config file:
   ```bash
   cp copilot.conf.example copilot.conf && chmod 600 copilot.conf
   # set GITHUB_TOKEN=...
   ```
4. Check the result: `./codexbar-xfce-genmon --popup --model=copilot`

The script gets usage, quota and reset date from `copilot_internal/user`. Copilot clients use this undocumented endpoint to check the quota. Thus the numbers agree with the limits that Copilot enforces. If this endpoint fails, the script uses the billing usage summary. It reads AI credits first, then legacy premium requests. In this case, `COPILOT_QUOTA` gives the quota.

### OpenRouter

1. Create a key at <https://openrouter.ai/settings/keys>.
2. Create the config file:
   ```bash
   cp openrouter.conf.example openrouter.conf && chmod 600 openrouter.conf
   # set OPENROUTER_API_KEY=sk-or-v1-...
   ```
3. Check the result: `./codexbar-xfce-genmon --popup --model=openrouter`

The script calls two endpoints:

| Endpoint | Data |
|---|---|
| `GET /api/v1/key` | Spend, limits, free-model requests |
| `GET /api/v1/credits` | Balance |

If `/credits` returns 403, the balance shows as unavailable. The script still shows the key data. The script never caches or shows the `label` field of the key.

## Panel command

```bash
codexbar-xfce-genmon                         # rotate through all active modes (default)
codexbar-xfce-genmon combined                # all sources in one line
codexbar-xfce-genmon --model=claude          # one source (repeatable: --model=codex --model=claude)
codexbar-xfce-genmon claude:5h --no-icon     # fixed mode, no icon
codexbar-xfce-genmon --popup                 # print the popup summary and exit
```

`--model=` accepts `codex`, `claude`, `copilot` and `openrouter`. The legacy flags below still work:

| Legacy flag | Same as |
|---|---|
| `--source=codex` or `--codex-only` | `--model=codex` |
| `--source=claude` or `--claude-only` | `--model=claude` |
| `--source=both` | `--model=codex --model=claude` |
| `--copilot-only` | `--model=copilot` |

### Modes

| Mode | Panel text |
|---|---|
| `combined` | `CL ▂▆█  CX ▂  CP ▂  OR $1.4` (gauge, default) / `CX 88% · CL 96% ⚠Fable · CP 1279/1500 · OR $7.86 · 4h 35m` (`CODEXBAR_XFCE_PANEL_STYLE=text`) |
| `codex:remaining` / `codex:used` | `[CX] 58% left · 2h 14m` / `[CX] 42% used · 2h 14m` |
| `codex:weekly` / `codex:combined` / `codex:credits` | `[CX] W 83% left · 4d 6h` / `[CX] S 58% · W 83%` / `[CX] L 120-180 · C 40-60` |
| `claude:5h` / `claude:7d` | `[CL] 96% left · 4h 35m` / `[CL] W 23% left · 13h 25m` |
| `claude:opus` / `claude:sonnet` / `claude:extra` | legacy per-model and extra-usage views |
| `copilot:usage` | `[CP] 93% left · 28d` |
| `openrouter:balance` | `[OR] $7.86` |
| `rotate` | cycles through the modes in `CODEXBAR_XFCE_ROTATE_MODES` |

### Gauge style of `combined`

The gauge style is the default style of `combined`. Each provider shows a label, then one block glyph per window. Each glyph shows the **used** percentage of its window. The glyphs go from `▁` (0%) to `█` (100%). Any use shows at least `▂`.

| Label | Glyphs or value |
|---|---|
| `CL` | 5-hour, 7-day, then each scoped limit (such as Fable) |
| `CX` | Each window that the plan has. The Go plan has only the 30-day window. |
| `CP` | The monthly quota |
| `OR` | The balance, such as `$7.9`. From $10, the balance shows in whole dollars. When the runway at the month average drops below 30 days, the text becomes `$7.9 · 9d`. |

The percentage of each glyph sets the color of that glyph. The worst window of a provider sets the color of its label.

#### Idle providers

The gauge hides idle providers. An idle provider has no recent **activity**. The gauge shows a provider only when one of these conditions is true:

- The used value of a window rose in the last `CODEXBAR_XFCE_ACTIVE_HOURS` hours (default 6). For OpenRouter, the total usage counts as this value.
- A window is at least `CODEXBAR_XFCE_SHOW_AT_PCT`% used (default 80).
- For OpenRouter only: today's spend (`usage_daily`) is above zero.
- For OpenRouter only: the balance is below `CODEXBAR_XFCE_OPENROUTER_MIN_BALANCE`.
- For OpenRouter only: the balance is unknown (the gauge shows `$?`).
- For OpenRouter only: the key has a limit, and the key is at least `CODEXBAR_XFCE_SHOW_AT_PCT`% used.

The script records activity in `~/.cache/codexbar-xfce-genmon/activity.json`. On each panel run, it compares the fresh data with the data from the last run. These changes do not count as activity:

- A drop in usage (a window reset)
- Stale data
- Data from a provider that is in backoff

A provider that the script sees for the first time starts as idle.

#### Gauge states and tooltip legend

| Panel text | Meaning |
|---|---|
| `AI ✓` | The gauge hides all providers. |
| `CL!` in red | That provider failed. The gauge never hides a failed provider. |

The tooltip shows the reset times. The first tooltip line is a legend. It names the glyphs on the panel and the hidden providers. An example: `bars = % used · CL 5h 7d Fable · hidden: CX CP OR (idle >6h)`.

### Text style of `combined`

Set `CODEXBAR_XFCE_PANEL_STYLE=text` to get the text style.

| Part | Text |
|---|---|
| `CX`, `CL` | The remaining percentage of the first window |
| `CP` | Remaining / quota |
| `OR` | The balance |
| Time at the end | The nearest reset |

### Status markers

| Marker | Meaning |
|---|---|
| Trailing `~` | Some data is stale. |
| `[CX!]` / `[CL!]` / `[CP!]` / `[OR!]` | That provider failed to load. |
| Trailing `OR!` in text-style `combined` | OpenRouter failed to load. |
| `W n/a` in `codex:weekly` / `codex:combined` | The Codex plan has no weekly window, such as the Go plan. |

### Panel color

Outside the gauge, the panel color is the worse of two signals:

| Signal | Colors |
|---|---|
| The highest used percentage across all windows | green < 50 ≤ yellow < 75 ≤ orange < 90 ≤ red |
| The OpenRouter balance | orange below `CODEXBAR_XFCE_OPENROUTER_MIN_BALANCE`, red below $0.50 |

### Tooltip

This is real output with changed values:

```
bars = % used · CL 5h 7d Fable · CX 30d · CP mo
Go (Codex)
30-day       █░│░░░░░░░   12% used ·  21% elapsed · resets 23d 16h · ↓ lasts
Credits      local 0, cloud 0

Claude
5-hour       │░░░░░░░░░    4% used ·   8% elapsed · resets 4h 35m · → lasts
7-day        ████████░│   77% used ·  92% elapsed · resets 13h 25m · ↓ lasts
Fable (7d)   █████████│  100% used ·  92% elapsed · resets 13h 25m
Claude Data Age  cached 1m · retry 21:44 (429)

GitHub Copilot
Monthly      │░░░░░░░░░    7% used ·   8% elapsed · resets 28d · → lasts

OpenRouter
Balance      $7.77 left · ~321 days at $0.02/day (month avg)
Bought       spent $17.23 of $25.00 bought
Spend        today $0.00 · week $0.20 · month $0.02
Free reqs    0/1000 today

mode: combined
```

The last line (`mode: combined`) is the footer. The footer is dim and in italics. It is always the last line, below all error rows.

Some rows appear only when the API returns data for them:

| Row | Provider |
|---|---|
| `Key cap` | OpenRouter. This is the only OpenRouter row with a bar. |
| `Review` | Codex (code review) |
| `Opus (7d)` / `Sonnet (7d)` / `Extra` | Claude |

An error or a backoff can make the script show cached data. Then a `… Data Age` row shows the age of the data and the time of the next retry.

### Popup

A click on the panel item runs `codexbar-xfce-genmon popup <mode>`. Without a terminal, the script shows the summary as a `notify-send` notification. In a terminal, the script prints the summary. This is real output with changed values:

```
Codex
────────────────────────────────────────────────────────
  30-day       ██░░│░░░░░░░░░░░░░░░   12% used  ·  21% elapsed · resets 23d 16h · ↓ lasts
  Credits      local 0  ·  cloud 0

Claude
────────────────────────────────────────────────────────
  5-hour       █│░░░░░░░░░░░░░░░░░░    4% used  ·   8% elapsed · resets 4h 35m · → lasts
  7-day        ███████████████░░░│░   77% used  ·  92% elapsed · resets 13h 25m · ↓ lasts
  Fable (7d)   ██████████████████│█  FULL       ·  92% elapsed · resets 13h 25m

GitHub Copilot
────────────────────────────────────────────────────────
  Monthly      █│░░░░░░░░░░░░░░░░░░    7% used  ·   8% elapsed · resets 28d · → lasts

OpenRouter
────────────────────────────────────────────────────────
  Balance      $7.77 left · ~321 days at $0.02/day (month avg)
  Bought       spent $17.23 of $25.00 bought
  Spend        today $0.00 · week $0.20 · month $0.02
  Free reqs    0/1000 today
```

How to read a row: the bar fills to the **used** value. The `│` cursor marks the **elapsed** time in the window. The row shows no pace in these cases:

- Nothing is used.
- The limit is full.
- The window has no reset time.

## Environment variables

| Variable | Default | Meaning |
|---|---|---|
| `CODEXBAR_XFCE_MODELS` | all configured | Comma list of `codex,claude,copilot,openrouter`. `--model=` sets this variable. |
| `CODEXBAR_XFCE_SOURCE` | — | Legacy: `codex` / `claude` / `both` |
| `CODEXBAR_XFCE_ROTATE_SECONDS` | `15` | Seconds per mode in `rotate` |
| `CODEXBAR_XFCE_ROTATE_MODES` | all active modes + `combined` | Comma list of the modes that `rotate` shows |
| `CODEXBAR_XFCE_SHOW_ICON` | `1` | `0` hides the icon. This is the same as `--no-icon`. |
| `CODEXBAR_XFCE_PANEL_STYLE` | `gauge` | Panel text of `combined`: `gauge` (one block glyph per window) or `text` (percentages and nearest reset) |
| `CODEXBAR_XFCE_HIDE_IDLE` | `1` | `0` keeps idle providers in the gauge. |
| `CODEXBAR_XFCE_ACTIVE_HOURS` | `6` | Hours that the gauge shows a provider after its usage last rose |
| `CODEXBAR_XFCE_SHOW_AT_PCT` | `80` | The gauge always shows a provider with a window at or above this % used. |
| `CODEXBAR_XFCE_ICON_CLICK` / `CODEXBAR_XFCE_TEXT_CLICK` | popup command | Command for a click on the icon / text |
| `CODEXBAR_XFCE_COLOR_LOW` / `_MID` / `_HIGH` / `_CRITICAL` | `#98c379` / `#e5c07b` / `#d19a66` / `#e06c75` | Status colors |
| `CODEXBAR_XFCE_COLOR_MUTED` | `#7f848e` | Dim color for the tooltip footer (mode / rotate interval) |
| `CODEXBAR_XFCE_COPILOT_TOKEN` | from `copilot.conf` | Replaces the GitHub token |
| `CODEXBAR_XFCE_COPILOT_QUOTA` | `1500` | Fallback quota. The script uses it only when the quota endpoint of Copilot is not available. |
| `CODEXBAR_XFCE_OPENROUTER_MIN_BALANCE` | `2` | USD balance below which `OR` turns orange and the gauge always shows it. **An explicit value** also turns on a low-balance alert, once a day. |
| `CODEXBAR_XFCE_ALERT_THRESHOLDS` | `80,90,100` | Alert thresholds in %. An empty string turns off alerts. |
| `CODEXBAR_XFCE_ICON_<MODE>` | theme icon names | Icon for each mode. `<MODE>` is one of `REMAINING`, `USED`, `WEEKLY`, `COMBINED`, `CREDITS`, `CLAUDE_5H`, `CLAUDE_7D`, `CLAUDE_OPUS`, `CLAUDE_SONNET`, `CLAUDE_EXTRA`, `COPILOT`, `OPENROUTER`, `BOTH_COMBINED`, `ROTATE` |

## Caching, backoff and alerts

The script keeps all state in `~/.cache/codexbar-xfce-genmon/`:

| File | Contents |
|---|---|
| `usage.json`, `claude_usage.json`, `copilot_usage.json`, `openrouter_usage.json` | The last API responses. A response is fresh for 5 min (`CACHE_TTL`). This interval keeps Claude's oauth/usage endpoint clear of 429s. After 5 min, the script shows the response as stale for up to 7 days. |
| `<provider>_backoff.json` | `{blocked_until, reason, interval}` while a provider is in backoff |
| `alerts.json` | The highest alert threshold that the script sent for each `provider:window:reset` |
| `codex_inactive.json` | `{since, recheck_at, reason}` while the script counts Codex as unsubscribed |

### Backoff

After an API error, the wait starts at 60 s and doubles up to 1 h. On HTTP 429, the script honors a longer `Retry-After`, up to 24 h. A shorter `Retry-After`, such as `0`, does not make the wait shorter. During the wait, the script sends no request to that provider. A network outage alone does not start a backoff. A successful fetch clears the backoff.

### Unsubscribed Codex

The usage API can refuse a token that has not expired (HTTP 401/403). The API can also answer without a usage window. In both cases, the script hides Codex from the panel and the tooltip and shows no error. The script asks again once a day (`INACTIVE_RECHECK`). Thus a new subscription brings Codex back automatically. To check sooner, delete `codex_inactive.json`.

### Alerts

The script sends alerts only on panel runs, never from `popup`. An example alert: `Claude 7-day 90% used · resets 13h 48m`. At 100%, the alert has the urgency `critical`. If `notify-send` is missing or fails, the script ignores it.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `[CX!]` / `Codex Error` | Run `codex login`. |
| `[CL!]` / `No Claude credentials found` | Run `claude` once, or sign in with claude-usage-bar. |
| `… Data Age  cached 5m · retry 21:43 (429)` | The API rate-limited the script. The script retries automatically at the time shown. |
| `GitHub API HTTP 401` / `403` | The token expired or does not have *Plan: Read-only*. Create a new token. |
| `OpenRouter … (401)` | `OPENROUTER_API_KEY` in `openrouter.conf` is wrong or incomplete. Correct it. Then delete `~/.cache/codexbar-xfce-genmon/openrouter_backoff.json`, or wait for the retry time shown (up to 1 h). |
| OpenRouter `Balance  unavailable (403)` | The key cannot read `/credits`. The script still shows spend and limits. |
| Too many notifications, or none | Change `CODEXBAR_XFCE_ALERT_THRESHOLDS` (empty = off). Make sure that `notify-send` is installed. |
| Other problems | Run the script in a terminal to see the error: `./codexbar-xfce-genmon combined --no-icon` |

To force a refresh, delete the related `*_usage.json` and `*_backoff.json` files from `~/.cache/codexbar-xfce-genmon/`.

## Credits

| Work | Licence |
|---|---|
| Duck mascot (`assets/duck-usage-meter.svg`), from the [duck-mascot](https://github.com/finerbrighterlighter/duck-mascot) kit | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
