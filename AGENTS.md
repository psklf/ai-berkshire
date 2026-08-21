# AI Berkshire Agent Guide

Value-investment research framework (Buffett / Munger / Duan Yongping / Li Lu).
Skills + Python tools produce research reports. No package manager — pure
Python stdlib plus shell scripts. GitHub: xbtlin/ai-berkshire.

## Project Layout

- `skills/*.md`: canonical Claude Code slash-command sources. One file per
  research workflow (20 skills). Edit here, generate elsewhere.
- `codex-skills/*/SKILL.md`: generated Codex skill packages. **Do not edit
  manually** — regenerated from `skills/*.md` by `scripts/sync-codex-skills.py`.
  Exception: `codex-skills/investment-memo-craft/` is hand-written Codex-only
  (no `skills/investment-memo-craft.md` source); leave it alone.
- `codex-prompts/*.md`: generated Codex slash prompts (compatibility layer).
  Also generated; do not edit directly.
- `tools/*.py`: shared financial validation and data tools. Stdlib-only
  except `xueqiu_scraper.py` (needs `playwright`).
- `reports/`: research outputs. **Do not rewrite unrelated reports** when
  changing tooling or skills.
- `tests/`: unittest regression tests for `financial_rigor.py` and
  `report_audit.py`.
- `local/`: secrets/tokens (gitignored, created on demand). FinMind token
  lives at `local/finmind_token.txt` or env `FINMIND_TOKEN`.
- `data/`: cached datasets (watchlist, fundamentals, fair-value CSVs).

## Development Commands

```bash
# Run all tests (26 tests, unittest, no pytest config)
python3 -m unittest discover -s tests

# Run a single test module
python3 -m unittest tests.test_financial_rigor
python3 -m unittest tests.test_report_audit

# Regenerate Codex artifacts after editing skills/*.md
python3 scripts/sync-codex-skills.py
python3 scripts/sync-codex-prompts.py      # only if slash prompts needed

# Verify generated artifacts are current (no rewrite); exits 1 if stale
python3 scripts/sync-codex-skills.py --check
python3 scripts/sync-codex-prompts.py --check

# Install locally (Claude Code commands / Codex skills / Codex prompts)
scripts/install-claude-commands.sh
scripts/install-codex-skills.sh
scripts/install-codex-prompts.sh
```

Python >= 3.7 for `financial_rigor.py` / `report_audit.py`; >= 3.8 for data
tools. No `requirements.txt` — install `playwright` only if using
`xueqiu_scraper.py` (`pip install playwright && playwright install`).

## Compatibility Rules

- `skills/*.md` is the canonical source. After any change there, run
  `python3 scripts/sync-codex-skills.py` (and `sync-codex-prompts.py` if
  slash prompts matter).
- Never hand-edit generated `codex-skills/*/SKILL.md` or `codex-prompts/*.md`
  unless also updating the `skills/*.md` source.
- Codex-only hand-written packages (e.g. `investment-memo-craft`) must stay
  clearly marked and have no same-named `skills/*.md` file.
- Generated Codex prompts reference tools at `~/ai-berkshire/tools/...`. Keep
  tool paths compatible with that checkout location.
- `CLAUDE.md` governs Claude Code behavior; this `AGENTS.md` governs
  Codex/BlueCode behavior. `ai_CLAUDE.md` is an AI memory file (user
  preferences, project history) — read it for context, do not treat as rules.

## Research Quality Rules

- Before starting research, run `date` to confirm today's date. Treat it as
  the baseline for "latest" data (prices, market cap, recent filings) and
  state the data cutoff date in the report header. Never assume the current
  date from training data.
- Financial data must come from at least two independent sources when the
  skill requires verification; flag discrepancies > 1%.
- Use exact-arithmetic tools for market cap, valuation, cross-source checks,
  and scenario analysis:
  `python3 tools/financial_rigor.py verify-market-cap|verify-valuation|cross-validate|benford|calc ...`
- Run report audit before treating research as publishable:
  `python3 tools/report_audit.py extract|audit --report reports/xxx.md`
- Clearly label low-confidence conclusions, incomplete data, and source gaps.
- This project is for learning and research, not investment advice.

## Tool Notes

- `financial_rigor.py` / `report_audit.py`: zero deps, Decimal-based. Force
  UTF-8 stdio to survive GBK Windows consoles (regression-tested).
- `ashare_data.py` (A-shares): calls `/usr/bin/curl --noproxy *` to bypass
  system proxy. Assumes `curl` at that path.
- `twstock_data.py` (Taiwan): FinMind API; unregistered use has rate limits,
  token raises quota.
- `xueqiu_scraper.py`: requires Playwright; credentials via env vars
  `XQ_PHONE` / `XQ_PASSWORD` or interactive headful login. State cached at
  `/tmp/xueqiu_state.json` (gitignored).
- `stock_screener.py`, `morningstar_fair_value.py`: US stock screening.
- `tools/log-command.sh`: hook script logging prompts to
  `~/ai-berkshire/logs/command-log.jsonl` (gitignored).

## Editing Rules

- Preserve existing report files unless the task specifically asks to change
  them.
- Keep changes scoped to the requested skill, tool, script, or documentation.
- Before finishing a skill/tool change, run the relevant check:
  `python3 scripts/sync-codex-skills.py --check` (and `--check` on prompts
  when relevant).
- Style: 2-space indent for general files, 4-space for Python (see
  `.editorconfig`); UTF-8, LF, trim trailing whitespace, final newline.
