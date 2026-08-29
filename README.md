# Flexrix Gaming API — Casino · Live · Sportsbook

<img src="assets/flexlogo.png" width="320" alt="Flexrix" />

Seamless-wallet integration API. One integration for aggregated casino, live dealer tables and a full sportsbook. REST · HMAC-SHA1 · multi-currency.

<img src="https://web.telegram.org/a/favicon-32x32.png" width="20" height="20"> [Telegram: @davidflexrix](https://t.me/davidflexrix) · 🌐 [flexrix.com](https://flexrix.com)

## Tech

| Layer | Stack |
|---|---|
| Wallet | Seamless callback (balance / bet / win / refund / rollback) |
| Auth | HMAC-SHA1 · nonce + timestamp · IP whitelist |
| Currency | Multi-currency + crypto (USDT · BTC · ETH) |
| Products | Casino · Live Casino · Sportsbook |

## Casino

<img src="assets/casino.gif" width="100%" alt="casino" />

| | |
|---|---|
| Providers | Pragmatic Play · NetEnt · Play'n GO · Hacksaw · Amusnet · EGT · Habanero · Endorphina · BGaming · 3 Oaks · RubyPlay · POPOK · Pascal · Spribe · InOut · PG Soft · Playson · Red Tiger · Thunderkick · Kalamba |
| Live Casino | Evolution · Pragmatic Play Live · Amusnet Live |
| Features | Freespins · bonuses · replay & game history · per-game RTP · white-label |

## Sportsbook

<img src="assets/sports.gif" width="240" alt="sportsbook" />

| | |
|---|---|
| Platforms | BetConstruct · SportRadar · Digitain · EveryMatrix · Betby |
| Markets | Pre-match & in-play · cashout · own-book settlement |
| Wallet | Seamless HMAC (bet / win / refund / rollback / settle) |

## Integration

```
1. POST /v1/game/launch          → signed launch URL
2. bet | win | refund            → your wallet callback
3. { "ok": true, "balance": 1450.00 }
```

Slotegrator / GIS-compatible seamless wallet. Full docs and a sample wallet implementation on onboarding.

## Console

<img src="assets/dashboardhero.png" width="200" alt="dashboard" />

Multi-level sub-agent hierarchy · real-time GGR / turnover / session reports · custom domains, theming & localization.

---

<sub>Flexrix — B2B gaming software & API. Casino, live casino and sportsbook integration for licensed operators. Contact: [@davidflexrix](https://t.me/davidflexrix)</sub>
