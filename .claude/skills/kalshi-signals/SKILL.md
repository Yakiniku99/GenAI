---
name: kalshi-signals
description: Working on Kalshi Signals (yakiniku99.github.io/GenAI), a prediction-market tracker for financial research. Use when changing the scanner or dashboard, running a fresh data pull, reading the live snapshot (Fed path, movers, earnings, markets), or editing the class decks and demo script for the GenAI course project.
---

# Kalshi Signals

A market tracker that turns Kalshi prediction-market prices into forecasts for financial research.
It's a solo class project (Track #4, "Build It for Yourself"). The author built it with Claude Code and wrote no code themselves.

- Live site: https://yakiniku99.github.io/GenAI
- Repo: github.com/Yakiniku99/GenAI. Work branch: `claude/focused-ritchie-blxf3n`

## What it does, tab by tab

| Tab | Module | Shows |
|---|---|---|
| What moved | `signals.py`, `flow.py` | Biggest 24h repricings, each scored as informed or noise |
| Expectations | `macro.py` | Fed path by meeting, plus inflation, jobs, housing and growth forecasts |
| Earnings | `earnings.py` | Company KPI ladders (deliveries, comps…) beside the stock, with a calendar |
| Markets | `markets.py`, `prices.py` | Implied ranges for stocks, oil, gold and currencies |
| Arbitrage | `arbitrage.py` | Baskets that lock in a profit after fees (Robinhood fees by default) |

It uses only the Python standard library and Kalshi's public API, so it needs no keys and no `pip install`.

## Commands

```bash
python -m unittest discover -s tests          # run before every push (all must pass)
python -m kalshi_arb demo                      # bundled sample data, no network
python -m kalshi_arb serve --open              # live local scan, rescans every 3 min
python -m kalshi_arb build --out _site         # static site, same as CI
```

### Fresh data pull

The hosted site rebuilds every 30 minutes, but only on the default branch. To run a pull on demand:

```bash
gh workflow run pages.yml --ref claude/focused-ritchie-blxf3n
gh run list --workflow pages.yml --limit 1     # get the run id
gh run watch <id> --exit-status                # ~9 min; run in background, it outlasts a foreground timeout
curl -s "https://yakiniku99.github.io/GenAI/snapshot.json?x=$RANDOM"   # cache-bust
```

Save the old snapshot first when the user wants a before/after comparison.

### Reading `snapshot.json`

- `macro.fed_path`: `current_upper_bound` and `meetings[]`, each with `decision[]` (`label`, `p`, `prev` from 24h ago), `expected`, `expected_prev` and `ladder` (median, p10/p90, `change_24h`)
- `macro.sections[]`: rates, housing, inflation, employment and growth indicators
- `signals.movers[]`: `event_title`, `label`, `prev_mid` → `mid`, volume
- `earnings.items[]`: KPI ladders. `markets.instruments[]`: price ranges

`prev` values are from 24h earlier. A pull made minutes after a big event looks the same as the one before it. Compare against `prev`, not against the previous pull.

## Data rules that matter

These screening rules are the point of the project, so don't loosen them silently:

- **Liquidity is signal quality.** Volume, open interest and bid-ask spread decide what is shown and how much it's trusted.
- **Earnings ladders** (`earnings.py`): a strike is usable only if its spread is ≤ `MAX_SPREAD`. A ladder needs `MIN_STRIKES` usable strikes and `MIN_OPEN_INTEREST`. **A forecast is dropped when its median falls below the lowest usable strike.** Otherwise the median would be a made-up 0 (the Tesla Semi bug).
- **Stale data must look stale.** Scans can run hours late, so keep the age warnings.
- **Movers aren't settled results.** Gas and TSA contracts track daily published data. Zillow and GDP are genuine forecasts.
- Present it as a research tracker, not trading advice. Don't give a verdict on what to buy.

## Class deliverables

There are two private decks: a full deck (cover, how, problem, build, demo, works, next, appendix) and a one-page slide. Sharing them is the author's call. Ask the user for the links.

**Content the author has settled on**
- Two uses. (1) Kalshi moves can lead the stock. (2) Macro and earnings forecasts show what expectation is already priced in.
- Takeaway, in the author's words: they only learned which information helps, and how best to show it, by iterating. AI makes iterating fast. Clear screening rules to drop noisy or misleading data mattered just as much.
- Cost: Claude plan, $20/month. Hosting on GitHub is free.
- "I didn't write a single line of code myself" belongs on the build slide. Don't add "Claude wrote all of it".

**Style**
- Arial everywhere. Light backgrounds only, no dark slides.
- Body text should be dark (near-black), not gray. Separate byline items with line breaks, not dots.
- Background: two faint mirrored step lines (blue and orange) that add to 100%, like a Kalshi chart. They run full width and stay behind the text.
- No jargon such as "artifact" on slides, and no italic prompt text from the template.

**Editing workflow**
- Small changes: use `edit_version` on the live file (`project/slides/<id>.html` or `project/deck.css`).
- Check the live version first. The author edits the decks too, so republishing an old local copy undoes their changes.
- Preview a slide before publishing. Concatenate deck.css and the slide HTML (with `.reveal{animation:none}`), then run headless Chrome `--screenshot` at 1920×1080. Check that nothing overflows.

## Demo recording tip

For QuickTime screen recording with voice, choose Options → Microphone → MacBook Microphone. If it's set to None, the recording has no sound.
