# Exchange Fee Auditor: Catch Fee Overcharges per Fill

![logo](logo.png)

Your tier says 0.10%. Did your fills actually pay 0.10%? Recompute every fee from your trade-history CSV against your maker/taker tier — base-coin fees converted at trade price, overcharges flagged to the cent, totals you can take to support.

This repository is a **showcase**: it shows real output from real runs. The full skill (script + instructions) is available on Agensi.

## Sample output (real run, excerpt)

From `planted-report.md`:

```markdown
# Exchange Fee Audit

Tier table applied: maker 0.08% · taker 0.1%. Fills audited: 5.

- Expected fees (quote terms): 16.1000
- Charged fees (quote terms): 19.8210
- Overcharges: 2 fill(s), +3.7200 above tier
- Undercharges: 0 fill(s)

| Date | Pair | Side | Liq | Total | Rate % | Expected | Charged | Diff | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 2026-11-03 09:14:22 | BTCUSDT | BUY | TAKER | 3000 | 0.1 | 3 | 6 | 3 | OVERCHARGE |
| 2026-11-03 11:02:10 | ETHUSDT | SELL | MAKER | 3600 | 0.08 | 2.88 | 3.6 | 0.72 | OVERCHARGE |
| 2026-11-04 08:40:01 | SOLUSDT | BUY | TAKER | 3000 | 0.1 | 3 | 3 | 0 | OK |
| 2026-11-05 15:22:47 | BTCUSDT | SELL | TAKER | 1220 | 0.1 | 1.22 | 1.221 | 0.001 | OK |
| 2026-11-06 10:05:19 | LINKUSDT | BUY | TAKER | 6000 | 0.1 | 6 | 6 | 0 | OK |

Verdicts use a tolerance (default 0.5% relative and $0.005 absolute) so rounding never flags. An OVERCHARGE means the charged fee exceeds the tier rate you supplied — check your account's actual tier and any fee-coin discount before disputing; this tool proves arithmetic, not intent.
```

## Get the full skill

**→ [Mas Boy's creator profile on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria)** — $9.99; the direct listing link replaces this line the moment it goes live.

---

Disclosure: links to Agensi on this page are affiliate links — if you sign up through them, Mas Boy may earn a commission at no extra cost to you.
