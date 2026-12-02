# TAB [D: DATA HUB] | CONSOLIDATED DATA-ONLY TELEMETRY REPORT
**Retrieval Time (UTC):** `2026-12-02 12:24:56 UTC`  |  **Retrieval Time (SGT):** `2026-12-02 20:24:56 SGT (UTC+8)`
**Spot Price (BTCUSDT):** `$60,086.03`  |  **Coverage:** `OK=66/71 | UNAVAILABLE=3 | STALE=1 (Genuine=0, Expected_Headless_WS_Offline=1) | PROXY/STATIC=1`
**24H Range:** `$59,501.23 - $61,317.56`  |  **Returns (24H / 7D / 30D):** `-1.84% / -0.62% / -21.78%`
**Archive (SQLite):** `96 closed-4H snapshots (Last: 2026-12-02 12:00:00 UTC)`

## 0. BIDIRECTIONAL REGIME ROUTER (GATE 0 — DUAL-INVENTORY SPOT WORKSTATION)
| Router Field | Value | Rule / Threshold |
|---|---|---|
| Latest Closed 1D Candle Close | `$59,696.32 (1D bar 2026-12-01 · closed 2026-12-02 00:00 UTC)` | `Same closed Binance Spot 1D series only (live candle excluded)` |
| Current 1D SMA 200 | `$71,464.37` | `200-bar SMA of same closed Binance Spot 1D series` |
| Distance vs 1D SMA 200 | `-16.47% (-$11,768.05)` | `(Closed 1D Close - 1D SMA 200) / 1D SMA 200` |
| 1D SMA 200 Position | `BELOW` | `BELOW if Closed 1D Close < 1D SMA 200 else ABOVE` |
| Closed 4H Market Structure (`7A`) | `MIXED (HH/LL)` | `UPTREND / DOWNTREND / MIXED (500 closed 4H bars)` |
| 4H Downside BOS Status (`7A`) | `YES (BOS Down < $58,237.00 (11-30 16:00))` | `YES if latest closed 4H BOS is BOS Down else NO` |
| Upcoming Macro Event Caution (`7C`) | `CLEAR (>24h / NONE)` | `CAUTION (<24h USD high-impact event) else CLEAR` |
| Timestamp & Candle Closed Status | `2026-12-02 12:24:56 UTC | 2026-12-02 20:24:56 SGT (UTC+8) · Closed-Candle Inputs Only` | `Strict closed-bar verification gate` |

**BIDIRECTIONAL REGIME ROUTER STATUS:**
- **Active Route:** `MACRO_DOWNTREND_DISTRIBUTION`
- **Primary Active Rail:** `RAIL A — BTC -> USDT CONVERSION (DEFENSIVE / SELL RALLIES)`
- **Active BTC Inventory (`Rail A: BTC -> USDT`):** `ACTIVE (RAIL A) — CONVERT INTO OVERHEAD RESISTANCE`
- **Active USDT Inventory (`Rail B: USDT -> BTC`):** `RESTRICTED (RAIL B) — HOLD PENDING VALIDATED SWEEP & RECLAIM`
- **Condition A (`1D Close < 1D SMA 200`):** `YES`  |  **Condition B (`4H Downside Structure / BOS`):** `YES`

## 1. PRICE, TREND & MARKET STRUCTURE
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Binance Spot / Perp ($) | `$60,086.03 / $60,064.30` | `All Tabs` | `OK` |
| Coinbase Spot ($) | `$60,007.57` | `1,11,15,17` | `OK` |
| 1D SMA 200 / Slope | `$71,464.37 (-0.72%)` | `0,2,3,11,15,18` | `OK` |
| 1D SMA 50 / EMA 50 | `$72,493.75 / $69,052.45` | `0,2,4,15,18,20` | `OK` |
| 1D EMA 21 / 1W EMA 50 | `$63,170.57 / $77,065.56` | `3,18` | `OK` |
| 4H EMA 50 / EMA 200 | `$60,368.72 / $66,564.42` | `7,13,18,20` | `OK` |
| Grok EMA 9/21 & 1H SMA200 | `9:$59,964.07 · 21:$60,062.60 · 1H:$59,981.56` | `5,15` | `OK` |
| Daily / Weekly VWAP (Z) | `D:$59,926.04 (+0.72σ) | W:$59,968.47` | `4,11,15` | `OK` |
| RSI(14) 1D / 4H & 4H ROC12 | `1D:30.6 · 4H:49.7 · ROC:+1.08%` | `3,7,20` | `OK` |
| ADX(14) 1D/4H & ATR(14) 1D/4H/1H | `ADX 1D:48.2 4H:13.8 | ATR:$2,822.61/$893.13/$442.48` | `0,1,2,8,13,18,20` | `OK` |
| 4H ATR(14)% Pctile & RelVol(20) | `ATR%:1.70% (18th pct/120b) · RelVol:0.84x` | `0,1,2,20` | `OK` |
| Macro 30D VAH / POC / VAL | `$68,271.61 / $59,800.16 / $55,890.26` | `1,3,6,11,19` | `OK` |
| Structure (L20/H20, PW, Asia) | `4H:$55,130.00-$74,217.49 | PW:$57,300.38-$64,603.12 | Asia:$59,501.23-$60,301.43` | `0,8,11,19` | `OK` |

## 2. ORDER FLOW, FOOTPRINT & LIQUIDITY
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Spot/Perp CVD (15m / 1h) | `15m:+42.6/-54.2 | 1h:+172.8/-210.9 BTC` | `1,8,15` | `OK` |
| Spot/Perp CVD (4h / 24h) | `4h:+380.1/-23.0 | 24h:+1528.5/+665.4 BTC` | `0,1,15,16,17` | `OK` |
| Spot CVD Slopes (7D / 14D) | `7D:+3,855.6 BTC | 14D:-3,309.8 BTC` | `17` | `OK` |
| Session / UTC-Day CVD | `Sess S:+0.0 P:+0.0 | Day S:+486.4 P:+1911.9` | `REST 15m` | `OK` |
| 24H Z-Scores (z_S / z_F / D) | `z_S:+0.95 · z_F:+0.66 · D:+0.29` | `1,19` | `OK` |
| 15m Footprint Delta / Stack | `Δ:+42.6 BTC (Prev:+0.0) · Stacks:0` | `1,11` | `OK` |
| Coinbase Premium ($ / % / Z) | `-78.5$ (-0.131%, Z=-1.65)` | `1,11,15` | `OK` |
| Cross-Exch 24H Spot Vol (BN/CB) | `BN:19,238 · CB:10,138 · Tot:29,375 BTC` | `1,11,Macro` | `OK` |
| L2 Depth ±1%/±2%, OBI & Spread | `1%:0.85x · 2%:3.09x · Spr:0.0017bps · OBI:-8.2%` | `16,Macro` | `OK` |
| Tactical 7D / Session 24H VP | `7D:$60,991.16/$59,836.50/$59,217.94 | 24H:$60,696.98/$59,819.09/$59,637.45` | `1,11` | `OK` |
| 30D VA Pos% & Dist to VAL | `33.9% | +7.51% (+9.48 ATR)` | `1` | `OK` |
| SLSP Support / Resistance | `Sup:$59,933.39 | Res:$61,118.31` | `13` | `OK` |

## 3. DERIVATIVES, OPTIONS & LIQUIDATIONS
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| BN Open Interest (BTC / USD) | `103,370 BTC ($6.20B)` | `0,1,4,15,17` | `OK` |
| Cross-Exch Perp OI & Funding | `172,385 BTC ($10.34B) · F:+0.0100% [BN+BYB+OKX 3/3]` | `Macro,15` | `OK` |
| Hyperliquid Perp OI & Funding | `35,352 BTC ($2.12B) · F:+0.0100% [HL DEX]` | `Macro,15` | `OK` |
| OI Δ% (15m/1h/4h/24h) & Quad | `-0.03%/-0.37%/+1.42%/-2.72% | SHORT_COVERING_BOUNCE (Price Up / OI Down)` | `1,4,8,11,12,15,17` | `OK` |
| Funding 8H% / Ann% / 90D Pct | `+0.0100% (+10.9%/yr) · 90D Pct:48.1%` | `0,4,9,11,15,16,19,20` | `OK` |
| Perp Basis ($ / Ann %) | `-21.7$ (-0.036% | Carry:+10.50%/yr)` | `1,4` | `OK` |
| 5m Taker L/S & Top/Glb Acct | `5m:0.654 (Δ:-29.2) | Top:2.01(67L) · Glb:2.89` | `1,2,15,16` | `OK` |
| Options OI & Put/Call (Deribit) | `P/C:0.788 · TotOI:371,595 BTC` | `Macro,19` | `OK` |
| Options IV Term & Skew (Deribit) | `F:46.8% · B:44.0% · 25dSk:+6.0%` | `Macro,6,19` | `OK` |
| Vol: DVOL, RV20, GK & BBW% | `DVOL:47.5 · RV20:43.5% · GK:56.1% · BBW:74% · Sk20:-0.87` | `0,4,6,16,19` | `OK` |
| Upper / Lower Liq Magnet | `Up:$76,334.44 | Dn:$59,004.48` | `0,2,13,17` | `OK` |
| Magnet Ratios & LSCE | `Imm:1.81x · Ladder:1.37x · Pull:0.55x · LSCE:UNTESTED` | `13,17` | `OK` |
| Modeled Liq Ladder (10x-100x) | `Up[10x:$66,094.63($77M) / 25x:$62,489.47($102M) / 50-100x:$60,686.89($194M)] | Dn[100x:$59,485.17($350M) / 25x:$57,682.59($369M) / 10x:$54,077.43($258M)] [Modeled] (L/S:global_account_ls_ratio)` | `17` | `OK` |
| Liquidations (1H / 24H) & Flush | `DATA UNAVAILABLE` | `0,8,12,13` | `UNAVAILABLE` |

## 4. ON-CHAIN, ETF & STABLECOIN FLOWS
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| MVRV Ratio (On-Chain / Proxy) | `1.128 [CoinMetrics 2026-12-01]` | `Macro,16` | `OK` |
| On-Chain SOPR / aSOPR | `DATA UNAVAILABLE` | `16` | `UNAVAILABLE` |
| Exchange Netflow 24H (CM) | `Net:+5,691.3 BTC (+$339.2M) | In:22,758 Out:17,066` | `Macro,16` | `OK` |
| BTC Exchange Reserves (CM) | `2,727,284 BTC (2026-12-01)` | `Macro,16` | `OK` |
| Stablecoins USDT+USDC Supply | `$241.93B (USDT:$173.17B · USDC:$68.76B)` | `Macro` | `OK` |
| Stablecoin Net Issuance (7D/30D) | `7D:-1.30B · 30D:-8.97B` | `Macro` | `OK` |
| US Spot ETF Flow (Farside 1D/3D) | `1D:+$0 | 3D:-$737.9M | 5D:-$1.58B` | `2,13` | `OK` |
| US ETF Tape Proxy (IBIT+FBTC) | `1DVol:$1.97B · 5D:-$1.80B [PROXY]` | `Macro,2,13` | `PROXY` |
| Power-Law Fair & ATH DD% | `$151,506.37 (-60.3%) | DD:-52.4%` | `3` | `OK` |
| MTF MACD (1D / 1H Status) | `1D=positive_slope (1D Trend Active) | 1H=negative_slope / NEUTRAL` | `13,16,18` | `OK` |

## 5. MACRO, CREDIT & US LIQUIDITY
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| US SOFR Rate & Vol (NY Fed) | `4.03% (Vol:$3,445B)` | `Macro` | `OK` |
| Fed ON RRP Balance (NY Fed) | `$0.57B` | `Macro` | `OK` |
| Credit Spread HYG/LQD & 5D% | `0.7413 (+0.68% 5D)` | `Macro,3` | `OK` |
| DXY / US 10Y (^TNX) | `104.71 (RISING (+0.90 over 5d)) | 10Y:5.05%` | `3,13` | `OK` |
| TIPS Real (DFII10) / BEI | `DATA UNAVAILABLE` | `3,13` | `UNAVAILABLE` |
| S&P 500 / Nasdaq (1D%) | `SPX:7,404 (+0.81%) | NDX:24,800` | `3,13` | `OK` |
| VIX / Brent Crude (BZ=F) | `VIX:19.49 | Brent:$96.45` | `3,13` | `OK` |
| BTC-SPX Corr (20D / 60D) | `20D:+0.43 | 60D:+0.76` | `3` | `OK` |
| Fear & Greed / BTC Dom% | `F&G:12 (Extreme Fear) | Dom:57.70%` | `3,13` | `OK` |
| USD Macro Calendar (High) | `Average Hourly Earnings m/m (in 49.1h Fc:0.3%) | Non-Farm Employment Change (in 49.1h Fc:92K) (+1 more)` | `Macro` | `OK` |
| Manual Context Overrides | `Legacy_200D_Veto_Override: IGNORED (Tab1_Flag=True) · Filter=NONE_SIGNIFICANT` | `2,13` | `OK` |

## 6. QUANT FEATURES, FEED HEALTH & ARCHIVE
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Rough Path Lévy (A_SP / MM) | `4H A_SP:+0.4555 | MM PriceFlow:-0.8256 · Rough:1.500` | `5,19` | `OK` |
| Hurst / Kalman Vel / FracDiff | `H:0.656 · KVel:+0.90 · d:0.15` | `5,6` | `OK` |
| Hilbert Cycle / TD9 / TellTale | `Cyc:8.0b · TD(1H/4H):1/1 · RV(15m/5m):0.92/N/A` | `5,9,13` | `OK` |
| VCR 72H & TSFM Disp% | `VCR:9.34 | Disp:1.28%` | `6` | `OK` |
| Open FVGs & Sweep FSM | `FVGs:5 | FSM:None (0/12)` | `1,8` | `OK` |
| WebSocket Feeds & Warmup | `Spot:SYNC (no tick) | Perp:SYNC (no tick) | CB:SYNC (12s ago) | Warm:YES` | `Live Feeds` | `STALE` |
| Spot Klines (1W/1D/4H/1H/15m) | `1W:100 1D:500 bars · 12-02 00:00 UTC | 4H:500 1H:720 15m:240` | `All Tabs` | `OK` |
| Perp Klines / Est. Excluded | `1D:101 · 1H:720 · 15m:240 (Excl=399)` | `1,4,11,15,19` | `OK` |
| Closed 4H Anchor (Tab 19/20) | `2026-12-02 12:00:00 UTC` | `18,19,20` | `OK` |
| B1/B2 Rec & Companion Liq | `Rec:PASS (0s delta) | Liq:N/A` | `8,13,17` | `OK` |
| Telemetry History Archive (SQLite) | `96 bars logged (Last: 2026-12-02 12:00:00 UTC)` | `DB Archive` | `OK` |

## 7. RECENT CLOSED-4H SNAPSHOT TRAJECTORY (SQLITE ARCHIVE)
| Closed 4H Bar (UTC) | Spot ($) | 24H Spot/Perp CVD | Cross-Exch Perp OI & Funding | Funding 8H% / 90D Pct | MVRV Ratio |
|---|---|---|---|---|---|
| `2026-12-02 12:00:00 UTC` | `$60,086.03` | `24h:+1528.5/+665.4 BTC` | `172,385 BTC ($10.34B) · F:+0.0100% [BN+BYB+OKX 3/3]` | `+0.0100% (+10.9%/yr) · 90D Pct:48.1%` | `1.128 [CoinMetrics 2026-12-01]` |
| `2026-12-02 08:00:00 UTC` | `$59,975.12` | `24h:+1260.4/+1168.6 BTC` | `170,850 BTC ($10.23B) · F:+0.0051% [BN+BYB+OKX 3/3]` | `+0.0041% (+4.5%/yr) · 90D Pct:48.1%` | `1.128 [CoinMetrics 2026-12-01]` |
| `2026-12-02 04:00:00 UTC` | `$59,760.23` | `24h:+1294.6/+2458.5 BTC` | `171,457 BTC ($10.24B) · F:+0.0025% [BN+BYB+OKX 3/3]` | `+0.0025% (+2.7%/yr) · 90D Pct:77.8%` | `1.128 [CoinMetrics 2026-12-01]` |
| `2026-12-02 00:00:00 UTC` | `$59,676.01` | `24h:+3074.6/+1714.8 BTC` | `170,665 BTC ($10.17B) · F:+0.0044% [BN+BYB+OKX 3/3]` | `+0.0029% (+3.2%/yr) · 90D Pct:77.8%` | `1.126 [CoinMetrics 2026-11-30]` |
| `2026-12-01 16:00:00 UTC` | `$60,789.74` | `24h:+2029.9/+3008.7 BTC` | `172,291 BTC ($10.46B) · F:+0.0063% [BN+BYB+OKX 3/3]` | `+0.0060% (+6.6%/yr) · 90D Pct:76.3%` | `1.126 [CoinMetrics 2026-11-30]` |
| `2026-12-01 12:00:00 UTC` | `$61,009.40` | `24h:+1480.5/+1495.1 BTC` | `174,047 BTC ($10.63B) · F:+0.0094% [BN+BYB+OKX 3/3]` | `+0.0094% (+10.3%/yr) · 90D Pct:68.1%` | `1.126 [CoinMetrics 2026-11-30]` |

### 7A. 500-BAR MARKET STRUCTURE & HISTORICAL S/R ZONES (`1D / 4H / 1H`)
| TF (Bars) | Swing Structure | Last Swing Pivots | Latest BOS | Resistance Zones (Above Spot) | Support Zones (Below Spot) |
|---|---|---|---|---|---|
| `1D (499)` | `DOWNTREND (LH/LL)` | `SH:$81,196.01 (11-04) · SL:$55,130.00 (11-21)` | `BOS Down < $79,800.00 (10-29)` | `$62,440.17 (3x), $65,182.19 (5x), $67,124.15 (2x)` | `$60,000.00 (1x), $59,130.91 (1x), $57,957.60 (2x)` |
| `4H (499)` | `MIXED (HH/LL)` | `SH:$61,500.00 (12-01 08:00) · SL:$57,873.00 (11-30 20:00)` | `BOS Down < $58,237.00 (11-30 16:00)` | `$61,374.13 (3x), $62,105.96 (3x), $63,620.51 (2x)` | `$58,514.68 (2x), $57,586.69 (2x), $55,130.00 (1x)` |
| `1H (500)` | `MIXED (HH/LL)` | `SH:$61,500.00 (12-01 11:00) · SL:$59,501.23 (12-02 03:00)` | `BOS Down < $60,136.82 (12-01 22:00)` | `$60,291.96 (12x), $61,532.71 (11x), $62,377.43 (4x)` | `$59,023.06 (10x), $57,650.58 (3x), $55,130.00 (1x)` |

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
| `2026-12-02 08:00` | `$60,190.00` | `$60,751.05` | `$59,585.53` | `$60,026.04` | `-0.27%` | `2,928` |
| `2026-12-02 04:00` | `$59,860.18` | `$60,301.43` | `$59,679.06` | `$60,190.00` | `+0.55%` | `2,438` |
| `2026-12-02 00:00` | `$59,696.32` | `$60,122.85` | `$59,501.23` | `$59,860.18` | `+0.27%` | `2,982` |
| `2026-12-01 20:00` | `$60,660.90` | `$60,688.74` | `$59,550.00` | `$59,696.32` | `-1.59%` | `2,425` |
| `2026-12-01 16:00` | `$61,035.66` | `$61,142.01` | `$60,352.45` | `$60,660.90` | `-0.61%` | `3,161` |
| `2026-12-01 12:00` | `$61,222.53` | `$61,402.57` | `$60,136.82` | `$61,035.67` | `-0.31%` | `5,523` |
| `2026-12-01 08:00` | `$60,697.84` | `$61,500.00` | `$60,573.24` | `$61,222.53` | `+0.86%` | `3,709` |
| `2026-12-01 04:00` | `$60,567.20` | `$60,760.00` | `$60,243.50` | `$60,697.85` | `+0.22%` | `3,223` |
| `2026-12-01 00:00` | `$59,612.77` | `$60,628.04` | `$59,266.66` | `$60,567.19` | `+1.60%` | `5,388` |
| `2026-11-30 20:00` | `$58,104.00` | `$59,807.99` | `$57,873.00` | `$59,612.76` | `+2.60%` | `4,470` |
| `2026-11-30 16:00` | `$58,894.66` | `$59,459.21` | `$58,050.00` | `$58,104.01` | `-1.34%` | `4,992` |
| `2026-11-30 12:00` | `$59,384.76` | `$59,929.69` | `$58,463.10` | `$58,894.67` | `-0.83%` | `5,793` |

**1H Closed Candles (Last 12 of 719 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-12-02 11:00` | `$59,639.80` | `$60,104.55` | `$59,632.56` | `$60,026.04` | `+0.65%` | `699` |
| `2026-12-02 10:00` | `$59,709.72` | `$59,765.52` | `$59,585.53` | `$59,639.80` | `-0.12%` | `659` |
| `2026-12-02 09:00` | `$60,082.31` | `$60,085.84` | `$59,648.42` | `$59,709.73` | `-0.62%` | `577` |
| `2026-12-02 08:00` | `$60,190.00` | `$60,751.05` | `$59,955.62` | `$60,082.30` | `-0.18%` | `992` |
| `2026-12-02 07:00` | `$59,891.85` | `$60,249.33` | `$59,679.06` | `$60,190.00` | `+0.50%` | `577` |
| `2026-12-02 06:00` | `$59,921.15` | `$59,984.08` | `$59,767.22` | `$59,891.86` | `-0.05%` | `560` |
| `2026-12-02 05:00` | `$60,152.91` | `$60,258.01` | `$59,808.22` | `$59,921.15` | `-0.39%` | `566` |
| `2026-12-02 04:00` | `$59,860.18` | `$60,301.43` | `$59,824.00` | `$60,152.90` | `+0.49%` | `734` |
| `2026-12-02 03:00` | `$59,792.58` | `$59,974.41` | `$59,501.23` | `$59,860.18` | `+0.11%` | `680` |
| `2026-12-02 02:00` | `$59,711.38` | `$60,122.85` | `$59,599.26` | `$59,792.58` | `+0.14%` | `898` |
| `2026-12-02 01:00` | `$59,864.78` | `$59,874.18` | `$59,628.10` | `$59,711.38` | `-0.26%` | `621` |
| `2026-12-02 00:00` | `$59,696.32` | `$59,891.54` | `$59,584.09` | `$59,864.79` | `+0.28%` | `784` |

### 7C. MODELED LIQUIDATION LADDER (`10x-100x`) & USD MACRO CALENDAR
**6-Tier Modeled Liquidation Ladder (`global_account_ls_ratio`):**
| Tier | Side | Level ($) | Dist% | Est Pool ($M) |
|---|---|---|---|---|
| `10x Shorts` | `UPPER` | `$66,094.63` | `+10.00%` | `$76.6M` |
| `25x Shorts` | `UPPER` | `$62,489.47` | `+4.00%` | `$102.2M` |
| `50-100x Shorts` | `UPPER` | `$60,686.89` | `+1.00%` | `$193.8M` |
| `100x Longs` | `LOWER` | `$59,485.17` | `-1.00%` | `$350.0M` |
| `25x Longs` | `LOWER` | `$57,682.59` | `-4.00%` | `$369.2M` |
| `10x Longs` | `LOWER` | `$54,077.43` | `-10.00%` | `$258.4M` |

**Upcoming USD High-Impact Macro Events (`-60m` to `+7d`):**
| Event | Time (UTC) | Countdown | Forecast | Previous |
|---|---|---|---|---|
| `Average Hourly Earnings m/m` | `2026-12-04T13:30:00Z` | `in 49.1h` | `0.3%` | `0.4%` |
| `Non-Farm Employment Change` | `2026-12-04T13:30:00Z` | `in 49.1h` | `92K` | `165K` |
| `Unemployment Rate` | `2026-12-04T13:30:00Z` | `in 49.1h` | `4.1%` | `4.1%` |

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
