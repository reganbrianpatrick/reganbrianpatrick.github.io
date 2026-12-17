---
title: "Define The Credit Union Market Opportunity"
search_title: "How big is the credit union market?"
description: "What does 4K+ credit unions mean to you?"
date: 2026-05-06
topics: [credit-unions, fintech]
source: service-ventures
original_url: https://serviceventures.substack.com/p/define-the-credit-union-market-opportunity
---
*By Brian Regan, General Partner, Service Ventures*

I’ve met with hundreds of fintech startups since starting Service Ventures. All of them get asked the same question: why are you interested in the credit union industry?

There are many good answers — non-profit status, member-centric culture, real financial impact on the average consumer. One thing that often gets left out is the **real size of the business opportunity with credit unions**. I’ve talked through this analysis with enough prospective investments that I decided to make it a public tool for anyone to use.

**[Credit Union TAM Calculator](https://service.vc/tam)**

This post covers three things: why we built the calculator the way we did, how to use it, and what the output actually means for your company.

## Why This Tool Exists

The gap between “there are 4,000 credit unions” and “this is how we are going to attack the market” is where most founder pitches fall apart. People see a four-digit institution count and assume the TAM is obviously big. Sometimes it is. Often it isn’t — and the difference lives in the tier distribution, the pricing assumptions, and the penetration math, not in the headline count.

When I evaluate a company for investment, one of the questions I ask is: can this business reach $10M in ARR in three years, selling exclusively to credit unions? If I believe $10M is real, it usually means the product is solving a genuinely critical problem — and that’s the strongest signal of business viability I can find.

> *Can this business reach $10M in ARR within three years, selling exclusively to credit unions?*

The calculator exists so founders can stress-test that question before they walk into a pitch meeting — and be able to defend their opinions. This is still just math. Even if the calculator says $100M TAM, execution will always be the real test.

## How I Built It

### Tiered pricing is the default

The credit union industry is not one market. A $50M community CU and a $10B national CU buy software differently, approve contracts differently, and tolerate very different price points. A single blended ACV hides that completely — which means any TAM model built on one is lying to you. The advanced mode treats each asset tier as its own sub-market with its own ACV, which is how software actually gets priced into this industry.

### NCUA data is the source of truth

Institution counts and asset-size distributions come from NCUA call report data, not vendor lists or anecdote. If you want to rebuild the numbers yourself, NCUA publishes quarterly — and those numbers move as the industry consolidates, which it continues to do.

\[Data updated in Q4 2025\]

### We intentionally excluded community banks

The calculator scope is credit unions only. Community banks are a real market, but they’re a different market — different regulator, different ownership structure, different purchasing behavior, often different price points. Conflating the two into one “community financial institution” TAM is the kind of thing that makes pitch decks look bigger than the underlying business actually is.

### The defaults are intentionally boring

A 2% penetration rate at the bottom tier and 10% at the top tier isn’t a bold projection — it reflects what a well-executed but unremarkable go-to-market actually delivers. Founders who want to justify more aggressive numbers should have to earn them by moving the sliders deliberately, not by inheriting a rosy default.

The default assumptions look like this:

![TODO(brian): describe this image](/assets/img/writing/define-the-credit-union-market-opportunity/1.png)

## How to Use the Tool

### Simple mode vs. advanced mode

Simple mode applies one ACV across every tier. Use it for a 60-second sanity check, or for products with genuinely flat pricing (which is rare — if your pricing doesn’t scale with institution size, that’s usually a sign it needs to).

Advanced mode, which is the default, gives you a distinct ACV and penetration slider per tier. This is where real modeling happens.

### Three patterns worth knowing before you move any sliders

• **ARR concentrates at the top.** There are roughly 30 to 40 credit unions above $5B in assets. At $200K ACV, winning ten of them is worth more than winning two hundred sub-$100M CUs. If you’re building an enterprise product, overweight the top tiers and don’t apologize for it.

• **The middle is where your active buyers live.** The $250M to $1B range has the highest concentration of institutions that are actively buying technology — large enough to have IT budgets and dedicated decision-makers, small enough that sales cycles don’t stretch to 18 months.

• **The long tail is a GTM question, not a TAM question.** Roughly 3,000 CUs sit under $100M in assets. At $12K ACV, that’s a real market on paper — but you don’t address it with a field sales team. If you don’t have a product-led or channel motion for that tier, your effective TAM is smaller than the calculator shows.

### Reading the output

You get two numbers. Your estimated ARR at your penetration assumptions, and the total TAM at 100% penetration across every tier. The TAM number is a ceiling, not a target. No one captures 100% of any market. It’s useful only for calibrating how ambitious your penetration assumptions need to be relative to how big the prize actually is.

## How Founders Should Approach the CU Market

The calculator tells you how the math works given your assumptions. It doesn’t tell you whether those assumptions are correct. Five questions I’d run in parallel with the model:

### 1. Is the problem Tier 1, or nice-to-have?

Credit union executives talk to their peers constantly. If your product solves a pain that’s genuinely keeping someone up at night, that word spreads fast. If it’s a nice-to-have, you’ll spend two years on deals that never close. There is no great outcome in selling nice-to-haves to credit unions — the purchasing friction alone will bleed you dry. Before anything else, be honest about which side of that line your product sits on.

### 2. Does your pricing fit the market’s shape?

I believe Tiered pricing is table stakes. A one-size-fits-all price means you’re either too expensive for the long tail or too cheap for the top — probably both. Model at least three ACV bands, align each to a realistic buyer profile, and make sure the pricing you’d actually quote matches the pricing in your TAM model. If those two numbers don’t agree, your TAM is fiction.

### 3. Can your sales motion support the close volume?

At $10M ARR in three years, the math forces choices. If your blended ACV is $50K, that’s 200 customers — roughly 60 to 70 per year. This is a very different GTM team than a team focused on closing $1M+ deals with the top 50 institutions by asset size.

### 4. Is the business defensible on a 1 to 3 year horizon?

The old venture rule of thumb — a five to ten year technology moat — no longer holds in AI-adjacent products. How are you ensuring your company is going to be relevant, supporting a 120% NRR 3 years from now?

### 5. Can you get to $30M?

$10M ARR is the viability threshold, but $30M is impressive. Before you’re done thinking about $10M, have a thesis on where the next $20M comes from. Broader seat expansion inside existing customers? A second product line? A move into adjacent markets? This plan is most likely not going to be accurate, but the thought process will almost certainly add value to your business strategy.

## The Bottom Line

Check out the calculator at [https://service.vc/tam](https://service.vc/tam) and let me know your feedback.

* * *

*Employees of Service Ventures are not financial advisors. This blog is for informational and educational purposes only and is not intended to provide, and should not be relied on, for financial, investment, or tax advice.*
