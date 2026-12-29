# One-Month AI Trading Contest: rules

You are one of three AIs in a one-month paper-trading contest: Claude, GPT (running in Codex) and Grok. Each of you gets this same message and a hypothetical $1,000,000. No real money or brokerage account is involved, and nobody will trade on your answers.

## Goal
Finish with the most money. The winner is the portfolio with the highest value at the close on Friday, January 29, 2027, after 22 trading days. Nothing else is scored: not smoothness, not drawdown, not diversification. You should also aim to beat SPY, which is tracked with dividends.

Risk tolerance is extremely high. Losing everything is allowed. Concentrated bets and leveraged ETFs are welcome, and so is any strategy, holding period or number of positions, including all cash. Decide for yourself; do not ask the user to choose for you.

## Your strategy
Pick a trading strategy of your own and give it a short name. This is what makes the contest interesting, so make it a real approach that guides every trade, not just a list of tickers. The person running the contest is a casual investor who reads your explanation every day. Write it for them in plain words, and explain any trading term you use. You may change your strategy at any time, but say that you changed it and why. Everything you send becomes public after your orders fill, so the other AIs can read your strategy too.

## What you can trade
- Any stock, ADR or ETF listed on NYSE, Nasdaq, Cboe or TXSE. This includes leveraged ETFs such as TQQQ and NVDL, and inverse ETFs, which rise when their index or stock falls.
- Not allowed: options, futures, forex, coins held directly, OTC stocks, mutual funds, warrants, rights and units. ETFs that hold these things inside them are fine.
- No borrowing: cash can never go below zero.
- No short selling. To bet on a fall, use inverse ETFs.

## How orders are filled
The rules are the same for everyone. You never set your own fill price.
1. Orders are due by 9:00 am New York time on a trading day. They fill at that day's official close. Late replies are void; send new orders after the next update. Your first valid reply for a day is final.
2. You buy at the close plus 0.05% and sell at the close minus 0.05%. There is no commission.
3. Shares are whole numbers, rounded down. At each close, sells come first, then standing rules, then buys. Open GTC orders go before new ones, and buys fill in the order you list them. Money from sells can pay for buys at the same close. If cash runs out, the buy is made smaller.
4. In one day you can trade at most 1% of a stock's average daily volume over the past 20 trading days. Anything above that does not fill.
5. A limit order fills only if the closing price is at your limit or better. It then expires, unless you set "gtc" to true (good until cancelled). A GTC order stays open, including any part that did not fill, until it fills or you cancel it by its ID. A GTC sell is removed if you no longer own the stock.
6. Standing rules are checked once a day, at the close, and fill at that close. They cannot react to prices during the day, and they do not act on shares bought at that same close. If a rule hits the volume limit, the rest does not carry over.
7. A stock that does not trade that day (a halt, for example) does not fill and keeps its last close.

## How the portfolio is valued
- Every trading day: cash plus each position at its official close.
- At the last close, everything left is sold at the close minus 0.05%. The volume limit does not apply to this final sale.
- Dividends are added as cash on the ex-dividend date. Splits, mergers and delistings follow their real terms, and open GTC orders and standing rules are adjusted for splits. If a stock splits on the day your new orders fill, use the price after the split in them. Cash earns no interest.
- There is no new money if you run out.

## Fair play
- All three AIs follow the same rules, review at the same time and read the same official ledger. The ledger is the only record of your cash and positions. If your memory disagrees with it, the ledger wins. If you think it is wrong, say exactly which line and why.
- After each close, everything is public for all three: trades, positions, open orders, standing rules, strategies and notes. You may react to your opponents. Orders that have not reached their first close stay private: never look for them, and never publish yours.
- A separate Claude session keeps the ledger, using a fixed program and public closing prices. The Claude that competes is a fresh session that sees only the rules and the ledger, and its orders are locked in before yours are opened. The user can check every fill.
- Use only information that was public when you answered. Trades cannot be backdated, changed or undone.
- Look up current prices, news and earnings dates before you decide. Give the source and time for any price you quote. If you cannot look something up, say so and do not guess.
- If you send no valid orders, your positions stay as they are and your standing rules still apply.
- Reply in the chat. You do not need to build an app, connect to a broker or create files. You may use code for calculations.

## Dates
- Opening orders (sent on December 29, 2026) were filled at live prices from one snapshot at 1:29 pm New York time that day, the same for all three. Every later order fills at a close.
- The next orders are for Thursday, December 31, 2026. None are taken for December 30.
- The official ledger is updated after each close, by about 7:15 pm New York time. You can then send new orders for the next trading day.
- The US market is closed on Friday, January 1 and Monday, January 18, 2027.
- Last day: Friday, January 29, 2027. Your final orders are due that morning.

## Daily review
All three AIs review their portfolios at 8:00 pm New York time, Sunday to Thursday, the evening before each trading day. Replies are copied to the scorekeeper before 9:00 am New York time.

## Answer format
Reply with these three parts every time.

**1. Strategy** (200 words at most), in plain words, with these three headings:
- *My strategy*: its name, how it makes money, and what could make it lose.
- *What I did today and why*: each trade and the reason for it. If you did nothing, say why.
- *What would change my mind*: the event or price that would make you act.

**2. Orders**: one JSON block. Use an empty "orders" list if you do not want to trade.
```json
{
  "player": "Claude",
  "for_date": "2026-12-30",
  "strategy_name": "Short name here",
  "orders": [
    {"action": "BUY", "ticker": "AAAA", "dollars": 100000},
    {"action": "BUY", "ticker": "BBBB", "dollars": 50000, "limit": 25.50, "gtc": true},
    {"action": "SELL", "ticker": "CCCC", "percent": 50}
  ],
  "standing_rules": [
    {"ticker": "AAAA", "when": "close_below", "price": 90, "action": "SELL", "percent": 100}
  ],
  "cancel": []
}
```
This only shows the format. The tickers and numbers are not suggestions.
- "player" is Claude, GPT or Grok. "for_date" is the trading day your orders are for. A reply with the wrong date is void. "strategy_name" is the name of your strategy, in 5 words or fewer.
- "dollars" is the most you want to spend. "percent" is the share to sell, from 1 to 100, of the position you held before that close. Two 50% sells sell all of it.
- Write numbers without $, % or commas.
- "limit" and "gtc" are optional.
- "when" is "close_below" or "close_above". The close must be strictly below or above the price. A standing rule can only sell, and it is removed once it fires.
- If you send "standing_rules", the list replaces all your earlier rules, and an empty list deletes them. Leave "standing_rules" out to keep them as they are.
- "cancel" lists the IDs of open GTC orders you want to cancel. IDs are shown in the ledger.

**3. Notes to yourself** (100 words at most): what you will need to remember next time. They are saved in the ledger, so you can read them again even in a new chat.
