# TAB [D: DATA HUB] | CONSOLIDATED DATA-ONLY TELEMETRY REPORT
**Retrieval Time (UTC):** `2026-12-03 00:46:22 UTC`  |  **Retrieval Time (SGT):** `2026-12-03 08:46:22 SGT (UTC+8)`
**Spot Price (BTCUSDT):** `$59,274.49`  |  **Coverage:** `OK=66/71 | UNAVAILABLE=3 | STALE=1 (Genuine=0, Expected_Headless_WS_Offline=1) | PROXY/STATIC=1`
**24H Range:** `$58,800.00 - $60,751.05`  |  **Returns (24H / 7D / 30D):** `-0.99% / -2.15% / -23.47%`
**Archive (SQLite):** `98 closed-4H snapshots (Last: 2026-12-03 00:00:00 UTC)`

## 0. BIDIRECTIONAL REGIME ROUTER (GATE 0 — DUAL-INVENTORY SPOT WORKSTATION)
| Router Field | Value | Rule / Threshold |
|---|---|---|
| Latest Closed 1D Candle Close | `$58,934.83 (1D bar 2026-12-02 · closed 2026-12-03 00:00 UTC)` | `Same closed Binance Spot 1D series only (live candle excluded)` |
| Current 1D SMA 200 | `$71,368.30` | `200-bar SMA of same closed Binance Spot 1D series` |
| Distance vs 1D SMA 200 | `-17.42% (-$12,433.47)` | `(Closed 1D Close - 1D SMA 200) / 1D SMA 200` |
| 1D SMA 200 Position | `BELOW` | `BELOW if Closed 1D Close < 1D SMA 200 else ABOVE` |
| Closed 4H Market Structure (`7A`) | `MIXED (HH/LL)` | `UPTREND / DOWNTREND / MIXED (500 closed 4H bars)` |
| 4H Downside BOS Status (`7A`) | `YES (BOS Down < $58,237.00 (11-30 16:00))` | `YES if latest closed 4H BOS is BOS Down else NO` |
| Upcoming Macro Event Caution (`7C`) | `CLEAR (>24h / NONE)` | `CAUTION (<24h USD high-impact event) else CLEAR` |
| Timestamp & Candle Closed Status | `2026-12-03 00:46:22 UTC | 2026-12-03 08:46:22 SGT (UTC+8) · Closed-Candle Inputs Only` | `Strict closed-bar verification gate` |

**BIDIRECTIONAL REGIME ROUTER STATUS:**
- **Active Route:** `MACRO_DOWNTREND_DISTRIBUTION`
- **Primary Active Rail:** `RAIL A — BTC -> USDT CONVERSION (DEFENSIVE / SELL RALLIES)`
- **Active BTC Inventory (`Rail A: BTC -> USDT`):** `ACTIVE (RAIL A) — CONVERT INTO OVERHEAD RESISTANCE`
- **Active USDT Inventory (`Rail B: USDT -> BTC`):** `RESTRICTED (RAIL B) — HOLD PENDING VALIDATED SWEEP & RECLAIM`
- **Condition A (`1D Close < 1D SMA 200`):** `YES`  |  **Condition B (`4H Downside Structure / BOS`):** `YES`

## 1. PRICE, TREND & MARKET STRUCTURE
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Binance Spot / Perp ($) | `$59,274.49 / $59,254.30` | `All Tabs` | `OK` |
| Coinbase Spot ($) | `$59,199.89` | `1,11,15,17` | `OK` |
| 1D SMA 200 / Slope | `$71,368.30 (-0.70%)` | `0,2,3,11,15,18` | `OK` |
| 1D SMA 50 / EMA 50 | `$72,009.07 / $68,625.63` | `0,2,4,15,18,20` | `OK` |
| 1D EMA 21 / 1W EMA 50 | `$62,721.24 / $77,065.56` | `3,18` | `OK` |
| 4H EMA 50 / EMA 200 | `$60,267.27 / $66,357.75` | `7,13,18,20` | `OK` |
| Grok EMA 9/21 & 1H SMA200 | `9:$59,377.77 · 21:$59,624.88 · 1H:$59,940.59` | `5,15` | `OK` |
| Daily / Weekly VWAP (Z) | `D:$59,154.93 (+1.46σ) | W:$60,016.38` | `4,11,15` | `OK` |
| RSI(14) 1D / 4H & 4H ROC12 | `1D:28.8 · 4H:41.5 · ROC:-1.14%` | `3,7,20` | `OK` |
| ADX(14) 1D/4H & ATR(14) 1D/4H/1H | `ADX 1D:47.9 4H:14.4 | ATR:$2,760.35/$922.70/$422.97` | `0,1,2,8,13,18,20` | `OK` |
| 4H ATR(14)% Pctile & RelVol(20) | `ATR%:1.71% (18th pct/120b) · RelVol:0.85x` | `0,1,2,20` | `OK` |
| Macro 30D VAH / POC / VAL | `$67,185.53 / $59,800.16 / $55,890.26` | `1,3,6,11,19` | `OK` |
| Structure (L20/H20, PW, Asia) | `4H:$55,130.00-$73,152.01 | PW:$57,300.38-$64,603.12 | Asia:$58,934.83-$59,274.49` | `0,8,11,19` | `OK` |

## 2. ORDER FLOW, FOOTPRINT & LIQUIDITY
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Spot/Perp CVD (15m / 1h) | `15m:+16.0/+95.3 | 1h:+269.4/+315.6 BTC` | `1,8,15` | `OK` |
| Spot/Perp CVD (4h / 24h) | `4h:+72.3/-1356.6 | 24h:+1784.8/+262.6 BTC` | `0,1,15,16,17` | `OK` |
| Spot CVD Slopes (7D / 14D) | `7D:+5,550.1 BTC | 14D:-1,687.9 BTC` | `17` | `OK` |
| Session / UTC-Day CVD | `Sess S:+0.0 P:+0.0 | Day S:+269.4 P:+315.6` | `REST 15m` | `OK` |
| 24H Z-Scores (z_S / z_F / D) | `z_S:+1.08 · z_F:+0.46 · D:+0.63` | `1,19` | `OK` |
| 15m Footprint Delta / Stack | `Δ:+16.0 BTC (Prev:+0.0) · Stacks:0` | `1,11` | `OK` |
| Coinbase Premium ($ / % / Z) | `-74.6$ (-0.126%, Z=-0.01)` | `1,11,15` | `OK` |
| Cross-Exch 24H Spot Vol (BN/CB) | `BN:18,437 · CB:9,720 · Tot:28,157 BTC` | `1,11,Macro` | `OK` |
| L2 Depth ±1%/±2%, OBI & Spread | `1%:3.70x · 2%:3.27x · Spr:0.0017bps · OBI:+57.4%` | `16,Macro` | `OK` |
| Tactical 7D / Session 24H VP | `7D:$60,735.57/$59,823.93/$58,948.74 | 24H:$60,116.96/$59,856.82/$59,434.09` | `1,11` | `OK` |
| 30D VA Pos% & Dist to VAL | `30.0% | +6.05% (+8.00 ATR)` | `1` | `OK` |
| SLSP Support / Resistance | `Sup:$58,907.76 | Res:$59,933.39` | `13` | `OK` |

## 3. DERIVATIVES, OPTIONS & LIQUIDATIONS
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| BN Open Interest (BTC / USD) | `105,712 BTC ($6.25B)` | `0,1,4,15,17` | `OK` |
| Cross-Exch Perp OI & Funding | `174,698 BTC ($10.33B) · F:+0.0046% [BN+BYB+OKX 3/3]` | `Macro,15` | `OK` |
| Hyperliquid Perp OI & Funding | `36,245 BTC ($2.15B) · F:+0.0100% [HL DEX]` | `Macro,15` | `OK` |
| OI Δ% (15m/1h/4h/24h) & Quad | `+0.15%/+0.29%/+0.06%/+2.83% | LEVERAGED_LONG_EXPANSION (Price Up / OI Up)` | `1,4,8,11,12,15,17` | `OK` |
| Funding 8H% / Ann% / 90D Pct | `+0.0063% (+7.0%/yr) · 90D Pct:25.9%` | `0,4,9,11,15,16,19,20` | `OK` |
| Perp Basis ($ / Ann %) | `-20.2$ (-0.034% | Carry:+6.50%/yr)` | `1,4` | `OK` |
| 5m Taker L/S & Top/Glb Acct | `5m:0.119 (Δ:-4.2) | Top:2.19(69L) · Glb:3.18` | `1,2,15,16` | `OK` |
| Options OI & Put/Call (Deribit) | `P/C:0.792 · TotOI:379,335 BTC` | `Macro,19` | `OK` |
| Options IV Term & Skew (Deribit) | `F:48.4% · B:45.2% · 25dSk:+7.7%` | `Macro,6,19` | `OK` |
| Vol: DVOL, RV20, GK & BBW% | `DVOL:50.6 · RV20:40.6% · GK:51.3% · BBW:68% · Sk20:-1.05` | `0,4,6,16,19` | `OK` |
| Upper / Lower Liq Magnet | `Up:$76,334.44 | Dn:$58,207.55` | `0,2,13,17` | `OK` |
| Magnet Ratios & LSCE | `Imm:1.81x · Ladder:1.37x · Pull:0.55x · LSCE:UNTESTED` | `13,17` | `OK` |
| Modeled Liq Ladder (10x-100x) | `Up[10x:$65,201.94($75M) / 25x:$61,645.47($100M) / 50-100x:$59,867.23($194M)] | Dn[100x:$58,681.75($350M) / 25x:$56,903.51($381M) / 10x:$53,347.04($267M)] [Modeled] (L/S:global_account_ls_ratio)` | `17` | `OK` |
| Liquidations (1H / 24H) & Flush | `DATA UNAVAILABLE` | `0,8,12,13` | `UNAVAILABLE` |

## 4. ON-CHAIN, ETF & STABLECOIN FLOWS
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| MVRV Ratio (On-Chain / Proxy) | `1.128 [CoinMetrics 2026-12-01]` | `Macro,16` | `OK` |
| On-Chain SOPR / aSOPR | `DATA UNAVAILABLE` | `16` | `UNAVAILABLE` |
| Exchange Netflow 24H (CM) | `Net:+5,691.3 BTC (+$339.2M) | In:22,758 Out:17,066` | `Macro,16` | `OK` |
| BTC Exchange Reserves (CM) | `2,727,284 BTC (2026-12-01)` | `Macro,16` | `OK` |
| Stablecoins USDT+USDC Supply | `$241.56B (USDT:$172.97B · USDC:$68.59B)` | `Macro` | `OK` |
| Stablecoin Net Issuance (7D/30D) | `7D:-1.66B · 30D:-9.33B` | `Macro` | `OK` |
| US Spot ETF Flow (Farside 1D/3D) | `1D:-$14.4M | 3D:-$752.3M | 5D:-$1.59B` | `2,13` | `OK` |
| US ETF Tape Proxy (IBIT+FBTC) | `1DVol:$1.07B · 5D:-$685.9M [PROXY]` | `Macro,2,13` | `PROXY` |
| Power-Law Fair & ATH DD% | `$151,574.11 (-60.9%) | DD:-53.0%` | `3` | `OK` |
| MTF MACD (1D / 1H Status) | `1D=positive_slope (1D Trend Active) | 1H=negative_slope / NEUTRAL` | `13,16,18` | `OK` |

## 5. MACRO, CREDIT & US LIQUIDITY
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| US SOFR Rate & Vol (NY Fed) | `4.02% (Vol:$3,332B)` | `Macro` | `OK` |
| Fed ON RRP Balance (NY Fed) | `$0.88B` | `Macro` | `OK` |
| Credit Spread HYG/LQD & 5D% | `0.7417 (+0.72% 5D)` | `Macro,3` | `OK` |
| DXY / US 10Y (^TNX) | `104.84 (RISING (+1.03 over 5d)) | 10Y:5.08%` | `3,13` | `OK` |
| TIPS Real (DFII10) / BEI | `DATA UNAVAILABLE` | `3,13` | `UNAVAILABLE` |
| S&P 500 / Nasdaq (1D%) | `SPX:7,401 (-0.04%) | NDX:24,689` | `3,13` | `OK` |
| VIX / Brent Crude (BZ=F) | `VIX:18.38 | Brent:$92.77` | `3,13` | `OK` |
| BTC-SPX Corr (20D / 60D) | `20D:+0.34 | 60D:+0.77` | `3` | `OK` |
| Fear & Greed / BTC Dom% | `F&G:13 (Extreme Fear) | Dom:57.60%` | `3,13` | `OK` |
| USD Macro Calendar (High) | `Average Hourly Earnings m/m (in 36.7h Fc:0.3%) | Non-Farm Employment Change (in 36.7h Fc:92K) (+1 more)` | `Macro` | `OK` |
| Manual Context Overrides | `Legacy_200D_Veto_Override: IGNORED (Tab1_Flag=True) · Filter=NONE_SIGNIFICANT` | `2,13` | `OK` |

## 6. QUANT FEATURES, FEED HEALTH & ARCHIVE
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Rough Path Lévy (A_SP / MM) | `4H A_SP:-3.5986 | MM PriceFlow:-0.9875 · Rough:9.460` | `5,19` | `OK` |
| Hurst / Kalman Vel / FracDiff | `H:0.740 · KVel:-0.10 · d:0.15` | `5,6` | `OK` |
| Hilbert Cycle / TD9 / TellTale | `Cyc:8.0b · TD(1H/4H):5/3 · RV(15m/5m):0.11/N/A` | `5,9,13` | `OK` |
| VCR 72H & TSFM Disp% | `VCR:10.88 | Disp:1.28%` | `6` | `OK` |
| Open FVGs & Sweep FSM | `FVGs:3 | FSM:None (0/12)` | `1,8` | `OK` |
| WebSocket Feeds & Warmup | `Spot:SYNC (no tick) | Perp:SYNC (no tick) | CB:SYNC (11s ago) | Warm:YES` | `Live Feeds` | `STALE` |
| Spot Klines (1W/1D/4H/1H/15m) | `1W:100 1D:500 bars · 12-03 00:00 UTC | 4H:500 1H:720 15m:240` | `All Tabs` | `OK` |
| Perp Klines / Est. Excluded | `1D:101 · 1H:720 · 15m:240 (Excl=399)` | `1,4,11,15,19` | `OK` |
| Closed 4H Anchor (Tab 19/20) | `2026-12-03 00:00:00 UTC` | `18,19,20` | `OK` |
| B1/B2 Rec & Companion Liq | `Rec:PASS (0s delta) | Liq:N/A` | `8,13,17` | `OK` |
| Telemetry History Archive (SQLite) | `98 bars logged (Last: 2026-12-03 00:00:00 UTC)` | `DB Archive` | `OK` |

## 7. RECENT CLOSED-4H SNAPSHOT TRAJECTORY (SQLITE ARCHIVE)
| Closed 4H Bar (UTC) | Spot ($) | 24H Spot/Perp CVD | Cross-Exch Perp OI & Funding | Funding 8H% / 90D Pct | MVRV Ratio |
|---|---|---|---|---|---|
| `2026-12-03 00:00:00 UTC` | `$59,274.49` | `24h:+1784.8/+262.6 BTC` | `174,698 BTC ($10.33B) · F:+0.0046% [BN+BYB+OKX 3/3]` | `+0.0063% (+7.0%/yr) · 90D Pct:25.9%` | `1.128 [CoinMetrics 2026-12-01]` |
| `2026-12-02 16:00:00 UTC` | `$59,651.34` | `24h:+2400.0/+546.0 BTC` | `173,311 BTC ($10.35B) · F:+0.0029% [BN+BYB+OKX 3/3]` | `+0.0019% (+2.1%/yr) · 90D Pct:67.8%` | `1.128 [CoinMetrics 2026-12-01]` |
| `2026-12-02 12:00:00 UTC` | `$60,086.03` | `24h:+1528.5/+665.4 BTC` | `172,385 BTC ($10.34B) · F:+0.0100% [BN+BYB+OKX 3/3]` | `+0.0100% (+10.9%/yr) · 90D Pct:48.1%` | `1.128 [CoinMetrics 2026-12-01]` |
| `2026-12-02 08:00:00 UTC` | `$59,975.12` | `24h:+1260.4/+1168.6 BTC` | `170,850 BTC ($10.23B) · F:+0.0051% [BN+BYB+OKX 3/3]` | `+0.0041% (+4.5%/yr) · 90D Pct:48.1%` | `1.128 [CoinMetrics 2026-12-01]` |
| `2026-12-02 04:00:00 UTC` | `$59,760.23` | `24h:+1294.6/+2458.5 BTC` | `171,457 BTC ($10.24B) · F:+0.0025% [BN+BYB+OKX 3/3]` | `+0.0025% (+2.7%/yr) · 90D Pct:77.8%` | `1.128 [CoinMetrics 2026-12-01]` |
| `2026-12-02 00:00:00 UTC` | `$59,676.01` | `24h:+3074.6/+1714.8 BTC` | `170,665 BTC ($10.17B) · F:+0.0044% [BN+BYB+OKX 3/3]` | `+0.0029% (+3.2%/yr) · 90D Pct:77.8%` | `1.126 [CoinMetrics 2026-11-30]` |

### 7A. 500-BAR MARKET STRUCTURE & HISTORICAL S/R ZONES (`1D / 4H / 1H`)
| TF (Bars) | Swing Structure | Last Swing Pivots | Latest BOS | Resistance Zones (Above Spot) | Support Zones (Below Spot) |
|---|---|---|---|---|---|
| `1D (499)` | `DOWNTREND (LH/LL)` | `SH:$81,196.01 (11-04) · SL:$55,130.00 (11-21)` | `BOS Down < $79,800.00 (10-29)` | `$60,000.00 (1x), $62,440.17 (3x), $65,182.19 (5x)` | `$59,130.91 (1x), $57,957.60 (2x), $55,130.00 (1x)` |
| `4H (499)` | `MIXED (HH/LL)` | `SH:$61,500.00 (12-01 08:00) · SL:$57,873.00 (11-30 20:00)` | `BOS Down < $58,237.00 (11-30 16:00)` | `$61,374.13 (3x), $62,105.96 (3x), $63,620.51 (2x)` | `$58,514.68 (2x), $57,586.69 (2x), $55,130.00 (1x)` |
| `1H (500)` | `DOWNTREND (LH/LL)` | `SH:$60,199.28 (12-02 16:00) · SL:$59,224.27 (12-02 15:00)` | `BOS Down < $59,224.27 (12-02 21:00)` | `$60,318.14 (14x), $61,532.71 (11x), $62,377.43 (4x)` | `$59,041.35 (11x), $57,650.58 (3x), $55,130.00 (1x)` |

### 7B. RECENT CLOSED KLINES — OHLCV PRICE ACTION (`1D`×7, `4H`×12, `1H`×12)
**1D Closed Candles (Last 7 of 499 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-12-02` | `$59,696.32` | `$60,751.05` | `$58,800.00` | `$58,934.83` | `-1.28%` | `18,424` |
| `2026-12-01` | `$59,612.77` | `$61,500.00` | `$59,266.66` | `$59,696.32` | `+0.14%` | `23,428` |
| `2026-11-30` | `$60,013.02` | `$60,652.01` | `$57,873.00` | `$59,612.76` | `-0.67%` | `22,762` |
| `2026-11-29` | `$59,373.34` | `$61,000.00` | `$58,237.00` | `$60,013.02` | `+1.08%` | `18,292` |
| `2026-11-28` | `$59,923.10` | `$60,266.01` | `$58,934.56` | `$59,373.34` | `-0.92%` | `9,468` |
| `2026-11-27` | `$60,577.18` | `$62,248.91` | `$58,792.37` | `$59,923.10` | `-1.08%` | `21,003` |
| `2026-11-26` | `$60,458.00` | `$61,622.38` | `$59,915.00` | `$60,577.18` | `+0.20%` | `16,482` |

**4H Closed Candles (Last 12 of 499 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-12-02 20:00` | `$59,804.00` | `$59,854.59` | `$58,800.00` | `$58,934.83` | `-1.45%` | `3,090` |
| `2026-12-02 16:00` | `$59,707.25` | `$60,199.28` | `$59,343.49` | `$59,804.01` | `+0.16%` | `2,552` |
| `2026-12-02 12:00` | `$60,026.04` | `$60,155.99` | `$59,224.27` | `$59,707.26` | `-0.53%` | `4,434` |
| `2026-12-02 08:00` | `$60,190.00` | `$60,751.05` | `$59,585.53` | `$60,026.04` | `-0.27%` | `2,928` |
| `2026-12-02 04:00` | `$59,860.18` | `$60,301.43` | `$59,679.06` | `$60,190.00` | `+0.55%` | `2,438` |
| `2026-12-02 00:00` | `$59,696.32` | `$60,122.85` | `$59,501.23` | `$59,860.18` | `+0.27%` | `2,982` |
| `2026-12-01 20:00` | `$60,660.90` | `$60,688.74` | `$59,550.00` | `$59,696.32` | `-1.59%` | `2,425` |
| `2026-12-01 16:00` | `$61,035.66` | `$61,142.01` | `$60,352.45` | `$60,660.90` | `-0.61%` | `3,161` |
| `2026-12-01 12:00` | `$61,222.53` | `$61,402.57` | `$60,136.82` | `$61,035.67` | `-0.31%` | `5,523` |
| `2026-12-01 08:00` | `$60,697.84` | `$61,500.00` | `$60,573.24` | `$61,222.53` | `+0.86%` | `3,709` |
| `2026-12-01 04:00` | `$60,567.20` | `$60,760.00` | `$60,243.50` | `$60,697.85` | `+0.22%` | `3,223` |
| `2026-12-01 00:00` | `$59,612.77` | `$60,628.04` | `$59,266.66` | `$60,567.19` | `+1.60%` | `5,388` |

**1H Closed Candles (Last 12 of 719 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-12-02 23:00` | `$59,208.86` | `$59,241.67` | `$58,800.00` | `$58,934.83` | `-0.46%` | `1,048` |
| `2026-12-02 22:00` | `$59,171.23` | `$59,449.99` | `$59,161.13` | `$59,208.87` | `+0.06%` | `502` |
| `2026-12-02 21:00` | `$59,657.89` | `$59,662.01` | `$58,973.42` | `$59,171.35` | `-0.82%` | `1,100` |
| `2026-12-02 20:00` | `$59,804.00` | `$59,854.59` | `$59,641.68` | `$59,657.89` | `-0.24%` | `439` |
| `2026-12-02 19:00` | `$59,406.86` | `$59,851.86` | `$59,398.65` | `$59,804.01` | `+0.67%` | `463` |
| `2026-12-02 18:00` | `$59,565.89` | `$59,614.88` | `$59,343.49` | `$59,406.87` | `-0.27%` | `418` |
| `2026-12-02 17:00` | `$59,756.72` | `$59,778.24` | `$59,366.22` | `$59,565.89` | `-0.32%` | `592` |
| `2026-12-02 16:00` | `$59,707.25` | `$60,199.28` | `$59,522.00` | `$59,756.72` | `+0.08%` | `1,079` |
| `2026-12-02 15:00` | `$59,607.53` | `$59,744.98` | `$59,224.27` | `$59,707.26` | `+0.17%` | `1,113` |
| `2026-12-02 14:00` | `$59,846.78` | `$59,927.16` | `$59,232.63` | `$59,607.53` | `-0.40%` | `1,551` |
| `2026-12-02 13:00` | `$60,023.53` | `$60,034.52` | `$59,780.00` | `$59,846.77` | `-0.29%` | `975` |
| `2026-12-02 12:00` | `$60,026.04` | `$60,155.99` | `$59,938.71` | `$60,023.54` | `-0.00%` | `794` |

### 7C. MODELED LIQUIDATION LADDER (`10x-100x`) & USD MACRO CALENDAR
**6-Tier Modeled Liquidation Ladder (`global_account_ls_ratio`):**
| Tier | Side | Level ($) | Dist% | Est Pool ($M) |
|---|---|---|---|---|
| `10x Shorts` | `UPPER` | `$65,201.94` | `+10.00%` | `$75.2M` |
| `25x Shorts` | `UPPER` | `$61,645.47` | `+4.00%` | `$100.3M` |
| `50-100x Shorts` | `UPPER` | `$59,867.23` | `+1.00%` | `$193.8M` |
| `100x Longs` | `LOWER` | `$58,681.75` | `-1.00%` | `$350.0M` |
| `25x Longs` | `LOWER` | `$56,903.51` | `-4.00%` | `$381.4M` |
| `10x Longs` | `LOWER` | `$53,347.04` | `-10.00%` | `$267.0M` |

**Upcoming USD High-Impact Macro Events (`-60m` to `+7d`):**
| Event | Time (UTC) | Countdown | Forecast | Previous |
|---|---|---|---|---|
| `Average Hourly Earnings m/m` | `2026-12-04T13:30:00Z` | `in 36.7h` | `0.3%` | `0.4%` |
| `Non-Farm Employment Change` | `2026-12-04T13:30:00Z` | `in 36.7h` | `92K` | `165K` |
| `Unemployment Rate` | `2026-12-04T13:30:00Z` | `in 36.7h` | `4.1%` | `4.1%` |

## 8. METRIC FORMULA LEGEND & CORTEX DIBSE BIDIRECTIONAL PROTOCOL
- **Rough Path Lévy (`4H A_SP`)**: Lévy signed area over 6 closed 4H bars (`> 0`: Spot path leads price markup; `< 0`: Spot path lags price / distribution).
- **24H Z-Scores (`z_S / z_F / D`)**: 30-day rolling Z-scores of 24H Spot (`z_S`) and Perp (`z_F`) cumulative delta; `D = z_S - z_F` (`D > 0` = Spot buying divergence vs Perps).
- **Spot CVD Slopes (`7D / 14D`) & 4H Vol Context**: Cumulative spot taker-delta over last `7`/`14` closed `1D` bars; `4H ATR(14)% Pctile` ranks current closed `4H` ATR% against the trailing `120` closed `4H` bars, paired with `RelVol(20)` (`closed 4H volume / 20-bar SMA`).
- **Volume Profile & Structure**: `30D VA Pos% = (Spot - VAL) / (VAH - VAL) * 100` (Macro 30D Value Area); `ATR(14) 1D/4H/1H`; `L20/H20` = 20-bar (80H) 4H range boundaries; `SLSP` = structural liquidity pool S/R; `7A` scans up to 500 closed bars per TF (`1D ~499d`, `4H ~83d`, `1H ~21d`) using `5x5` pivots for `HH/HL/LH/LL`, `BOS`, and `1%`-clustered S/R zones (deep prior-quarter supports appear on `1D` even if outside the `83d` `4H` window).
- **Derivatives, Modeled Ladder & Quant**: `90D Pct` = 0-100 rolling 90-day percentile rank of 8H funding; `[... X/3 PARTIAL_VENUE]` suppresses OI quadrant tagging when `<3` venues report; `Hyperliquid Perp` reports DEX OI and 8H-normalized funding independently; `Modeled Liq Ladder (7C)` estimates 10x-100x leverage shelves (not private exchange orderbooks); `USD Macro Calendar` tracks high-impact USD releases; `H` = Hurst exponent (`>0.5` trending, `<0.5` mean-reverting); `VCR 72H` = Volatility Compression Ratio; `TSFM Disp%` = horizon dispersion; `LSCE` = liquidation sweep state.
- **Headless Snapshot Note**: Scheduled/GitHub Actions runs execute a one-shot REST warmup (`Warm:YES`) without a persistent WebSocket loop, so `WebSocket Feeds & Warmup` reporting `STALE` (`no tick`) is isolated in `Coverage` as `Expected_Headless_WS_Offline=1` and does not indicate stale REST, orderbook, CVD, or derivatives data.

### DIRECT AI EXECUTION PROTOCOL: CORTEX DIBSE BIDIRECTIONAL DESK v1.0
Analyze BTC using the telemetry snapshot above. Operate as **CORTEX DIBSE BIDIRECTIONAL DESK v1.0** — a Spot-Only Dual-Inventory (Active BTC Inventory & Active USDT Inventory, zero leverage, user-agnostic allocation) Bidirectional Swing Workstation. Apply strict **zero-hallucination** rules using only metrics explicitly reported above (`0`, `1-6`, `7`, `7A`, `7B`, `7C`).

**Gate 0 — BIDIRECTIONAL REGIME ROUTER (EVALUATE FIRST, BEFORE ALL OTHER SIGNALS):**
- Verify Section `0` (`1D Close vs 1D SMA 200`, `4H Structure / BOS`, and `Upcoming Macro Event Caution (7C)`) BEFORE scoring lower-timeframe setups.
- **Regime Routing Logic (closed Binance Spot candles only):**
  - **MACRO_DOWNTREND_DISTRIBUTION (`1D Close < 1D SMA 200` AND (`4H DOWNTREND` OR `4H BOS Down = YES`)):**
    - **Primary Active Rail:** `RAIL A — BTC -> USDT CONVERSION` (sell/trim active BTC inventory into overhead resistance or failing rebounds with defined buy-back invalidation and lower rebuy targets).
    - **Secondary Rail:** `RAIL B — USDT -> BTC ACCUMULATION` is **RESTRICTED** to validated capitulation sweeps (`3-Gate Reversal`: sweep of major `1D/4H` support or `7C` long liquidation tier + closed-candle reclaim + positive `Spot CVD` / `4H A_SP > 0` absorption) — zero blind falling-knife buying.
  - **MACRO_UPTREND_MARKUP (`1D Close > 1D SMA 200` AND `4H UPTREND (HH/HL)` AND `4H BOS Down = NO`):**
    - **Primary Active Rail:** `RAIL B — USDT -> BTC ACCUMULATION` (deploy USDT on validated `4H HL` pullbacks with `<= 0.75%` max portfolio risk).
    - **Secondary Rail:** `RAIL A — BTC -> USDT TRIM` activates selectively only at major `1D/4H` resistance or upper `7C` short liquidation shelves when `RSI(14) > 70` and `z_S` / `4H A_SP` show distribution divergence.
  - **TRANSITIONAL_RANGE (Mixed `1D` vs `4H`):**
    - **Active Rail:** `TWO_WAY_RANGE_HARVEST` — Convert `BTC -> USDT` at `7A/SLSP` resistance, `30D VAH`, or upper `7C` short clusters; deploy `USDT -> BTC` at `7A/SLSP` support, `30D VAL`, or lower `7C` long sweeps.
  - **FAIL-CLOSED (`UNDETERMINED`):** If `1D Close`, `1D SMA 200`, or `4H Structure` is `UNAVAILABLE`, hold both rails (`HOLD BTC / HOLD USDT — NO EXECUTION`) until data is verified.
- Section `5` `Legacy_200D_Veto_Override` is permanently `IGNORED` for Desk v1.0.

**Step 1 — Mandatory Data Hygiene Gate:**
- Verify `Coverage` distinguishing: (a) genuine stale market data (`Genuine=...`), (b) expected headless WS inactivity (`Expected_Headless_WS_Offline=...` when `Warm:YES` REST-only run), (c) `[PROXY]` feeds, and (d) `UNAVAILABLE` feeds.
- Never treat expected headless WebSocket inactivity (`Expected_Headless_WS_Offline=1`) as a genuine REST/derivatives/orderbook market-data failure.
- Flag `[... PARTIAL_VENUE]` on `Cross-Exch Perp OI & Funding` or Section `7` history — never treat partial venue counts (`< 3/3`) as genuine deleveraging.
- Read `90D Pct` strictly as a `0-100` rolling 90-day funding rank, `30D VA Pos%` strictly vs Macro 30D VAH/VAL, `ATR(14) 1D/4H/1H` across matching timeframes, and treat `Modeled Liq Ladder (7C)` as an algorithmic estimate (not private orderbook depth).
- Check `USD Macro Calendar (High)`: treat `NONE (next 7d)` as a clear schedule (`OK`) vs `UNAVAILABLE` as offline.
- Do not cite missing metrics or external prices outside this telemetry snapshot.

**Step 2 — 5-Function Bidirectional Synthesis:**
1. **Multi-Timeframe Regime Classifier:** Integrate Section `1`, `7A` (`1D/4H/1H` swing structure & BOS), `7B` closed OHLCV price action, `1D/4H` ADX, `RSI(14)`, `4H ATR(14)% Pctile` & `RelVol(20)` (volatility regime & volume participation), EMA/SMA stack, and Hurst `H` -> classify as `UPTREND`, `DOWNTREND`, `RANGE-BOUND`, or `TRANSITIONAL`.
2. **Spot Flow & Rough Path Inspector:** Evaluate `Spot/Perp CVD` across `15m/1h/4h/24h`, multi-day `Spot CVD Slopes (7D / 14D)`, `z_S / z_F / D`, `Rough Path Lévy (4H A_SP)` (`> 0` spot leads markup; `< 0` spot leads distribution), `Coinbase Premium`, `L2 Depth`, `OBI`, `Spr`, `30D VA Pos%`, `SLSP`, and `7A` S/R clusters -> classify true spot accumulation/absorption vs distribution/short-covering bounce.
3. **Derivatives & Squeeze Asymmetry Profiler:** Evaluate `BN OI`, `Cross-Exch OI` (only when `3/3` venues valid), `Hyperliquid Perp OI & Funding` (`[HL DEX]` vs CEX positioning), `OI Δ%` & Quad, `Funding 8H% / Ann% / 90D Pct`, `DVOL`, `25d RR Skew`, and `6-Tier Modeled Liq Ladder (7C)` (`10x-100x` upper/lower distance & `$M` asymmetry) -> identify whether `UPPER` shorts or `LOWER` longs form the primary liquidity magnet.
4. **Macro, On-Chain & ETF Gatekeeper:** Synthesize `MVRV`, `SOPR`, `Exchange Netflow 24H`, Farside `US Spot ETF Flow (1D / 3D / 5D)` (use `IBIT+FBTC` `[PROXY]` only as secondary context), `Stablecoin Supply / Net Issuance`, `DXY`, `US10Y`, `VIX`, `SPX`, `Net Liquidity`, and `USD Macro Calendar (High)` (`7C` event proximity within `24h` or `±30m` high-impact windows) -> assign macro backdrop (`Tailwind`, `Neutral`, or `Headwind`).
5. **Dual-Inventory Risk & Execution Arbiter:**
   - **Rail A (`BTC -> USDT` Conversion Rules):** Activate when price stalls or reverses at `4H/1D/SLSP` resistance or upper `7C` short liquidation shelves while `1D < SMA 200` or `4H A_SP < 0` / `7D Spot CVD < 0` (or euphoria extremes in `MACRO_UPTREND_MARKUP`). Output exact **Overhead Conversion Zone**, **Suggested % of Active BTC Inventory to Convert**, **Upper Buy-Back Invalidation Stop** (where converted BTC is repurchased if breakout invalidates downside thesis), and **Lower USDT Rebuy Targets** to compound BTC quantity.
   - **Rail B (`USDT -> BTC` Accumulation Rules):** Activate on validated `4H HL` pullbacks in uptrends, OR validated `1H/4H` sweep-and-reclaim reversals below `7A/SLSP` support or `7C` long liquidation shelves with positive `Spot CVD`, `z_S > 0`, and `4H A_SP > 0`. Enforce `<= 0.75%` max portfolio risk per qualified position and guard against unhedged entries inside `< 24h` USD high-impact macro windows.

**Step 3 — Mandatory Bidirectional Output Contract:**
- **0. BIDIRECTIONAL REGIME ROUTER (`GATE 0`)** (`Active Route`, `Condition A (1D vs SMA 200)`, `Condition B (4H Structure/BOS)`, `Macro <24h Window`, **`BTC Inventory Action (Rail A: BTC -> USDT): SELL (CONVERT TO USDT) / HOLD BTC`**, **`USDT Inventory Action (Rail B: USDT -> BTC): BUY (DEPLOY TO BTC) / HOLD USDT`**).
- **1. EXECUTIVE SUMMARY & DUAL-INVENTORY POSTURE** (`Spot Price`, `Regime State`, explicit **`BTC Inventory Action`** & **`USDT Inventory Action`**, `Confidence /100`).
- **2. DATA HYGIENE AUDIT** (Exact `OK/UNAVAILABLE/STALE/PROXY` tally, headless WS clarification, any `PARTIAL_VENUE` anomalies, degraded-signal list).
- **3. MULTI-TIMEFRAME REGIME & ROUGH PATH FLOW SYNTHESIS** (Price/EMA/ADX + `4H ATR% Pctile / RelVol` vs `4H A_SP` Lévy area, intraday & `7D/14D` Spot CVD, Coinbase Premium, and `4H` SQLite Section `7` + `7A/7B` trajectory).
- **4. DERIVATIVES, LIQUIDATION MAGNETS & MACRO BACKDROP** (CEX `3/3` + `Hyperliquid DEX` OI/funding, funding `90D Pct`, options skew, `6-tier Liq Ladder (7C)` upper vs lower squeeze magnets, Farside `1D/3D/5D` ETF flows, `USD Macro Calendar (7C)` event window, and macro backdrop).
- **5. BIDIRECTIONAL LEVELS MAP** (`Rail A` Supply/Conversion Zones, `Rail B` Demand/Rebuy Zones, `7C` modeled liquidation shelves, and Structural Buy-Back / Stop Invalidation Levels tied to `7A/7B` & `SLSP`).
- **6. DUAL-INVENTORY EXECUTION PLAN (`RAIL A` & `RAIL B`)** (**Rail A (`BTC -> USDT`):** Exact Conversion Trigger Zone, Suggested % of Active BTC Inventory, Upper Buy-Back Invalidation Stop, Lower Target Rebuy Zone; **Rail B (`USDT -> BTC`):** Exact Entry Trigger / Confirmation Gate, Stop Loss at `<= 0.75%` portfolio risk, Take Profit Targets, and Macro Event Timing Constraint).
