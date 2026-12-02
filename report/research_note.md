# Short Term Treasury Bills (SHY) vs. Long Term Treasury Bills (TLT)

Robin O'Brien · Oregon Quant Group · December 1, 2026


## Summary

Short Term and Long Term T Bills: How do major differences in volatility affect an asset?
Short term and long term t bills are bonds to the U.S. Treasury. Short term bonds last 1-5 years, and long term bonds can last up to 30. These assets are seen as lower risk than traditional equities, and are notorious for having vastly different volatilities due to bond duration.

## 1. Returns and Risk

![Cumulative Log Returns](../figures/w1_cum_log_returns.png)
Long term bonds (TLT) are risker and have significantly higher price volatility than short term (SHY). Taking on the extra risk of TLT does not necessarily mean higher returns. Because both assets are U.S. Treasury Bonds, the extra risk in TLT comes from it being a long-term investment where rising interest rates in newer bonds results in older bonds losing value. Because SHY is short term, cash can be quickly collected from older bonds when interest rates rise, and new bonds with higher rates can be purchased. TLT will only result in higher returns when interest rates drop sharply (newer TLT bonds are worth less than older ones), where SHY moves very little. Thus, buying TLT is essentially betting on interest rates falling.

## 2. Data Quality

![SHY and TLT Close and Adjusted Close Prices](../figures/w2_close_adjclose.png)
My SHY and TLT data had missing days on holidays, and no weekends. Because the two assets share the same distribution and operation calendar, they had the same gaps and lined up regardless. To add the missing days and fill their data, I created a ten year range from 2016-01-01 to 2015-12-31 to reindex my data. Then, I used .ffill() to fill missing data with the data that came directly before it, resulting in weekends that maintain Friday's prices, and holidays that reflect the day before's prices.

## 3. Volatility

![SHY vs. TLT: 21-Day Annualized Volatility](../figures/w3_volatility.png)
Market panic hits both assets differently. While some events can cause spikes and falls in both SHY and TLT, some events only hit one asset or hit both in extremely different ways. These market events are much more likely to be remembered in SHY, as market panics can take a long time to stabilize in the asset. Past volatility has a stronger impact on future volatility in SHY than in TLT. TLT is more likely to have a short term memory of past volatility and market events, and thus the passing of these events allows TLT to go back to baseline relatively quickly.

## 4. What Drives Them

[FILL IN: chart, table, and your Week 7 paragraph]
![252-day rolling beta vs SPY](../figures/w4_roll_beta.png)
Based on the Sharpe ratios, TLT is the better deal, but neither asset does particularly well against the SPY. Almost none of either asset's movement comes from the stock market, and there is no evidence of real alpha for either one. 

The Sharpe Ratios for both assets are flipped from week one, where SHY had higher returns than TLT. The switch occurred because TLT annualized volatility is much higher than that of SHY, which pulls the ratio in closer to zero given that both assets had negative returns subtracted from the risk free rate. Thus, higher volatility makes a bad Sharpe ratio look better even when another ratio has higher raw returns.

Because both assets are treasury bonds, it makes sense that they don't really respond to the stock markets. Both assets move almost completely independently from SPY, and had Betas and R Squared values very close to zero. TLT did have a slightly negative beta (-0.14) which indicates that it would move weakly opposite to equities over the ten year time period. The majority of these assets' movements can be attributed to inflation expectations, Treasury supply and demand, and other bond-specific forces.

Both assets had annual alphas of zero and t-stats that were far from having an absolute value of 2, so there is no evidence of alpha on either side.

SHY had a very stable rolling beta because of its short term nature that allows it to limit price sensistivity to market shocks. TLT had a very unstable rolling beta. When it acted as a safe haven from the COVID-19 financial crash, its rolling beta plummeted. But, the 2022 inflation shock caused both SPY and TLT to fall together, creating a spike and flipping the rolling beta positive.

## 5. A Systematic Rule

[FILL IN: charts and your Week 8 paragraph]
![Rule Results](../figures/w5_systematic_rule.png)
The 200-day rule survived on SHY, but not on TLT. TLT with the 200 day rule under performed in every stat. SHY with the 200 day rule beat buuy and hold in every category. The bp edge vanished at 2 bp for SHY. Shy's Sharpe beat 98% of shuffled runs. The window test showed inconsistencies for both assets, meaning window size likely can't help returns in the future.

## 6. Verdict

**How the assets differ:** 
In conclusion, long term bonds can return more if you can accurately bet that their interest rates will fall and bond yields will thus rise, and Short term grow slowly without much risk or opportunity over time. Long term is of course extremely volatile and carries a lot of risk, while short term doesn’t move much at all and has a much longer memory. Both assets are driven by interest rates and bond yields. Some events can affect the assets and the general market in the same way, but sometimes long term bonds can act as a safe haven and move inversely to the market. Using the 200 day window rule definitely made short term a more profitable asset, but neither asset is returning uniquely impressive value against the S&P500. 

**What evidence would change my mind about their tradability:** 
Evidence of a strategy that can return at a stable rate above the risk free rate would definitely improve tradability, but the assets serve their purpose as a stable and liquid asset that can help preserve capital in a portfolio.
