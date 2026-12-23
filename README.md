![The Staking Reckoning — preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

# The Staking Reckoning

**Live:** https://thebullbrew.github.io/crypto-staking-reckoning/

*Blockchain staking, counted honestly — the real yield after inflation, commission, lockup and risk.*

## What it does

A staking judge for anyone being sold a headline APY. Enter the amount staked, the token, its headline APY, the token's own inflation rate, validator commission, slashing chance and severity, unbonding days, your own price-change assumption, and a T-bill / HYSA benchmark rate. The tool counts what the brochure leaves out and stamps one of its seals: **REAL YIELD**, **THIN YIELD**, **MIRAGE YIELD**, **BENCH WINS**, or **LOCKED LOSS**.

On the sample defaults — an 8% headline APY against 6% token inflation, a 10% validator commission and a small slashing risk — the honest real yield lands under 1% a year.

## The method

- Net reward rate = APY × (1 − commission) − expected slashing drag (chance × severity).
- Real yield = (1 + net reward) ÷ (1 + token inflation) − 1. Staking rewards are paid in a token the protocol prints, so inflation comes off the top.
- Three roads — stake it, just hold, benchmark — are compounded over the hold, given the same price assumption, then deflated by inflation so everything is compared in today's dollars.
- The break-even APY solves for the headline rate at which staking's real end value exactly ties the benchmark's.

## Fine print

Demo calculator. Sample and user-entered figures only — no wallet connects, no keys, no funds, no price predictions. Not financial advice.

## Run it

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. Installable as a PWA; works offline after the first visit.
