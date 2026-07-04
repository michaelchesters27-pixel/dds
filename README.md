# EVE Structure Pulse Engine

Separate Netlify scanner for CHoCH, BOS and structure bias.

This project is designed to run beside EVE Bias and EVE Zones.

## Important

EVE Structure does **not** call Twelve Data.

It reads cached H1 / M15 / M5 candles from the same Supabase project using table:

```text
eve_candle_cache
```

EVE Bias must be patched to save those candles. The patch is included:

```text
patch/eve-bias/eve-core.js
patch/EVE_BIAS_CANDLE_CACHE_PATCH.txt
```

## What it scans

Same 12 EVE markets:

- XAU/USD
- XAG/USD
- EUR/USD
- GBP/USD
- USD/JPY
- AUD/USD
- USD/CAD
- EUR/JPY
- GBP/JPY
- BTC/USD
- ETH/USD
- SOL/USD

## Timeframes

- H1 = guardrail structure
- M15 = main CHoCH/BOS structure
- M5 = active structure
- M1 = not used

## CHoCH / BOS rules

- Uses confirmed swing highs and swing lows.
- Breaks must be candle closes beyond swing levels.
- Wick-only breaks are not confirmed.
- CHoCH is a break against the prior active structure bias.
- BOS is continuation in the active structure bias.
- M15 is the main structure read.

## Alarms

Each asset has:

- Custom price alarm
- CHoCH alarm
- BOS alarm
- Bias flip alarm

Sound alarms require the dashboard to be open and `Enable Alarm Sound` pressed.

## Netlify variables

```text
SUPABASE_URL
SUPABASE_SERVICE_ROLE_KEY
EVE_ADMIN_PASSWORD
```

No Twelve Data key is needed for this scanner.

## Schedule

Runs every 5 minutes, one minute after EVE Bias:

```text
01, 06, 11, 16, 21, 26, 31, 36, 41, 46, 51, 56
```

Cron in `netlify/functions/eve-structure-scan.js`:

```text
1-59/5 * * * *
```
