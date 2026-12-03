<p align="center">
  <a href="https://arbi-frontend-gilt.vercel.app/poc">
    <img src="https://raw.githubusercontent.com/arbi-workspace/.github/main/profile/hero-court.jpg" width="100%" alt="Arbi. Two sides. One clear view. Practice sports arbitrage. Two translucent comparison panels face each other on a violet-lit basketball court." />
  </a>
</p>

<h3 align="center">The practice workspace for sports arbitrage.</h3>

<p align="center">
  <a href="https://arbi-frontend-gilt.vercel.app/poc">Practice Demo</a> ·
  <a href="https://arbi-frontend-gilt.vercel.app/paper-trading">Paper Trading</a> ·
  <a href="https://arbi-frontend-gilt.vercel.app/simulations">Simulations</a> ·
  <a href="https://github.com/orgs/arbi-workspace/repositories">Repositories</a>
</p>

---

> **An arbitrage quote is only the start.**
>
> Prices can move, one side can fail, and costs can change the result. Arbi lets you rehearse the full trade with a paper balance and a record of both sides.

## A practice trade

```mermaid
flowchart LR
  amount([Choose an amount]) --> pair[Compare prices and size both sides]
  pair --> settle[Simulate settlement]
  settle --> result([Review the result])
  classDef step fill:#20112e,stroke:#9f70d8,stroke-width:2px,color:#f3e6ff
  classDef finish fill:#432369,stroke:#c5a3ff,stroke-width:2px,color:#ffffff
  class amount,pair,settle step
  class result finish
  linkStyle default stroke:#a480c9,stroke-width:2px
```

| Fictional pair | Paper example |
| --- | ---: |
| Decimal odds | 2.10 per side |
| Stakes | $50 per side · $100 total |
| Gross payout if either side wins | **$105** |
| Gain before costs | **+$5** |

This example assumes both bets are accepted and settle as expected. To see how a price move or a failed second bet changes the result, [open Simulations](https://arbi-frontend-gilt.vercel.app/simulations).

## Repositories

| Repository | What it does |
| --- | --- |
| **[arbi-frontend](https://github.com/arbi-workspace/arbi-frontend)** | The Next.js workspace for guided practice, paper trading, and simulations. |
| **[arbi-backend](https://github.com/arbi-workspace/arbi-backend)** | The Express API for stake calculations, paper positions, and settlement simulations. |

The application requires sign-in. Source repositories require GitHub access.

## Where it stands

- **Guided demo.** Walk through one simulated trade from quote to settlement.
- **Paper trading.** Review observed odds and track hypothetical positions with a simulated balance.
- **Simulations.** Run repeatable batches with modeled costs, delays, and failed hedges.

All execution and balances are simulated.
