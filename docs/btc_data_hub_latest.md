# TAB [D: DATA HUB] | CONSOLIDATED DATA-ONLY TELEMETRY REPORT
**Retrieval Time (UTC):** `2026-12-02 00:51:17 UTC`  |  **Retrieval Time (SGT):** `2026-12-02 08:51:17 SGT (UTC+8)`
**Spot Price (BTCUSDT):** `$59,676.01`  |  **Coverage:** `OK=66/71 | UNAVAILABLE=3 | STALE=1 (Genuine=0, Expected_Headless_WS_Offline=1) | PROXY/STATIC=1`
**24H Range:** `$59,266.66 - $61,500.00`  |  **Returns (24H / 7D / 30D):** `+0.25% / -1.29% / -22.31%`
**Archive (SQLite):** `93 closed-4H snapshots (Last: 2026-12-02 00:00:00 UTC)`

## 0. BIDIRECTIONAL REGIME ROUTER (GATE 0 — DUAL-INVENTORY SPOT WORKSTATION)
| Router Field | Value | Rule / Threshold |
|---|---|---|
| Latest Closed 1D Candle Close | `$59,696.32 (1D bar 2026-12-01 · closed 2026-12-02 00:00 UTC)` | `Same closed Binance Spot 1D series only (live candle excluded)` |
| Current 1D SMA 200 | `$71,464.37` | `200-bar SMA of same closed Binance Spot 1D series` |
| Distance vs 1D SMA 200 | `-16.47% (-$11,768.05)` | `(Closed 1D Close - 1D SMA 200) / 1D SMA 200` |
| 1D SMA 200 Position | `BELOW` | `BELOW if Closed 1D Close < 1D SMA 200 else ABOVE` |
| Closed 4H Market Structure (`7A`) | `DOWNTREND (LH/LL)` | `UPTREND / DOWNTREND / MIXED (500 closed 4H bars)` |
| 4H Downside BOS Status (`7A`) | `NO (BOS Up > $61,000.00 (12-01 08:00))` | `YES if latest closed 4H BOS is BOS Down else NO` |
| Upcoming Macro Event Caution (`7C`) | `CLEAR (>24h / NONE)` | `CAUTION (<24h USD high-impact event) else CLEAR` |
| Timestamp & Candle Closed Status | `2026-12-02 00:51:17 UTC | 2026-12-02 08:51:17 SGT (UTC+8) · Closed-Candle Inputs Only` | `Strict closed-bar verification gate` |

**BIDIRECTIONAL REGIME ROUTER STATUS:**
- **Active Route:** `MACRO_DOWNTREND_DISTRIBUTION`
- **Primary Active Rail:** `RAIL A — BTC -> USDT CONVERSION (DEFENSIVE / SELL RALLIES)`
- **Active BTC Inventory (`Rail A: BTC -> USDT`):** `ACTIVE (RAIL A) — CONVERT INTO OVERHEAD RESISTANCE`
- **Active USDT Inventory (`Rail B: USDT -> BTC`):** `RESTRICTED (RAIL B) — HOLD PENDING VALIDATED SWEEP & RECLAIM`
- **Condition A (`1D Close < 1D SMA 200`):** `YES`  |  **Condition B (`4H Downside Structure / BOS`):** `YES`

## 1. PRICE, TREND & MARKET STRUCTURE
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Binance Spot / Perp ($) | `$59,676.01 / $59,647.50` | `All Tabs` | `OK` |
| Coinbase Spot ($) | `$59,606.10` | `1,11,15,17` | `OK` |
| 1D SMA 200 / Slope | `$71,464.37 (-0.72%)` | `0,2,3,11,15,18` | `OK` |
| 1D SMA 50 / EMA 50 | `$72,493.75 / $69,036.37` | `0,2,4,15,18,20` | `OK` |
| 1D EMA 21 / 1W EMA 50 | `$63,133.30 / $77,065.56` | `3,18` | `OK` |
| 4H EMA 50 / EMA 200 | `$60,412.22 / $66,761.62` | `7,13,18,20` | `OK` |
| Grok EMA 9/21 & 1H SMA200 | `9:$60,200.08 · 21:$60,322.66 · 1H:$60,048.40` | `5,15` | `OK` |
| Daily / Weekly VWAP (Z) | `D:$59,736.48 (-2.09σ) | W:$59,893.21` | `4,11,15` | `OK` |
| RSI(14) 1D / 4H & 4H ROC12 | `1D:28.4 · 4H:47.2 · ROC:-0.53%` | `3,7,20` | `OK` |
| ADX(14) 1D/4H & ATR(14) 1D/4H/1H | `ADX 1D:48.2 4H:15.6 | ATR:$2,822.61/$991.36/$485.54` | `0,1,2,8,13,18,20` | `OK` |
| 4H ATR(14)% Pctile & RelVol(20) | `ATR%:1.79% (35th pct/120b) · RelVol:0.73x` | `0,1,2,20` | `OK` |
| Macro 30D VAH / POC / VAL | `$68,706.05 / $59,800.16 / $55,890.26` | `1,3,6,11,19` | `OK` |
| Structure (L20/H20, PW, Asia) | `4H:$55,130.00-$74,811.45 | PW:$57,300.38-$64,603.12 | Asia:$59,584.09-$59,848.85` | `0,8,11,19` | `OK` |

## 2. ORDER FLOW, FOOTPRINT & LIQUIDITY
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Spot/Perp CVD (15m / 1h) | `15m:+22.4/+62.5 | 1h:+212.7/+236.0 BTC` | `1,8,15` | `OK` |
| Spot/Perp CVD (4h / 24h) | `4h:+228.2/-736.1 | 24h:+3074.6/+1714.8 BTC` | `0,1,15,16,17` | `OK` |
| Spot CVD Slopes (7D / 14D) | `7D:+3,855.6 BTC | 14D:-3,309.8 BTC` | `17` | `OK` |
| Session / UTC-Day CVD | `Sess S:+0.0 P:+0.0 | Day S:+212.7 P:+236.0` | `REST 15m` | `OK` |
| 24H Z-Scores (z_S / z_F / D) | `z_S:+1.74 · z_F:+0.72 · D:+1.02` | `1,19` | `OK` |
| 15m Footprint Delta / Stack | `Δ:+22.4 BTC (Prev:+0.0) · Stacks:0` | `1,11` | `OK` |
| Coinbase Premium ($ / % / Z) | `-69.9$ (-0.117%, Z=-0.47)` | `1,11,15` | `OK` |
| Cross-Exch 24H Spot Vol (BN/CB) | `BN:23,455 · CB:11,508 · Tot:34,964 BTC` | `1,11,Macro` | `OK` |
| L2 Depth ±1%/±2%, OBI & Spread | `1%:1.88x · 2%:4.54x · Spr:0.0017bps · OBI:+30.6%` | `16,Macro` | `OK` |
| Tactical 7D / Session 24H VP | `7D:$60,867.45/$59,382.89/$58,888.03 | 24H:$61,258.05/$60,588.05/$60,364.72` | `1,11` | `OK` |
| 30D VA Pos% & Dist to VAL | `29.5% | +6.77% (+7.80 ATR)` | `1` | `OK` |
| SLSP Support / Resistance | `Sup:$58,961.64 | Res:$59,933.39` | `13` | `OK` |

## 3. DERIVATIVES, OPTIONS & LIQUIDATIONS
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| BN Open Interest (BTC / USD) | `102,377 BTC ($6.10B)` | `0,1,4,15,17` | `OK` |
| Cross-Exch Perp OI & Funding | `170,665 BTC ($10.17B) · F:+0.0044% [BN+BYB+OKX 3/3]` | `Macro,15` | `OK` |
| Hyperliquid Perp OI & Funding | `34,777 BTC ($2.07B) · F:+0.0055% [HL DEX]` | `Macro,15` | `OK` |
| OI Δ% (15m/1h/4h/24h) & Quad | `-0.02%/-0.10%/-2.49%/-2.11% | NEUTRAL_CHURN` | `1,4,8,11,12,15,17` | `OK` |
| Funding 8H% / Ann% / 90D Pct | `+0.0029% (+3.2%/yr) · 90D Pct:77.8%` | `0,4,9,11,15,16,19,20` | `OK` |
| Perp Basis ($ / Ann %) | `-28.5$ (-0.048% | Carry:+2.60%/yr)` | `1,4` | `OK` |
| 5m Taker L/S & Top/Glb Acct | `5m:1.000 (Δ:+4.6) | Top:1.81(64L) · Glb:2.48` | `1,2,15,16` | `OK` |
| Options OI & Put/Call (Deribit) | `P/C:0.792 · TotOI:371,992 BTC` | `Macro,19` | `OK` |
| Options IV Term & Skew (Deribit) | `F:47.4% · B:44.4% · 25dSk:+7.4%` | `Macro,6,19` | `OK` |
| Vol: DVOL, RV20, GK & BBW% | `DVOL:49.8 · RV20:43.2% · GK:57.8% · BBW:74% · Sk20:-0.86` | `0,4,6,16,19` | `OK` |
| Upper / Lower Liq Magnet | `Up:$76,334.44 | Dn:$58,601.84` | `0,2,13,17` | `OK` |
| Magnet Ratios & LSCE | `Imm:1.81x · Ladder:1.37x · Pull:0.55x · LSCE:UNTESTED` | `13,17` | `OK` |
| Modeled Liq Ladder (10x-100x) | `Up[10x:$65,643.61($84M) / 25x:$62,063.05($112M) / 50-100x:$60,272.77($194M)] | Dn[100x:$59,079.25($350M) / 25x:$57,288.97($348M) / 10x:$53,708.41($244M)] [Modeled] (L/S:global_account_ls_ratio)` | `17` | `OK` |
| Liquidations (1H / 24H) & Flush | `DATA UNAVAILABLE` | `0,8,12,13` | `UNAVAILABLE` |

## 4. ON-CHAIN, ETF & STABLECOIN FLOWS
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| MVRV Ratio (On-Chain / Proxy) | `1.126 [CoinMetrics 2026-11-30]` | `Macro,16` | `OK` |
| On-Chain SOPR / aSOPR | `DATA UNAVAILABLE` | `16` | `UNAVAILABLE` |
| Exchange Netflow 24H (CM) | `Net:+9,207.3 BTC (+$548.6M) | In:29,874 Out:20,667` | `Macro,16` | `OK` |
| BTC Exchange Reserves (CM) | `2,721,450 BTC (2026-11-30)` | `Macro,16` | `OK` |
| Stablecoins USDT+USDC Supply | `$241.92B (USDT:$173.14B · USDC:$68.78B)` | `Macro` | `OK` |
| Stablecoin Net Issuance (7D/30D) | `7D:-2.11B · 30D:-9.56B` | `Macro` | `OK` |
| US Spot ETF Flow (Farside 1D/3D) | `1D:+$63.0M | 3D:-$749.5M | 5D:-$1.43B` | `2,13` | `OK` |
| US ETF Tape Proxy (IBIT+FBTC) | `1DVol:$1.98B · 5D:-$1.79B [PROXY]` | `Macro,2,13` | `PROXY` |
| Power-Law Fair & ATH DD% | `$151,443.02 (-60.6%) | DD:-52.7%` | `3` | `OK` |
| MTF MACD (1D / 1H Status) | `1D=positive_slope (1D Trend Active) | 1H=negative_slope / NEUTRAL` | `13,16,18` | `OK` |

## 5. MACRO, CREDIT & US LIQUIDITY
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| US SOFR Rate & Vol (NY Fed) | `4.03% (Vol:$3,445B)` | `Macro` | `OK` |
| Fed ON RRP Balance (NY Fed) | `$0.57B` | `Macro` | `OK` |
| Credit Spread HYG/LQD & 5D% | `0.7413 (+0.68% 5D)` | `Macro,3` | `OK` |
| DXY / US 10Y (^TNX) | `104.73 (RISING (+0.41 over 5d)) | 10Y:5.05%` | `3,13` | `OK` |
| TIPS Real (DFII10) / BEI | `DATA UNAVAILABLE` | `3,13` | `UNAVAILABLE` |
| S&P 500 / Nasdaq (1D%) | `SPX:7,404 (+0.81%) | NDX:24,800` | `3,13` | `OK` |
| VIX / Brent Crude (BZ=F) | `VIX:19.26 | Brent:$91.82` | `3,13` | `OK` |
| BTC-SPX Corr (20D / 60D) | `20D:+0.42 | 60D:+0.76` | `3` | `OK` |
| Fear & Greed / BTC Dom% | `F&G:12 (Extreme Fear) | Dom:57.60%` | `3,13` | `OK` |
| USD Macro Calendar (High) | `Average Hourly Earnings m/m (in 60.6h Fc:0.3%) | Non-Farm Employment Change (in 60.6h Fc:92K) (+1 more)` | `Macro` | `OK` |
| Manual Context Overrides | `Legacy_200D_Veto_Override: IGNORED (Tab1_Flag=True) · Filter=NONE_SIGNIFICANT` | `2,13` | `OK` |

## 6. QUANT FEATURES, FEED HEALTH & ARCHIVE
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Rough Path Lévy (A_SP / MM) | `4H A_SP:-4.5041 | MM PriceFlow:-0.4570 · Rough:5.240` | `5,19` | `OK` |
| Hurst / Kalman Vel / FracDiff | `H:0.605 · KVel:+0.00 · d:0.15` | `5,6` | `OK` |
| Hilbert Cycle / TD9 / TellTale | `Cyc:30.0b · TD(1H/4H):9/2 · RV(15m/5m):0.62/N/A` | `5,9,13` | `OK` |
| VCR 72H & TSFM Disp% | `VCR:8.29 | Disp:1.28%` | `6` | `OK` |
| Open FVGs & Sweep FSM | `FVGs:8 | FSM:None (0/12)` | `1,8` | `OK` |
| WebSocket Feeds & Warmup | `Spot:SYNC (no tick) | Perp:SYNC (no tick) | CB:SYNC (11s ago) | Warm:YES` | `Live Feeds` | `STALE` |
| Spot Klines (1W/1D/4H/1H/15m) | `1W:100 1D:500 bars · 12-02 00:00 UTC | 4H:500 1H:720 15m:240` | `All Tabs` | `OK` |
| Perp Klines / Est. Excluded | `1D:101 · 1H:720 · 15m:240 (Excl=399)` | `1,4,11,15,19` | `OK` |
| Closed 4H Anchor (Tab 19/20) | `2026-12-02 00:00:00 UTC` | `18,19,20` | `OK` |
| B1/B2 Rec & Companion Liq | `Rec:PASS (0s delta) | Liq:N/A` | `8,13,17` | `OK` |
| Telemetry History Archive (SQLite) | `93 bars logged (Last: 2026-12-02 00:00:00 UTC)` | `DB Archive` | `OK` |

## 7. RECENT CLOSED-4H SNAPSHOT TRAJECTORY (SQLITE ARCHIVE)
| Closed 4H Bar (UTC) | Spot ($) | 24H Spot/Perp CVD | Cross-Exch Perp OI & Funding | Funding 8H% / 90D Pct | MVRV Ratio |
|---|---|---|---|---|---|
| `2026-12-02 00:00:00 UTC` | `$59,676.01` | `24h:+3074.6/+1714.8 BTC` | `170,665 BTC ($10.17B) · F:+0.0044% [BN+BYB+OKX 3/3]` | `+0.0029% (+3.2%/yr) · 90D Pct:77.8%` | `1.126 [CoinMetrics 2026-11-30]` |
| `2026-12-01 16:00:00 UTC` | `$60,789.74` | `24h:+2029.9/+3008.7 BTC` | `172,291 BTC ($10.46B) · F:+0.0063% [BN+BYB+OKX 3/3]` | `+0.0060% (+6.6%/yr) · 90D Pct:76.3%` | `1.126 [CoinMetrics 2026-11-30]` |
| `2026-12-01 12:00:00 UTC` | `$61,009.40` | `24h:+1480.5/+1495.1 BTC` | `174,047 BTC ($10.63B) · F:+0.0094% [BN+BYB+OKX 3/3]` | `+0.0094% (+10.3%/yr) · 90D Pct:68.1%` | `1.126 [CoinMetrics 2026-11-30]` |
| `2026-12-01 08:00:00 UTC` | `$61,193.04` | `24h:+1365.7/+993.9 BTC` | `173,021 BTC ($10.58B) · F:+0.0093% [BN+BYB+OKX 3/3]` | `+0.0100% (+10.9%/yr) · 90D Pct:68.1%` | `1.126 [CoinMetrics 2026-11-30]` |
| `2026-12-01 04:00:00 UTC` | `$60,605.79` | `24h:+1233.1/-1199.5 BTC` | `172,462 BTC ($10.42B) · F:+0.0085% [BN+BYB+OKX 3/3]` | `+0.0096% (+10.5%/yr) · 90D Pct:5.2%` | `1.126 [CoinMetrics 2026-11-30]` |
| `2026-12-01 00:00:00 UTC` | `$60,269.42` | `24h:+1031.4/-1619.9 BTC` | `172,535 BTC ($10.40B) · F:+0.0075% [BN+BYB+OKX 3/3]` | `+0.0093% (+10.1%/yr) · 90D Pct:5.2%` | `1.126 [CoinMetrics 2026-11-30]` |

### 7A. 500-BAR MARKET STRUCTURE & HISTORICAL S/R ZONES (`1D / 4H / 1H`)
| TF (Bars) | Swing Structure | Last Swing Pivots | Latest BOS | Resistance Zones (Above Spot) | Support Zones (Below Spot) |
|---|---|---|---|---|---|
| `1D (499)` | `DOWNTREND (LH/LL)` | `SH:$81,196.01 (11-04) · SL:$55,130.00 (11-21)` | `BOS Down < $79,800.00 (10-29)` | `$60,000.00 (1x), $62,440.17 (3x), $65,182.19 (5x)` | `$59,130.91 (1x), $57,957.60 (2x), $55,130.00 (1x)` |
| `4H (499)` | `DOWNTREND (LH/LL)` | `SH:$61,000.00 (11-29 16:00) · SL:$57,873.00 (11-30 20:00)` | `BOS Up > $61,000.00 (12-01 08:00)` | `$61,000.00 (1x), $61,985.07 (4x), $63,620.51 (2x)` | `$58,514.68 (2x), $57,586.69 (2x), $55,130.00 (1x)` |
| `1H (500)` | `UPTREND (HH/HL)` | `SH:$61,500.00 (12-01 11:00) · SL:$60,136.82 (12-01 14:00)` | `BOS Down < $60,136.82 (12-01 22:00)` | `$60,291.96 (12x), $61,532.71 (11x), $62,377.43 (4x)` | `$58,969.93 (9x), $57,650.58 (3x), $55,130.00 (1x)` |

### 7B. RECENT CLOSED KLINES — OHLCV PRICE ACTION (`1D`×7, `4H`×12, `1H`×12)
**1D Closed Candles (Last 7 of 499 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-12-01` | `$59,612.77` | `$61,500.00` | `$59,266.66` | `$59,696.32` | `+0.14%` | `23,428` |
| `2026-11-30` | `$60,013.02` | `$60,652.01` | `$57,873.00` | `$59,612.76` | `-0.67%` | `22,762` |
| `2026-11-29` | `$59,373.34` | `$61,000.00` | `$58,237.00` | `$60,013.02` | `+1.08%` | `18,292` |
| `2026-11-28` | `$59,923.10` | `$60,266.01` | `$58,934.56` | `$59,373.34` | `-0.92%` | `9,468` |
| `2026-11-27` | `$60,577.18` | `$62,248.91` | `$58,792.37` | `$59,923.10` | `-1.08%` | `21,003` |
| `2026-11-26` | `$60,458.00` | `$61,622.38` | `$59,915.00` | `$60,577.18` | `+0.20%` | `16,482` |
| `2026-11-25` | `$59,832.00` | `$60,568.01` | `$57,300.38` | `$60,458.01` | `+1.05%` | `26,999` |

**4H Closed Candles (Last 12 of 499 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-12-01 20:00` | `$60,660.90` | `$60,688.74` | `$59,550.00` | `$59,696.32` | `-1.59%` | `2,425` |
| `2026-12-01 16:00` | `$61,035.66` | `$61,142.01` | `$60,352.45` | `$60,660.90` | `-0.61%` | `3,161` |
| `2026-12-01 12:00` | `$61,222.53` | `$61,402.57` | `$60,136.82` | `$61,035.67` | `-0.31%` | `5,523` |
| `2026-12-01 08:00` | `$60,697.84` | `$61,500.00` | `$60,573.24` | `$61,222.53` | `+0.86%` | `3,709` |
| `2026-12-01 04:00` | `$60,567.20` | `$60,760.00` | `$60,243.50` | `$60,697.85` | `+0.22%` | `3,223` |
| `2026-12-01 00:00` | `$59,612.77` | `$60,628.04` | `$59,266.66` | `$60,567.19` | `+1.60%` | `5,388` |
| `2026-11-30 20:00` | `$58,104.00` | `$59,807.99` | `$57,873.00` | `$59,612.76` | `+2.60%` | `4,470` |
| `2026-11-30 16:00` | `$58,894.66` | `$59,459.21` | `$58,050.00` | `$58,104.01` | `-1.34%` | `4,992` |
| `2026-11-30 12:00` | `$59,384.76` | `$59,929.69` | `$58,463.10` | `$58,894.67` | `-0.83%` | `5,793` |
| `2026-11-30 08:00` | `$59,702.44` | `$59,858.30` | `$59,247.00` | `$59,384.77` | `-0.53%` | `2,539` |
| `2026-11-30 04:00` | `$60,437.61` | `$60,638.54` | `$59,503.90` | `$59,702.45` | `-1.22%` | `1,889` |
| `2026-11-30 00:00` | `$60,013.02` | `$60,652.01` | `$59,644.06` | `$60,437.61` | `+0.71%` | `3,078` |

**1H Closed Candles (Last 12 of 719 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-12-01 23:00` | `$59,870.81` | `$59,980.01` | `$59,550.00` | `$59,696.32` | `-0.29%` | `485` |
| `2026-12-01 22:00` | `$60,396.38` | `$60,396.38` | `$59,637.07` | `$59,870.81` | `-0.87%` | `758` |
| `2026-12-01 21:00` | `$60,490.01` | `$60,522.01` | `$60,194.44` | `$60,396.37` | `-0.15%` | `453` |
| `2026-12-01 20:00` | `$60,660.90` | `$60,688.74` | `$60,434.25` | `$60,490.00` | `-0.28%` | `729` |
| `2026-12-01 19:00` | `$60,768.48` | `$60,894.86` | `$60,638.00` | `$60,660.90` | `-0.18%` | `661` |
| `2026-12-01 18:00` | `$60,511.83` | `$60,982.15` | `$60,352.45` | `$60,768.47` | `+0.42%` | `844` |
| `2026-12-01 17:00` | `$60,716.99` | `$60,888.01` | `$60,492.76` | `$60,511.83` | `-0.34%` | `720` |
| `2026-12-01 16:00` | `$61,035.66` | `$61,142.01` | `$60,577.49` | `$60,716.98` | `-0.52%` | `936` |
| `2026-12-01 15:00` | `$61,092.01` | `$61,171.42` | `$60,445.33` | `$61,035.67` | `-0.09%` | `1,339` |
| `2026-12-01 14:00` | `$60,650.00` | `$61,317.56` | `$60,136.82` | `$61,091.39` | `+0.73%` | `2,390` |
| `2026-12-01 13:00` | `$61,210.64` | `$61,215.09` | `$60,622.22` | `$60,650.00` | `-0.92%` | `1,159` |
| `2026-12-01 12:00` | `$61,222.53` | `$61,402.57` | `$61,152.23` | `$61,210.64` | `-0.02%` | `634` |

### 7C. MODELED LIQUIDATION LADDER (`10x-100x`) & USD MACRO CALENDAR
**6-Tier Modeled Liquidation Ladder (`global_account_ls_ratio`):**
| Tier | Side | Level ($) | Dist% | Est Pool ($M) |
|---|---|---|---|---|
| `10x Shorts` | `UPPER` | `$65,643.61` | `+10.00%` | `$84.3M` |
| `25x Shorts` | `UPPER` | `$62,063.05` | `+4.00%` | `$112.4M` |
| `50-100x Shorts` | `UPPER` | `$60,272.77` | `+1.00%` | `$193.8M` |
| `100x Longs` | `LOWER` | `$59,079.25` | `-1.00%` | `$350.0M` |
| `25x Longs` | `LOWER` | `$57,288.97` | `-4.00%` | `$348.3M` |
| `10x Longs` | `LOWER` | `$53,708.41` | `-10.00%` | `$243.8M` |

**Upcoming USD High-Impact Macro Events (`-60m` to `+7d`):**
| Event | Time (UTC) | Countdown | Forecast | Previous |
|---|---|---|---|---|
| `Average Hourly Earnings m/m` | `2026-12-04T13:30:00Z` | `in 60.6h` | `0.3%` | `0.4%` |
| `Non-Farm Employment Change` | `2026-12-04T13:30:00Z` | `in 60.6h` | `92K` | `165K` |
| `Unemployment Rate` | `2026-12-04T13:30:00Z` | `in 60.6h` | `4.1%` | `4.1%` |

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
