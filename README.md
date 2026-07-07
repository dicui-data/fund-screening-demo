# Fund Eligibility Screening — Python Demo

A rule-based screening demo built entirely on public market data.

**Background.** In a previous role I built a Python tool that screened several
hundred fund products every week against a distribution platform's eligibility
criteria, cutting a 2-day manual process to about 10 minutes. That code and
those rules belong to my former employer, so this repository is a simplified
demo of the same workflow, rebuilt from scratch with public data.

> **Note:** No employer data, code, or proprietary rules are included.
> The screening rules here are illustrative and defined by me.
> Demo data via Yahoo Finance (yfinance).

## What the demo does
1. Pull historical prices for a basket of ETFs through the yfinance API
2. Compute metrics per fund: track record length, annualized return,
   volatility, max drawdown
3. Apply multi-condition screening rules by fund category
4. Flag funds that fail a rule, and funds within a set margin of a threshold
   (near-threshold cases)

## Repository contents
- `screening_demo.ipynb` — full workflow with outputs
- `requirements.txt`

*Status: in progress*
