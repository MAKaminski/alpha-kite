# alpha-kite

First-generation build of the alpha-kite QQQ volatility strategy — a Vite + React frontend backed by Supabase.

## Status

Superseded by alpha-kite-max (https://github.com/MAKaminski/alpha-kite-max), which carries the current strategy: buy optionality on QQQ when the 9-period SMA of 1-minute closes crosses session VWAP, paper-trading-first against IBKR. This repository is kept for reference.

## Layout

The frontend directory holds the Vite and React client, tested with Vitest. The context directory holds strategy and design notes. DEPLOYMENT.md and VERCEL_FIX.md cover deployment.

## Local development

Run npm install and then npm run dev from the frontend directory.

## Configuration

All configuration is read from environment variables. Keep credentials in a local .env file that stays untracked — nothing sensitive belongs in this repository.
