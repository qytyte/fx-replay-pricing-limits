# fx replay review: plans, real limits, refunds and whether it is worth paying for

FX Replay is worth considering if you want to practise manual entries on historical charts and come away with trade statistics, not just a vague impression that your strategy “worked.” It is less compelling if you want automated strategy testing, tick-perfect execution modelling, or a replacement for the charting platform you already know.

The strongest reason to pay is the combination of bar-by-bar replay, saved trade records, performance analytics and a prop firm simulator. The strongest reasons to hesitate are the 2026 chart redesign, restrictive limits on the cheaper tiers, automatic renewals and a refund policy that gives you very little room for mistakes.

I earn a commission if you subscribe through links in this article, at no extra cost to you. That is also a reason to be direct about the drawbacks: an unexpected renewal followed by a refused refund helps nobody.

## FX Replay plans and current prices

Prices below are in US dollars before tax. Both paid plans renew automatically unless cancelled. The figures and limits come from FX Replay’s pricing information and official plan comparison; where older reviews give different session limits, the current plan comparison is the safer basis.

| Plan | Price and billing | Key differences | Purchase |
| --- | --- | --- | --- |
| **Beginner** | **$0**, permanently free; no card required | 2 backtesting sessions; 50 trades per session; 1-month maximum session duration; 1 week of trade-history retention; 1 indicator; no multi-chart layouts; economic calendar for 1 country | [ Start with FX Replay’s free plan](https://www.fxreplay.com/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen) |
| **Intermediate** | **$17.99/month** or **$180/year**; yearly billing works out to $15/month | 10 sessions; 200 trades per session; unlimited session duration; 6 months of retention; 3 indicators; up to 2 charts; paid-plan markets and analytics, but no futures/CME data or seconds data | [ Buy Intermediate or start its trial](https://www.fxreplay.com/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen) |
| **Pro** | **$35/month** or **$350/year**; yearly billing works out to about $29.17/month | Unlimited sessions, trades per session and retention; unlimited indicators; up to 8 charts in the official comparison matrix; futures and CME data, expanded stocks data and seconds intervals; built for heavy replay use | [ Choose Pro on the official pricing page](https://www.fxreplay.com/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen) |

Annual billing saves **$35.88** on Intermediate and **$70** on Pro compared with paying monthly for 12 months. You pay the annual amount as a lump sum, however, and the discount only matters if you keep using the product. Do not buy a year merely to save $70 when you have not yet checked whether the charts and data suit your workflow.

If you already know you want futures, seconds intervals or unrestricted session counts, [👉 go directly to FX Replay’s current plans and checkout](https://www.fxreplay.com/?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen). Otherwise, the free account is a genuinely useful first step.

## What FX Replay actually does

FX Replay is a browser-based backtesting and trading-journal application made by **FX Replay, Inc.**, a US company based in Oklahoma City. The product launched in October 2022. It is not a broker, does not execute real trades and does not take client trading funds, so its lack of financial regulation is not the warning sign it would be for a broker.

You create a replay session, choose instruments and a historical period, then advance through the market without seeing the future bars first. You can place simulated trades, set stops and targets, and add spreads, commissions and slippage assumptions. The platform records the trades and produces statistics such as win rate, profit and loss, profit factor, expectancy, average risk-reward, drawdown and consecutive losses. Depending on plan and feature availability, you also get tools such as risk-to-reward and Monte Carlo simulations.

This manual format has one substantial advantage: it reduces accidental hindsight. Scrolling a completed chart encourages you to “see” entries that look obvious after the fact. Stepping forward one candle at a time forces decisions closer to a live sequence, although it never recreates live pressure, emotion or real order execution.

It also has a hard limit. FX Replay is built for **manual visual replay**, not automated strategy research. It cannot run MQL5 Expert Advisors, and it does not provide an automated parameter-optimisation engine. Custom Pine Script indicators are not simply pasted in and run; they must be converted to FXR Script. That conversion can be worthwhile for a few core indicators, but it is an extra task to budget for.

## The free plan is useful, but only for a narrow job

The Beginner plan is not fake free and it does not automatically turn into a subscription. You can use it without a card and without a trial countdown.

Its limits explain why some people call it generous while others call it nearly unusable. Being able to replay all timeframes on a free plan sounds flexible. In practice, two sessions and 50 trades per session mean you are evaluating a workflow, not building a serious research archive. One-week trade-history retention is especially restrictive: it does **not** mean you can only replay one week of market data, but it does mean the records of your work are not kept long term on that allowance. The 1-month maximum session duration and three Go To uses per hour add further friction.

Use Beginner to answer four questions:

1. Can you enter, modify and close simulated trades without fighting the interface?
2. Do the symbols, time zones and session controls match how you trade?
3. Are the journal fields and statistics detailed enough that you would review them?
4. Does the current chart engine perform acceptably on your own computer?

If the answer to any of those is no, Intermediate will not fix it. More sessions do not make an uncomfortable interface comfortable.

Intermediate is the natural step up for a regular forex or gold discretionary trader who practises a few times a week. Ten sessions, 200 trades per session, three indicators and two-chart layouts are enough for structured practice. Its six-month retention and 10-session ceiling still require housekeeping if you run several research projects simultaneously.

Pro makes sense when its restrictions are your actual bottleneck. Futures and CME data are Pro-only, and seconds intervals are Pro-only. So are the unlimited session and trade allowances. Pro also suits traders who want a broader range of stocks data, but do not assume “unlimited” refers to every market-data permission or external exchange entitlement.

“Seconds data” needs a little precision as well. Documentation cited for the platform describes Pro reaching **one-second intervals on futures and five-second intervals on forex CFDs**. It is not one-second resolution for every instrument. Nor does seconds-level replay prove that the whole simulation engine runs on native tick data.

## Historical data and execution: good enough for practice, not a broker statement

FX Replay covers more than **300 markets**, and its help documentation gives useful starting points for several history ranges: forex from **2003**, US stocks from **2007**, and CME futures from **2012**. Named data sources include Dukascopy and CME, with Kaiko associated with crypto data.

Those dates should not be read as a guarantee that every symbol, pair or contract has an equally clean and deep history. Before paying annually for a niche instrument, check that exact symbol on the free plan or during the paid trial. History depth, available sessions and the timeframes you need matter more than a large headline market count.

The marketing language around “tick” or “tick-precise” replay also deserves caution. Independent reviewers have reported that the underlying engine runs on one-minute bars, with seconds-level candles available on Pro. FX Replay’s own materials have treated tick-level development as a roadmap item at times. The practical conclusion is simple: treat this as bar-based simulation with finer intervals on Pro, not as an exchange-level tick-reconstruction machine.

Execution assumptions are another place to stay realistic. You can configure spreads and commissions, which is better than silently ignoring costs. But your settings are not a reconstruction of the exact spread charged by a particular broker at each historical moment. Replay does not reliably reproduce spread widening around the 5:00 PM New York rollover, CPI releases or other stressed periods. Slippage can be modelled as an assumption, but it is still an assumption; detailed public methodology for every execution behaviour is not something to take for granted. Overnight financing, weekend-gap handling and broker-specific order rules should not be invented in your results if you have not verified how your scenario treats them.

For a prop evaluation, a useful stress test is to reduce your replay expectancy further after you have entered costs. One published prop-trader review suggests a **5% to 10% friction haircut** to replay expectancy. That is not an FX Replay feature or guarantee; it is a conservative way to avoid building a challenge plan around frictionless fills.

A 68% replay win rate with a small average win is much more fragile than it looks. A strategy that survives wider spreads, occasional worse fills and a longer losing streak is a better candidate for real evaluation.

## Prop firm practice is where the value is easiest to justify

A prop firm simulator can recreate rules such as a profit target and drawdown limits while you trade historical sessions. That makes FX Replay more relevant to evaluation preparation than a chart replay with a basic order button.

Suppose you are considering a $100,000 two-step challenge and normally risk **0.5% per trade**. You could replay six months of EUR/USD, gold or NAS100 data and check whether the strategy reaches an **8% target** before hitting the evaluation’s loss limits. You can also inspect maximum consecutive losses, results by trading session and performance by day of week. The built-in economic calendar helps you practise staying flat around historical CPI, NFP or FOMC releases rather than discovering after the fact that a large loss happened during restricted news.

This can save money, but only if you obey the experiment. Logging 100 trades while changing your entry rules after each drawdown does not validate a strategy. A disciplined version looks like this:

- Choose **one instrument** and **one session window**, such as gold during New York hours.
- Fix your entry, exit, stop and risk rules before starting.
- Use at least six months containing both trending and choppy conditions.
- Log **100 mechanical trades** at a fixed **0.5% risk**, without skipping unattractive setups.
- Record maximum consecutive losses and maximum adverse excursion, not just final profit.
- Test the resulting win rate and average R against your firm’s exact daily and maximum drawdown rules.

Do not buy a challenge merely because your equity curve in replay looks smooth. Check whether the prop firm measures daily drawdown from balance or equity, whether overnight or news holding is restricted, and whether its rules differ from the simulator preset you used.

Compared with paying roughly **$405 to €540** or more for a large two-step challenge before knowing your losing streaks, a $35 month of Pro is cheap. The comparison only holds if you actually do the testing rather than browsing the interface for an evening.

## The chart redesign is the issue to test before paying annually

On **20 November 2026**, FX Replay sessions moved to its own charting engine, called **New Chart**, replacing the TradingView-based charts used previously. This matters because many positive older reviews describe the old charting experience, while many recent complaints refer to the new one.

Since the change, recurring criticism on Trustpilot and Reddit has focused on charts feeling slower, less familiar or harder to navigate. Some users specifically ask for the previous TradingView-style layout back. Older complaints about lag and bugs exist too, so not every performance complaint began in November, but the volume and specificity of post-redesign comments are hard to dismiss.

There is an obvious division of opinion. Users who never loved the old layout, or who mainly value the journal and statistics, may be perfectly comfortable. Traders with deeply ingrained TradingView habits and heavy multi-chart workflows are more likely to notice the difference.

This is not a reason to avoid FX Replay outright. It is a reason to reject blind annual commitment. Run the interface on the computer and browser you will actually use, with the number of charts and indicators you need. Try scrolling, switching timeframes, drawing higher-timeframe levels, stepping quickly through candles and reviewing a losing session. If those actions feel irritating during a trial, a yearly discount will not make them tolerable in month eight.

## Journal and analytics: useful, with one important separation

The replay journal is one of FX Replay’s clearest advantages over basic bar-replay tools. Trades are saved with notes, tags and screenshots, and you can filter and review the resulting sample instead of leaving your performance trapped in a closed session.

Live Journal functionality can import real trades from supported brokers or connected platforms and accepts CSV/file imports. Broker or platform integrations discussed in current documentation include MetaTrader, cTrader, TradeLocker, Tradovate, NinjaTrader, Alpaca and Webull, with availability depending on workflow and plan. Confirm support for your exact broker and account type before treating syncing as a reason to subscribe.

The catch is that **backtesting and Live Journal records do not automatically merge into one combined analytical record**. Entries in the two areas remain separate, and their analytics are not simply combined. You can keep practice and real results side by side, which is useful, but you do not automatically get one end-to-end statistic comparing your replay expectancy with live execution.

That distinction matters if your goal is to find out whether a strategy’s live slippage, missed trades and behaviour are destroying its backtest edge. You can still compare them manually or export records, but plan that comparison yourself.

Mentor AI is another feature worth treating calmly. It is positioned mainly within the backtesting workflow and can comment on performance metrics, behaviour and strategy questions. It may help you notice patterns you overlooked, but an AI explanation is a hypothesis about your sample, not proof that the sample was large enough or that the strategy has an edge. Do not pay Pro prices solely for unlimited AI queries if you would rarely use them.

## Trial, renewal and refunds: read this before entering payment details

Intermediate and Pro both offer a **5-day free trial**, and the trial converts to a paid subscription automatically when it ends unless you cancel in time. Eligibility is limited: documentation says you are not eligible if you held a membership or trial during the prior year.

Official pages have not been fully consistent about whether card details are required to start. The help documentation has described payment details being required, while a pricing-page answer says no card is needed. Treat the checkout screen in front of you as controlling. If it asks for a payment method, assume that a paid renewal is the default outcome unless you cancel.

Set a reminder for **at least 48 hours before the fifth day**, not on the last evening. Cancel from your account settings and keep confirmation of the cancellation. A missed reminder is an expensive way to discover that annual plans renew too.

Refund terms are much stricter than many software subscriptions. Based on the published policy, refunds are generally limited to **duplicate charges, billing errors, or confirmed platform failures reported within 30 days**. The policy excludes situations including:

- forgetting to cancel an auto-renewal;
- a trial converting into a paid subscription;
- unused subscription time;
- cryptocurrency payments;
- Black Friday purchases.

The policy also asks customers to contact support before filing a chargeback. That does not guarantee support will approve a discretionary refund. Crypto is therefore a particularly poor payment choice for anyone who thinks they might change their mind.

There are also user reports of unexpected renewal charges and slow or absent responses to refund requests. One October 2026 Trustpilot review described an unwanted monthly renewal, immediate cancellation and repeated requests for the unused billing period without a satisfactory support response. Individual complaints do not prove what happens to every customer, but they align with why a strict written policy and non-response reports are such a bad combination.

My practical advice:

- Pay by card or PayPal rather than crypto if you want the clearest billing record.
- Do not assume “I didn’t use it” is refundable.
- Cancel well before renewal, including when you only intend to downgrade.
- After changing plans, check your next invoice and account status; do not rely on memory.
- Save receipts, cancellation confirmations and support tickets.
- Avoid buying a year during a sale until you have tested the current chart engine and accepted the refund terms.

Official pricing information says downgrading does not simply delete your account data, but plan-specific retention limits apply. For example, Intermediate has six-month retention. If you downgrade from Pro after building a large archive, check retention and session limits before assuming everything will remain accessible in the same way.

## What current user ratings say

Trustpilot showed approximately **4.1 out of 5 from 701 reviews**, with **278 reviews in the previous 12 months**, in late-December material. An earlier December reading showed 693 reviews and the same 4.1 score, so the rating is reasonably consistent even as the count changes.

That headline is respectable, and positive reviewers frequently praise the straightforward practice workflow, statistics and helpful support experiences. It should not be used to dismiss the negative pattern. Much of the recent one-star criticism centres on the new in-house chart and layout, while a smaller but important group concerns unexpected renewals and refunds.

The sensible interpretation is not “the product is a scam” or “the average rating proves everything works.” It is that satisfaction depends heavily on whether you like the current charts, while billing mistakes carry more downside than buyers expect.

## FX Replay vs TradingView, TradeZella and Soft4FX

No single alternative beats FX Replay for everyone. The cheapest option is often the tool you already use, provided it can answer the question you are asking.

| Tool | Best fit | Cost and replay strengths | Where FX Replay may be better—or worse |
| --- | --- | --- | --- |
| **FX Replay** | Manual traders who want saved journal statistics and prop-rule practice | Free Beginner; $17.99/month Intermediate; $35/month Pro. All-timeframe replay even on the free allowance, subject to session and retention limits | Stronger built-in learning and review workflow. Weaker if you dislike New Chart, need automation or require native tick execution modelling |
| **TradingView Bar Replay** | Traders already comfortable and subscribed inside TradingView | Free replay is restricted to daily and higher timeframes. Essential, listed at $14.95/month, provides paid intraday access with 180 days of minute data; fuller minute history moves up the tier structure, with Premium listed at $69.95/month | Already knowing the charts is a major advantage. TradingView does not provide the same saved journal and performance-report workflow after a session, and CME data can require additional entitlement |
| **TradeZella** | Traders whose first priority is a broad trading journal, with replay as part of that workflow | Paid subscription; combines journaling with manual bar replay in the same application | Compare replay market coverage and limits for your instruments. FX Replay is more explicitly organised around replay sessions and prop-practice metrics |
| **Soft4FX Forex Simulator** | Windows-based MT4/MT5 traders who want one payment and bundled tick history | Free demo limited to 5 trades per simulation; listed at $109 one time for two MetaTrader accounts, with 10–20 years of tick data included | Often cheaper over several years and avoids a subscription. It is Windows-only, tied to MetaTrader and does not offer FX Replay’s browser-based journal and analytics experience |

There is one TradingView replay detail worth knowing before choosing it for order practice: TradingView’s support documentation says orders in Bar Replay, including Paper Trading orders, are executed using real-time data rather than filling against the historical bars being replayed. That is a significant distinction if your main goal is simulating historical fills rather than simply stepping through a chart.

If you already pay for TradingView and only want occasional visual replay, try Bar Replay first. If you trade MT5 on Windows and want a low long-term cost with tick history included, Soft4FX is a serious alternative. Choose FX Replay when the journal, automatic metrics and prop-style workflow are central to what you will actually use.

## Who should buy, and which plan

**Buy Beginner’s free version first if** you have never used FX Replay, trade mainly forex or gold, or are unsure about the new charts. It gives you a real test without a renewal trap.

**Choose Intermediate if** you practise several times a week, do not need futures or seconds intervals, and can work within 10 sessions, 200 trades per session and six-month retention. Its yearly cost is reasonable for a tool that replaces spreadsheet-based review, but only after you have used the current charts.

**Choose Pro if** you trade CME futures, genuinely need seconds intervals or expanded stocks data, or repeatedly hit session, trade-count or retention limits. Unlimited session capacity is valuable for a structured multi-strategy research routine. It is unnecessary for someone who replays two evenings a month.

**Skip FX Replay for now if** your main goal is automated EA or Pine Strategy testing, you cannot tolerate subscription billing, or you require broker-specific historical spreads and tick-by-tick execution. A rule-based strategy coded in a platform built for automated testing is a better research route, even though it answers a different question from manual trading practice.

For most hesitant readers, the best next move is not Pro—it is a low-risk check of the current product. [👉 Open FX Replay and test the free Beginner workflow first](https://www.fxreplay.com/?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen). If it passes your chart and workflow test, then [👉 return to the official pricing page for Intermediate or Pro](https://www.fxreplay.com/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen).

One final expectation matters more than any feature comparison: FX Replay’s results are hypothetical. Its own material warns that past performance and backtests do not guarantee future results, and its promotional pages carry the relevant CFTC Rule 4.41-style hypothetical-performance caution. A strong replay is evidence that your rules performed under your assumptions on historical bars. It is not evidence that live fills, your emotions or next month’s market will behave the same way.

Used with that mindset, FX Replay can be a disciplined and genuinely useful training environment. Bought as a shortcut to confidence, on an annual plan you have not tested, it is much easier to regret.
