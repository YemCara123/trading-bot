# Catalyst Edge

Event-driven equity trading bot, paper-trading research project. It watches two
disclosed events (open-market insider buys via SEC Form 4, and material government
contract awards) and, when one fires on a company passing strict filters, buys and
holds for weeks to months. Deterministic execution, exhaustive logging, human-in-
the-loop for every strategy change. This is research software; nothing here is
investment advice and no real capital is at stake.

## Stack

- Python 3.12+, single repo, src layout (`src/catalyst_edge/`)
- Alpaca (paper) as broker API
- SQLite for the ledger (single file, `data/ledger.db`)
- Data sources: SEC EDGAR (data.sec.gov, efts.sec.gov), USASpending API,
  war.gov daily contracts page (HTML scrape), Sharadar SEP for historical prices
- vectorbt (or plain pandas) for the research layer only
- pytest for tests, ruff for lint
- Discord webhook for alerts, Healthchecks.io ping for heartbeat
- Docker + systemd for deployment on a small VPS
- Secrets ONLY via environment variables / .env (gitignored). Never hardcode keys.

## Hard rules (never violate, never remove, flag any conflict instead of resolving it silently)

1. DECIMAL EVERYWHERE. All money, price, quantity, fill, and P&L math uses
   Python's `decimal.Decimal`. Float is banned in any quantity or money path,
   including intermediate values. Rounding to lot/tick size is explicit. Add a
   lint/test that fails if float enters these code paths.

2. EXECUTABLE-TIMESTAMP RULE. Any historical or live entry is priced at the next
   market open AFTER the signal's public posting timestamp. Award dates, insider
   transaction dates, and filing dates are banned as entry timestamps. Form 4s
   posted after 16:00 ET are tradeable at the next open. The backtester API must
   make violating this impossible, never merely discouraged.

3. MARKETABLE-LIMIT ENTRIES ONLY. Entries are buy limits placed slightly through
   the ask (configurable premium, default 15 bps). Passive resting limits below
   the market are banned as an entry type. A gap-skip cap (default 4% from signal
   reference price, configurable) skips the trade entirely and logs it.

4. LOG THE COUNTERFACTUALS. Every rejected signal, every unfilled order, and
   every gap-skip is written to the ledger with the same decision-time context
   and outcome tracking as executed trades. If it isn't logged, it didn't happen.

5. BROKER IS SOURCE OF TRUTH. A reconcile loop on a timer pulls positions and
   orders from Alpaca and folds in anything local state missed. Every reconcile
   difference is written to the audit log. Local state is a cache, never truth.

6. ERROR TAXONOMY. Rate limit / timeout / overload: retry with exponential
   backoff and jitter. Insufficient balance / bad params / max position: never
   retry. Reduce-only rejected with "no position to reduce": we are already
   flat, finalize as success. On cancel, read the order back and fold in the
   last partial fill before finalizing. Every order outcome maps to an explicit
   action; no path may loop forever or drop filled units.

7. NO ONLINE LEARNING. The execution engine is deterministic and version-pinned.
   Nothing adjusts strategy parameters at runtime. Analysis happens offline
   against the ledger and ships only through a deliberate, human-approved
   redeploy with a version bump.

8. POINT-IN-TIME INTEGRITY. Historical data is stored and queried by public
   disclosure timestamp. Data-sanity filters reject and log: future-dated
   transactions, prices outside a plausibility band vs market data, and filings
   reported more than 7 days after the transaction.

9. LIVENESS BY DATA ARRIVAL. Feed health is judged by whether data is arriving,
   never by ping timeouts. The war.gov scraper alerts loudly on parse failure
   and on N consecutive business days of zero awards (default N=3). Raw HTML
   snapshots are archived so parser fixes can replay history.

10. SAFETY LAYER IS TESTED WITH BAD DATA. Every safeguard (circuit breaker,
    drawdown sleep mode, sanity filters, stale-quote checks) has a test that
    feeds it deliberately corrupted input and asserts the correct shutdown or
    rejection. Planted bad records must be rejected in CI.

## Testing discipline

- Write tests BEFORE implementation for: money math, timestamp logic, order
  state machine, sanity filters, and the reconcile loop.
- Every hard rule above has at least one test that fails if the rule is broken.
- No network calls in unit tests; record/replay fixtures for API clients.

## Style

- Type hints everywhere; mypy-clean on the core package.
- Small modules, pure functions where possible, side effects isolated in a thin
  I/O layer.
- Every config value lives in one typed config module with defaults documented.
- Commit messages: conventional, one logical change per commit.

## Git discipline

- Private repo. One branch per phase; merge to main only at a met phase gate,
  with CI green. Tag main at every gate (v0.1-phase0, v0.2-phase1, ...).
- Never commit .env, data/, credentials, or ledger contents. If a secret is
  ever committed, stop and tell the human immediately; do not rewrite history
  silently.
- The live strategy version is whatever main's latest tag says. No untagged
  deploys.
