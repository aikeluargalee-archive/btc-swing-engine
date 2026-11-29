# TAB [D: DATA HUB] | CONSOLIDATED DATA-ONLY TELEMETRY REPORT
**Retrieval Time (UTC):** `2026-11-29 17:31:13 UTC`  |  **Retrieval Time (SGT):** `2026-11-30 01:31:13 SGT (UTC+8)`
**Spot Price (BTCUSDT):** `$59,907.11`  |  **Coverage:** `OK=65/71 | UNAVAILABLE=4 | STALE=1 (Genuine=0, Expected_Headless_WS_Offline=1) | PROXY/STATIC=1`
**24H Range:** `$58,237.00 - $60,241.19`  |  **Returns (24H / 7D / 30D):** `+0.85% / -2.23% / -22.57%`
**Archive (SQLite):** `81 closed-4H snapshots (Last: 2026-11-29 16:00:00 UTC)`

## 0. BIDIRECTIONAL REGIME ROUTER (GATE 0 — DUAL-INVENTORY SPOT WORKSTATION)
| Router Field | Value | Rule / Threshold |
|---|---|---|
| Latest Closed 1D Candle Close | `$59,373.34 (1D bar 2026-11-28 · closed 2026-11-29 00:00 UTC)` | `Same closed Binance Spot 1D series only (live candle excluded)` |
| Current 1D SMA 200 | `$71,765.34` | `200-bar SMA of same closed Binance Spot 1D series` |
| Distance vs 1D SMA 200 | `-17.27% (-$12,392.00)` | `(Closed 1D Close - 1D SMA 200) / 1D SMA 200` |
| 1D SMA 200 Position | `BELOW` | `BELOW if Closed 1D Close < 1D SMA 200 else ABOVE` |
| Closed 4H Market Structure (`7A`) | `UPTREND (HH/HL)` | `UPTREND / DOWNTREND / MIXED (500 closed 4H bars)` |
| 4H Downside BOS Status (`7A`) | `NO (BOS Up > $61,622.38 (11-27 04:00))` | `YES if latest closed 4H BOS is BOS Down else NO` |
| Upcoming Macro Event Caution (`7C`) | `CLEAR (>24h / NONE)` | `CAUTION (<24h USD high-impact event) else CLEAR` |
| Timestamp & Candle Closed Status | `2026-11-29 17:31:13 UTC | 2026-11-30 01:31:13 SGT (UTC+8) · Closed-Candle Inputs Only` | `Strict closed-bar verification gate` |

**BIDIRECTIONAL REGIME ROUTER STATUS:**
- **Active Route:** `TRANSITIONAL_RANGE`
- **Primary Active Rail:** `TWO_WAY_RANGE_HARVEST (BOUNDARY SWINGS)`
- **Active BTC Inventory (`Rail A: BTC -> USDT`):** `TWO-WAY HARVEST — CONVERT AT 7A RESISTANCE & UPPER 7C`
- **Active USDT Inventory (`Rail B: USDT -> BTC`):** `TWO-WAY HARVEST — DEPLOY AT 7A SUPPORT & LOWER 7C SWEEPS`
- **Condition A (`1D Close < 1D SMA 200`):** `YES`  |  **Condition B (`4H Downside Structure / BOS`):** `NO`

## 1. PRICE, TREND & MARKET STRUCTURE
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Binance Spot / Perp ($) | `$59,907.11 / $59,883.80` | `All Tabs` | `OK` |
| Coinbase Spot ($) | `$59,846.27` | `1,11,15,17` | `OK` |
| 1D SMA 200 / Slope | `$71,765.34 (-0.73%)` | `0,2,3,11,15,18` | `OK` |
| 1D SMA 50 / EMA 50 | `$73,879.54 / $70,227.52` | `0,2,4,15,18,20` | `OK` |
| 1D EMA 21 / 1W EMA 50 | `$64,272.12 / $77,712.30` | `3,18` | `OK` |
| 4H EMA 50 / EMA 200 | `$60,665.07 / $67,763.71` | `7,13,18,20` | `OK` |
| Grok EMA 9/21 & 1H SMA200 | `9:$59,641.69 · 21:$59,483.26 · 1H:$60,231.94` | `5,15` | `OK` |
| Daily / Weekly VWAP (Z) | `D:$59,267.78 (+1.36σ) | W:$60,418.88` | `4,11,15` | `OK` |
| RSI(14) 1D / 4H & 4H ROC12 | `1D:28.3 · 4H:50.0 · ROC:-0.22%` | `3,7,20` | `OK` |
| ADX(14) 1D/4H & ATR(14) 1D/4H/1H | `ADX 1D:50.4 4H:19.0 | ATR:$2,883.37/$858.85/$402.92` | `0,1,2,8,13,18,20` | `OK` |
| 4H ATR(14)% Pctile & RelVol(20) | `ATR%:1.53% (21th pct/120b) · RelVol:1.81x` | `0,1,2,20` | `OK` |
| Macro 30D VAH / POC / VAL | `BIMODAL (Peaks: $59,800.16 & $64,796.15 — single VA UNAVAILABLE)` | `1,3,6,11,19` | `UNAVAILABLE` |
| Structure (L20/H20, PW, Asia) | `4H:$55,130.00-$75,568.18 | PW:$55,130.00-$65,696.16 | Asia:$59,126.73-$59,647.05` | `0,8,11,19` | `OK` |

## 2. ORDER FLOW, FOOTPRINT & LIQUIDITY
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Spot/Perp CVD (15m / 1h) | `15m:+0.4/+35.7 | 1h:+40.0/+246.6 BTC` | `1,8,15` | `OK` |
| Spot/Perp CVD (4h / 24h) | `4h:+126.3/+1062.2 | 24h:-139.0/+446.4 BTC` | `0,1,15,16,17` | `OK` |
| Spot CVD Slopes (7D / 14D) | `7D:+1,939.8 BTC | 14D:-5,614.1 BTC` | `17` | `OK` |
| Session / UTC-Day CVD | `Sess S:+0.0 P:+0.0 | Day S:-58.0 P:+106.8` | `REST 15m` | `OK` |
| 24H Z-Scores (z_S / z_F / D) | `z_S:-0.02 · z_F:+0.36 · D:-0.39` | `1,19` | `OK` |
| 15m Footprint Delta / Stack | `Δ:+0.4 BTC (Prev:+0.0) · Stacks:0` | `1,11` | `OK` |
| Coinbase Premium ($ / % / Z) | `-60.8$ (-0.102%, Z=+0.67)` | `1,11,15` | `OK` |
| Cross-Exch 24H Spot Vol (BN/CB) | `BN:13,660 · CB:4,705 · Tot:18,365 BTC` | `1,11,Macro` | `OK` |
| L2 Depth ±1%/±2%, OBI & Spread | `1%:1.02x · 2%:1.10x · Spr:0.0017bps · OBI:+1.0%` | `16,Macro` | `OK` |
| Tactical 7D / Session 24H VP | `7D:$61,469.03/$59,947.62/$58,973.92 | 24H:$59,656.63/$59,389.41/$58,654.54` | `1,11` | `OK` |
| 30D VA Pos% & Dist to VAL | `BIMODAL — DATA UNAVAILABLE` | `1` | `UNAVAILABLE` |
| SLSP Support / Resistance | `Sup:$58,965.73 | Res:$59,982.54` | `13` | `OK` |

## 3. DERIVATIVES, OPTIONS & LIQUIDATIONS
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| BN Open Interest (BTC / USD) | `99,613 BTC ($5.96B)` | `0,1,4,15,17` | `OK` |
| Cross-Exch Perp OI & Funding | `167,267 BTC ($10.01B) · F:+0.0070% [BN+BYB+OKX 3/3]` | `Macro,15` | `OK` |
| Hyperliquid Perp OI & Funding | `39,400 BTC ($2.36B) · F:+0.0100% [HL DEX]` | `Macro,15` | `OK` |
| OI Δ% (15m/1h/4h/24h) & Quad | `+0.01%/-0.53%/-0.67%/-0.30% | LONG_LIQUIDATION_FLUSH (Price Down / OI Down)` | `1,4,8,11,12,15,17` | `OK` |
| Funding 8H% / Ann% / 90D Pct | `+0.0074% (+8.1%/yr) · 90D Pct:51.1%` | `0,4,9,11,15,16,19,20` | `OK` |
| Perp Basis ($ / Ann %) | `-23.3$ (-0.039% | Carry:+7.60%/yr)` | `1,4` | `OK` |
| 5m Taker L/S & Top/Glb Acct | `5m:2.162 (Δ:+6.5) | Top:2.07(67L) · Glb:3.04` | `1,2,15,16` | `OK` |
| Options OI & Put/Call (Deribit) | `P/C:0.813 · TotOI:344,336 BTC` | `Macro,19` | `OK` |
| Options IV Term & Skew (Deribit) | `F:51.7% · B:46.7% · 25dSk:+7.8%` | `Macro,6,19` | `OK` |
| Vol: DVOL, RV20, GK & BBW% | `DVOL:53.3 · RV20:44.5% · GK:52.0% · BBW:86% · Sk20:-0.55` | `0,4,6,16,19` | `OK` |
| Upper / Lower Liq Magnet | `Up:$76,334.44 | Dn:$58,828.78` | `0,2,13,17` | `OK` |
| Magnet Ratios & LSCE | `Imm:1.81x · Ladder:1.38x · Pull:0.55x · LSCE:UNTESTED` | `13,17` | `OK` |
| Modeled Liq Ladder (10x-100x) | `Up[10x:$65,897.82($72M) / 25x:$62,303.39($96M) / 50-100x:$60,506.18($194M)] | Dn[100x:$59,308.04($350M) / 25x:$57,510.83($359M) / 10x:$53,916.40($252M)] [Modeled] (L/S:global_account_ls_ratio)` | `17` | `OK` |
| Liquidations (1H / 24H) & Flush | `DATA UNAVAILABLE` | `0,8,12,13` | `UNAVAILABLE` |

## 4. ON-CHAIN, ETF & STABLECOIN FLOWS
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| MVRV Ratio (On-Chain / Proxy) | `1.120 [CoinMetrics 2026-11-28]` | `Macro,16` | `OK` |
| On-Chain SOPR / aSOPR | `DATA UNAVAILABLE` | `16` | `UNAVAILABLE` |
| Exchange Netflow 24H (CM) | `Net:+3,775.2 BTC (+$224.0M) | In:20,671 Out:16,895` | `Macro,16` | `OK` |
| BTC Exchange Reserves (CM) | `2,713,341 BTC (2026-11-28)` | `Macro,16` | `OK` |
| Stablecoins USDT+USDC Supply | `$243.00B (USDT:$173.50B · USDC:$69.50B)` | `Macro` | `OK` |
| Stablecoin Net Issuance (7D/30D) | `7D:-0.37B · 30D:-8.80B` | `Macro` | `OK` |
| US Spot ETF Flow (Farside 1D/3D) | `1D:-$389.0M | 3D:-$1.07B | 5D:-$2.31B` | `2,13` | `OK` |
| US ETF Tape Proxy (IBIT+FBTC) | `1DVol:$1.73B · 5D:-$2.21B [PROXY]` | `Macro,2,13` | `PROXY` |
| Power-Law Fair & ATH DD% | `$151,140.11 (-60.4%) | DD:-52.5%` | `3` | `OK` |
| MTF MACD (1D / 1H Status) | `1D=positive_slope (1D Trend Active) | 1H=positive_slope CROSS` | `13,16,18` | `OK` |

## 5. MACRO, CREDIT & US LIQUIDITY
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| US SOFR Rate & Vol (NY Fed) | `3.95% (Vol:$3,145B)` | `Macro` | `OK` |
| Fed ON RRP Balance (NY Fed) | `$0.35B` | `Macro` | `OK` |
| Credit Spread HYG/LQD & 5D% | `0.7366 (-0.78% 5D)` | `Macro,3` | `OK` |
| DXY / US 10Y (^TNX) | `104.03 (NEUTRAL / FLAT (+0.11 over 5d)) | 10Y:4.94%` | `3,13` | `OK` |
| TIPS Real (DFII10) / BEI | `Real:+2.79% | BEI:2.15%` | `3,13` | `OK` |
| S&P 500 / Nasdaq (1D%) | `SPX:7,297 (+1.60%) | NDX:24,130` | `3,13` | `OK` |
| VIX / Brent Crude (BZ=F) | `VIX:23.81 | Brent:$90.84` | `3,13` | `OK` |
| BTC-SPX Corr (20D / 60D) | `20D:+0.58 | 60D:+0.77` | `3` | `OK` |
| Fear & Greed / BTC Dom% | `F&G:11 (Extreme Fear) | Dom:58.60%` | `3,13` | `OK` |
| USD Macro Calendar (High) | `Average Hourly Earnings m/m (in 116.0h Fc:0.3%) | Non-Farm Employment Change (in 116.0h Fc:92K) (+1 more)` | `Macro` | `OK` |
| Manual Context Overrides | `Legacy_200D_Veto_Override: IGNORED (Tab1_Flag=True) · Filter=NONE_SIGNIFICANT` | `2,13` | `OK` |

## 6. QUANT FEATURES, FEED HEALTH & ARCHIVE
| Metric | Value | Source Tabs | Status |
|---|---|---|---|
| Rough Path Lévy (A_SP / MM) | `4H A_SP:-3.5906 | MM PriceFlow:-0.5554 · Rough:111.910` | `5,19` | `OK` |
| Hurst / Kalman Vel / FracDiff | `H:0.400 · KVel:-5.80 · d:0.20` | `5,6` | `OK` |
| Hilbert Cycle / TD9 / TellTale | `Cyc:15.0b · TD(1H/4H):6/2 · RV(15m/5m):0.01/N/A` | `5,9,13` | `OK` |
| VCR 72H & TSFM Disp% | `VCR:4.12 | Disp:1.28%` | `6` | `OK` |
| Open FVGs & Sweep FSM | `FVGs:6 | FSM:None (0/12)` | `1,8` | `OK` |
| WebSocket Feeds & Warmup | `Spot:SYNC (no tick) | Perp:SYNC (no tick) | CB:SYNC (11s ago) | Warm:YES` | `Live Feeds` | `STALE` |
| Spot Klines (1W/1D/4H/1H/15m) | `1W:100 1D:500 bars · 11-29 00:00 UTC | 4H:500 1H:720 15m:240` | `All Tabs` | `OK` |
| Perp Klines / Est. Excluded | `1D:100 · 1H:720 · 15m:240 (Excl=400)` | `1,4,11,15,19` | `OK` |
| Closed 4H Anchor (Tab 19/20) | `2026-11-29 16:00:00 UTC` | `18,19,20` | `OK` |
| B1/B2 Rec & Companion Liq | `Rec:PASS (0s delta) | Liq:N/A` | `8,13,17` | `OK` |
| Telemetry History Archive (SQLite) | `81 bars logged (Last: 2026-11-29 16:00:00 UTC)` | `DB Archive` | `OK` |

## 7. RECENT CLOSED-4H SNAPSHOT TRAJECTORY (SQLITE ARCHIVE)
| Closed 4H Bar (UTC) | Spot ($) | 24H Spot/Perp CVD | Cross-Exch Perp OI & Funding | Funding 8H% / 90D Pct | MVRV Ratio |
|---|---|---|---|---|---|
| `2026-11-29 16:00:00 UTC` | `$59,956.21` | `24h:-202.4/-288.3 BTC` | `167,380 BTC ($10.04B) · F:+0.0065% [BN+BYB+OKX 3/3]` | `+0.0070% (+7.7%/yr) · 90D Pct:51.1%` | `1.120 [CoinMetrics 2026-11-28]` |
| `2026-11-29 12:00:00 UTC` | `$58,900.00` | `24h:-164.3/-869.7 BTC` | `170,089 BTC ($10.02B) · F:+0.0017% [BN+BYB+OKX 3/3]` | `+0.0028% (+3.0%/yr) · 90D Pct:16.7%` | `1.120 [CoinMetrics 2026-11-28]` |
| `2026-11-29 08:00:00 UTC` | `$59,326.49` | `24h:+125.0/+1504.4 BTC` | `168,374 BTC ($9.99B) · F:+0.0027% [BN+BYB+OKX 3/3]` | `+0.0045% (+4.9%/yr) · 90D Pct:16.7%` | `1.120 [CoinMetrics 2026-11-28]` |
| `2026-11-29 04:00:00 UTC` | `$59,341.99` | `24h:-232.7/-747.9 BTC` | `167,717 BTC ($9.94B) · F:+0.0029% [BN+BYB+OKX 3/3]` | `+0.0049% (+5.4%/yr) · 90D Pct:54.4%` | `1.120 [CoinMetrics 2026-11-28]` |
| `2026-11-29 00:00:00 UTC` | `$59,275.14` | `24h:-171.3/-373.9 BTC` | `166,242 BTC ($9.85B) · F:+0.0052% [BN+BYB+OKX 3/3]` | `+0.0059% (+6.4%/yr) · 90D Pct:54.4%` | `1.129 [CoinMetrics 2026-11-27]` |
| `2026-11-28 16:00:00 UTC` | `$59,408.28` | `24h:-258.8/-950.3 BTC` | `165,873 BTC ($9.85B) · F:+0.0013% [BN+BYB+OKX 3/3]` | `+0.0003% (+0.3%/yr) · 90D Pct:42.2%` | `1.129 [CoinMetrics 2026-11-27]` |

### 7A. 500-BAR MARKET STRUCTURE & HISTORICAL S/R ZONES (`1D / 4H / 1H`)
| TF (Bars) | Swing Structure | Last Swing Pivots | Latest BOS | Resistance Zones (Above Spot) | Support Zones (Below Spot) |
|---|---|---|---|---|---|
| `1D (499)` | `DOWNTREND (LH/LL)` | `SH:$81,196.01 (11-04) · SL:$55,130.00 (11-21)` | `BOS Down < $79,800.00 (10-29)` | `$60,000.00 (1x), $62,440.17 (3x), $65,182.19 (5x)` | `$59,130.91 (1x), $57,957.60 (2x), $55,130.00 (1x)` |
| `4H (499)` | `UPTREND (HH/HL)` | `SH:$62,248.91 (11-27 08:00) · SL:$58,792.37 (11-27 12:00)` | `BOS Up > $61,622.38 (11-27 04:00)` | `$61,985.07 (4x), $63,620.51 (2x), $64,603.12 (1x)` | `$58,792.37 (1x), $57,300.38 (1x), $55,130.00 (1x)` |
| `1H (500)` | `DOWNTREND (LH/LL)` | `SH:$59,647.05 (11-29 07:00) · SL:$58,237.00 (11-29 10:00)` | `BOS Up > $59,647.05 (11-29 13:00)` | `$60,271.47 (10x), $61,595.54 (9x), $62,377.43 (4x)` | `$58,995.67 (8x), $57,539.36 (2x), $55,130.00 (1x)` |

### 7B. RECENT CLOSED KLINES — OHLCV PRICE ACTION (`1D`×7, `4H`×12, `1H`×12)
**1D Closed Candles (Last 7 of 499 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-11-28` | `$59,923.10` | `$60,266.01` | `$58,934.56` | `$59,373.34` | `-0.92%` | `9,468` |
| `2026-11-27` | `$60,577.18` | `$62,248.91` | `$58,792.37` | `$59,923.10` | `-1.08%` | `21,003` |
| `2026-11-26` | `$60,458.00` | `$61,622.38` | `$59,915.00` | `$60,577.18` | `+0.20%` | `16,482` |
| `2026-11-25` | `$59,832.00` | `$60,568.01` | `$57,300.38` | `$60,458.01` | `+1.05%` | `26,999` |
| `2026-11-24` | `$61,270.92` | `$61,682.01` | `$59,260.00` | `$59,832.00` | `-2.35%` | `19,707` |
| `2026-11-23` | `$61,271.09` | `$64,603.12` | `$60,386.00` | `$61,270.93` | `-0.00%` | `27,494` |
| `2026-11-22` | `$60,215.78` | `$61,669.99` | `$58,768.51` | `$61,271.08` | `+1.75%` | `20,137` |

**4H Closed Candles (Last 12 of 499 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-11-29 12:00` | `$59,092.23` | `$60,189.81` | `$58,700.02` | `$59,984.30` | `+1.51%` | `4,494` |
| `2026-11-29 08:00` | `$59,381.11` | `$59,381.11` | `$58,237.00` | `$59,092.23` | `-0.49%` | `4,255` |
| `2026-11-29 04:00` | `$59,293.03` | `$59,647.05` | `$59,263.24` | `$59,381.12` | `+0.15%` | `1,890` |
| `2026-11-29 00:00` | `$59,373.34` | `$59,433.56` | `$59,126.73` | `$59,293.03` | `-0.14%` | `681` |
| `2026-11-28 20:00` | `$59,342.66` | `$59,458.01` | `$59,162.85` | `$59,373.34` | `+0.05%` | `1,356` |
| `2026-11-28 16:00` | `$59,496.71` | `$59,711.08` | `$59,230.94` | `$59,342.67` | `-0.26%` | `1,014` |
| `2026-11-28 12:00` | `$59,238.30` | `$59,574.00` | `$58,934.56` | `$59,496.72` | `+0.44%` | `1,645` |
| `2026-11-28 08:00` | `$59,832.00` | `$59,861.78` | `$59,047.96` | `$59,238.30` | `-0.99%` | `1,917` |
| `2026-11-28 04:00` | `$60,029.20` | `$60,088.05` | `$59,188.34` | `$59,832.00` | `-0.33%` | `2,229` |
| `2026-11-28 00:00` | `$59,923.10` | `$60,266.01` | `$59,834.38` | `$60,029.20` | `+0.18%` | `1,308` |
| `2026-11-27 20:00` | `$59,910.33` | `$59,925.98` | `$59,580.00` | `$59,923.10` | `+0.02%` | `1,496` |
| `2026-11-27 16:00` | `$60,116.97` | `$60,559.62` | `$59,513.30` | `$59,910.33` | `-0.34%` | `2,750` |

**1H Closed Candles (Last 12 of 719 available, Newest First):**
| Open Time (UTC) | Open | High | Low | Close | Chg% | Vol (BTC) |
|---|---|---|---|---|---|---|
| `2026-11-29 16:00` | `$59,984.30` | `$60,138.33` | `$59,882.09` | `$60,114.94` | `+0.22%` | `402` |
| `2026-11-29 15:00` | `$59,929.04` | `$60,072.43` | `$59,825.54` | `$59,984.30` | `+0.09%` | `430` |
| `2026-11-29 14:00` | `$59,676.75` | `$60,189.81` | `$59,560.87` | `$59,929.05` | `+0.42%` | `931` |
| `2026-11-29 13:00` | `$58,962.70` | `$60,102.51` | `$58,862.00` | `$59,678.33` | `+1.21%` | `2,176` |
| `2026-11-29 12:00` | `$59,092.23` | `$59,173.64` | `$58,700.02` | `$58,962.70` | `-0.22%` | `957` |
| `2026-11-29 11:00` | `$58,513.87` | `$59,206.81` | `$58,495.82` | `$59,092.23` | `+0.99%` | `928` |
| `2026-11-29 10:00` | `$58,644.55` | `$58,654.80` | `$58,237.00` | `$58,513.88` | `-0.22%` | `773` |
| `2026-11-29 09:00` | `$58,728.63` | `$58,910.91` | `$58,456.12` | `$58,644.56` | `-0.14%` | `798` |
| `2026-11-29 08:00` | `$59,381.11` | `$59,381.11` | `$58,440.28` | `$58,728.64` | `-1.10%` | `1,757` |
| `2026-11-29 07:00` | `$59,470.09` | `$59,647.05` | `$59,339.17` | `$59,381.12` | `-0.15%` | `186` |
| `2026-11-29 06:00` | `$59,576.81` | `$59,621.80` | `$59,453.25` | `$59,470.09` | `-0.18%` | `1,150` |
| `2026-11-29 05:00` | `$59,332.37` | `$59,626.56` | `$59,313.95` | `$59,576.82` | `+0.41%` | `399` |

### 7C. MODELED LIQUIDATION LADDER (`10x-100x`) & USD MACRO CALENDAR
**6-Tier Modeled Liquidation Ladder (`global_account_ls_ratio`):**
| Tier | Side | Level ($) | Dist% | Est Pool ($M) |
|---|---|---|---|---|
| `10x Shorts` | `UPPER` | `$65,897.82` | `+10.00%` | `$71.6M` |
| `25x Shorts` | `UPPER` | `$62,303.39` | `+4.00%` | `$95.5M` |
| `50-100x Shorts` | `UPPER` | `$60,506.18` | `+1.00%` | `$193.8M` |
| `100x Longs` | `LOWER` | `$59,308.04` | `-1.00%` | `$350.0M` |
| `25x Longs` | `LOWER` | `$57,510.83` | `-4.00%` | `$359.2M` |
| `10x Longs` | `LOWER` | `$53,916.40` | `-10.00%` | `$251.5M` |

**Upcoming USD High-Impact Macro Events (`-60m` to `+7d`):**
| Event | Time (UTC) | Countdown | Forecast | Previous |
|---|---|---|---|---|
| `Average Hourly Earnings m/m` | `2026-12-04T13:30:00Z` | `in 116.0h` | `0.3%` | `0.4%` |
| `Non-Farm Employment Change` | `2026-12-04T13:30:00Z` | `in 116.0h` | `92K` | `165K` |
| `Unemployment Rate` | `2026-12-04T13:30:00Z` | `in 116.0h` | `4.1%` | `4.1%` |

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
