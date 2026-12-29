![ImCryptoCat · fictional portfolio](assets/banner.gif)

[Case study ↗](https://imsamuelcovalero.vercel.app/en/projects/crypto-finance-app) · [Portfolio](#portfolio-overview) · [Architecture](#architecture) · [Português](README.pt-BR.md)

Can one asset be up and down at the same time? I built ImCryptoCat to keep my core and speculative positions separate while still showing one portfolio total.

> Private application and source code. LUM is an invented asset. Every price, chart and balance here is fictional. The illustrations are not screenshots of a real account.

## Portfolio overview

**$1,500 across four fictional assets** · March 31, 2026

[![Allocation: LUM 40%, VEL 30%, NIM 20%, ORA 10%](assets/en-distribution.png)](assets/en-distribution.png)

**LUM accounts for $600** of the $1,500 portfolio. The chart counts each strategy once: $450 in the core position and $150 in the speculative position. The 75% and 25% split applies to LUM alone, not to the whole portfolio.

The other $900 is split between VEL ($450), NIM ($300) and ORA ($150).

<details>
<summary>View portfolio value over 90 simulated days</summary>

[![January to March portfolio value with a $60 unrealized gain](assets/en-worth.png)](assets/en-worth.png)

In this scenario, only LUM changes in price. The other three assets stay flat. The total cost is $1,440. With no sales during the period, the $60 gain remains unrealized.

</details>

Both panels come from the ImCryptoCat charts tab, rendered with a synthetic series. The individual position example below also shows what happens when sales history is unavailable.

## One price, two results

Suppose I buy two units of LUM at $100 each, then one more at $160 for the core portfolio. In a separate speculative position, I buy one unit at $180. For clarity, this example excludes fees.

![Three purchases, two positions and a combined value of $600](assets/pipeline.gif)

The core position costs $360 for three units, or **$120 per unit**. With LUM quoted at **$150**, the unrealized results are:

| Strategy | Cost | Value | P&L |
| --- | ---: | ---: | ---: |
| Core | $360 | $450 | +$90 |
| Speculative | $180 | $150 | −$30 |
| **Total** | **$540** | **$600** | **+$60** |

A single average of $135 would hide the $30 loss. I consolidate market value, but calculate quantity, average cost and results separately for each strategy.

## Inside ImCryptoCat

These captures pair the actual Cat Trader View chart and ImCryptoCat results panel in an isolated demo. The strategy labels belong to the demo. Both views use the same synthetic 90-day series and the same closing price.

**Core · +$90 (+25%)**

[![Core position](assets/en.png)](assets/en.png)

<details>
<summary>Compare with the speculative position · −$30 (−16.67%)</summary>

[![Speculative position](assets/en-spec.png)](assets/en-spec.png)

</details>

The example supplies verified costs for open units but leaves earlier sales unverified. The panel can show the open result. It marks realized and cumulative results as unavailable rather than reporting zero.

## Architecture

**React Router · Zustand · TypeScript · NestJS · TypeORM · PostgreSQL**

What if a CSV reports four units without a purchase history? The balance is known. The acquisition cost is not. Inventing a purchase at today’s price would erase that distinction.

1. **Preview.** Treat the file as an absolute balance, not four new units to add to the previous balance.
2. **Confirm.** Apply only the reviewed preview. Retrying the same request must not duplicate the import.
3. **Commit.** Write the changes in one PostgreSQL transaction with SERIALIZABLE isolation. A failure rolls back the whole transaction, not a previously completed import.

## What I verify

Position tests cover partial sales and closed positions. PostgreSQL integration tests check history preservation, user isolation and rollback. When cost or historical prices are missing, the dashboard flags the gap instead of inventing a return.

ImCryptoCat is in personal use and being prepared for a private beta. It does not place orders or provide investment advice.

---

Samuel Covalero · [Portfolio](https://imsamuelcovalero.vercel.app/) · [Static banner](assets/banner.png) · [Position model](assets/pipeline.png)


