# Flow Power Happy Hour optimiser (Home Assistant)

Maximises Flow Power Happy Hour earnings on a FoxESS KH10 + CQ6 (~38 kWh usable) without buying power back overnight, while planning to still have 40% in the battery at 08:00. Uses the `foxess_cloud` integration (>= 1.1.1) in this repo.

**SoC levels**
- `hh_morning_target_soc` (40%): the *plan*. Tonight's cut-off is sized so the battery should still be at this level at 08:00.
- `hh_floor_soc` (10%): the *hard* inverter floor. Kept lower on purpose, so a heavier-than-expected night drains a bit below 40% instead of importing at 42c (or at spike prices).

- `hh_cap_target_soc` (0 = off): an optional lower 08:00 plan used only to sell the high-rate kWh. See *Reaching the 15 kWh cap*.

Zero grid import can't be guaranteed by any schedule: big loads starting (aircon compressor, kettle) pull a few Wh before the inverter reacts, and anything above ~10 kW comes from the grid. Expect 0.2-0.4 kWh/day from that.

## Tariff it optimises for (Endeavour, Happy Hour Plus from 6 Nov 2026)
| Item | Rate |
|---|---|
| Export 17:30-21:30, first 15 kWh/day | 40c (35c on Happy Hour before 6 Nov 2026) |
| Export 17:30-21:30, above 15 kWh | 10c |
| Export all other times | 0c |
| Import (base rate, inc GST, before PEA) | 42.256c |
| Supply (inc GST) | 222.56c/day |

Feed-in is shown ex GST on the bill and isn't grossed up; usage and supply include GST. The optimiser only needs the 15 kWh cap; the rates matter for the reports (`flow_reports.yaml`), where they're helpers.

## How it works
1. **17:20** - computes a reserve SoC and writes tonight's schedule once via `foxess_cloud.set_schedule`:
   `reserve = 08:00 target + (overnight load avg x (1 + margin) [+ extra if tomorrow's forecast < threshold] [+ extra if a price spike is forecast overnight]) / usable kWh` (capped at 95%)
   Force discharge 17:30-21:29 at `hh_fd_power_w` (default 10 kW) with cut-off = `sensor.hh_cut_off_soc`: the reserve, less the gap between the 08:00 target and `hh_cap_target_soc` if that is set. The inverter's own cut-off enforces it. In Force Discharge the inverter outputs only the set power, and any house load above it comes from the grid, so keep this high.
   If a price spike overlaps 17:30-21:30, the evening block also gets `import_limit: 0`, so house load is never topped up from the grid while discharging.
2. **17:29** - presses *Refresh All Data* so the 17:30 export counter starts from fresh daily totals.
3. **15 kWh exported** (`utility_meter` reset at 17:30) - keeps selling at 10c only if surplus above reserve >= `hh_surplus_min_kwh` **and** tomorrow's solar is good. The 10c kWh stop at the full reserve, so if tonight's cut-off was lower the schedule is rewritten with the reserve. With no surplus it rewrites 17:30-21:29 as Self-use. Either way that is the second and final write.
4. **21:30 / 08:00** - learns overnight load 21:30-08:00 (EMA, alpha 0.25) and notifies if overnight import exceeds `hh_import_alert_kwh`. Uses never-resetting utility meters so the midnight reset of the daily sensors doesn't break the maths.
5. **08:00** - if SoC is below the lowest planned 08:00 level and the night started at the planned cut-off, adds 5 to `hh_margin_bump_pct` (learned extra margin) and notifies. Nights that started low don't count. A morning at or above plan takes 5 off again. Kept within 0-15, because the load average already follows heavy nights.

Cloud API budget: 2 schedule writes/day (4 calls each), one more each time vacation mode is switched during the window, + 1 forced refresh. Well within 1440/day.

**Granularity:** daily feed-in comes from the cloud report (~15 min), so the cap can overshoot by about 1 kWh. That energy sells at 10c and the reserve cut-off still holds, so the cost is small.

## Reaching the 15 kWh cap
Export stops at the cut-off, so the cut-off decides how much can be sold: about 0.38 kWh per 1% on a 38 kWh battery, plus evening solar, less house load while discharging. From a full battery, 15 kWh needs a cut-off of roughly 65-68% on a mild, sunny evening, and lower if the aircon is running.

With a 40% target the reserve only gets that low when the overnight average is under about 8 kWh. To sell the full 15 kWh more often, set `hh_cap_target_soc` (e.g. 30): the high-rate kWh may then plan down to that level at 08:00, while 10c sales still stop at the 40% reserve. It is ignored before a poor solar day, without a forecast, and before an overnight price spike. The trade-off is a lower battery in the morning, and some grid import if a very heavy night empties it to `hh_floor_soc`.

## Vacation mode
Turn on *Vacation mode* (Happy Hour tab, Controls, `input_boolean.hh_vacation_mode`) when the house is empty. Every evening from 17:30 the battery is sold down to `hh_vacation_soc` (35%), until it gets there or 21:30 comes, whatever tomorrow's solar forecast or overnight prices look like. It keeps selling at 10c after the 15 kWh cap. It stays on until you turn it off, including across restarts.

- It replaces the optimiser: only one is on at a time. Turning vacation mode on turns the optimiser off, turning it off turns the optimiser back on, and turning the optimiser on ends vacation mode. To stop both, turn vacation mode off, then the optimiser.
- Switching between 17:20 and 21:25 takes effect within seconds.
- 35% is the level where selling stops, not the 08:00 level: the house runs on the battery overnight, down to `hh_floor_soc` if needed. After a cloudy day it starts lower, so a run of them can mean some grid import.
- Overnight load and margin learning pause, so the plan still fits a normal night when you're back.

## Setup
1. Update the `foxess_cloud` integration to 1.1.1 and restart HA.
2. Copy `flow_happy_hour.yaml` to `config/packages/` and enable packages.
3. Replace the placeholder `fox_ess_inverter` in the YAML with your device's entity slug (default: `fox_ess_<serial in lower case>`).
4. Optional: add a PV forecast. The YAML uses the built-in **Forecast.Solar** sensor `sensor.energy_production_tomorrow` (Settings -> Devices & services -> Add -> Forecast.Solar). For Solcast (HACS, more accurate), replace it with `sensor.solcast_pv_forecast_forecast_tomorrow`. Without a forecast the package still works; it just can't hold extra back before cloudy days.
5. In **Developer Tools -> Actions**, run `foxess_cloud.get_schedule` (Return response) and confirm `properties` lists `fdsoc`/`fdpwr`/`secondworkmode`. On a KH10, `fd_pwr` max is 10500 W and SoC fields can't go below 10%.
6. Optional: add `flow_power_prices.yaml` for price-spike handling (see below).
7. Optional: add `flow_reports.yaml` for Flow-app-style Live / Days / Months / Bill reports (see below).
8. Optional: add the dashboard (see below).
9. Turn on `input_boolean.hh_dry_run` and `input_boolean.hh_enabled`, watch the notifications for 2-3 days, then turn dry run off.

## Dashboard (`dashboard.yaml`, optional)
Built-in cards only (no HACS). Settings -> Dashboards -> Add dashboard -> open it -> Edit -> Raw configuration editor, paste the file, then replace `fox_ess_inverter` with your slug.

Tabs (views) along the top, the first four laid out like the Flow Power app (two tiles per row):

| Tab | Shows |
|---|---|
| Live | Battery, wholesale price, export/import/load/solar power; today's export since 17:30, earnings tonight, total export and usage; 24 h demand vs price |
| Days | Pick a day (Previous / Today / Next or a date picker): exported 5:30-9:30pm, export earnings, exported in total, usage, price adjustment (PEA), total adjustment; 14-day bars |
| Months | Same tiles for the month; monthly comparison bars (12 months) |
| Bill | Since the bill start: usage and charge, supply, Happy Hour kWh (total and at each rate) and earnings, PEA, net before PEA, total adjustment, estimated bill; forecast to the end of the period; last bill vs HA; rates, bill settings, backfill and re-price |
| Happy Hour | Optimiser status (Tonight), graphs, controls, Flow prices and PEA, logbook |

Live / Days / Months / Bill need `flow_reports.yaml`; PEA and price tiles need `flow_power_prices.yaml`.

The logbook uses automation entity IDs derived from the aliases (e.g. `automation.happy_hour_arm_tonight`). If you renamed them, update the list.

## Tuning
| Setting | Default | When to change |
|---|---|---|
| `hh_morning_target_soc` | 40% | SoC you want left at 08:00 (backup + morning load) |
| `hh_cap_target_soc` | 0 (same as target) | Lower planned 08:00 SoC for the high-rate kWh only, to reach the 15 kWh cap more often |
| `hh_vacation_soc` | 35% | Where vacation mode stops selling |
| `hh_floor_soc` | 10% | Hard inverter floor; keep below the target so the battery, not the grid, covers a heavy night |
| `hh_reserve_margin_pct` | 15% | Base margin on the learned overnight load |
| `hh_margin_bump_pct` | 0% | Learned: +5 when 08:00 SoC misses the plan, -5 when it meets it (0-15). No manual reset needed |
| `hh_poor_solar_kwh` / `_extra_kwh` | 30 / 5 | Hold more back before cloudy days |
| `hh_surplus_min_kwh` | 3 | Minimum spare kWh worth selling at 10c |
| `hh_fd_power_w` | 10000 | Max 10500 on a KH10. Higher = less chance of house load being topped up from the grid while discharging. The inverter's export limit still applies |
| `hh_import_alert_kwh` | 0.5 | Overnight import that triggers an alert. Below ~0.3 it will alert most nights (load-step transients) |

Summer aircon: the overnight EMA adapts within a few nights, and the 08:00 check raises the margin if it's still short. For a known heatwave, temporarily raise `hh_reserve_margin_pct`.

The overnight load figure includes anything PV supplies after sunrise, so in summer it slightly over-reserves (safe side).

## Price spikes (`flow_power_prices.yaml`, optional)
Uses Flow Power's data API (kWatch) to see wholesale price spikes before they happen. On Flow your Happy Hour exports are paid a fixed rate, but anything you **import** during a spike is priced against it in your PEA, so the goal is zero imports while prices are high.

**Setup**
1. Flow Power app -> More -> **Web Data Access** -> turn the API key on.
2. Add to `secrets.yaml` (never commit these):
   ```yaml
   flow_power_api_key: "<your key>"
   flow_power_summary_payload: '{"nmi":"<your NMI>"}'
   ```
   Your NMI is on your bill, or from the API's `GetResidentialSites` method.
3. Copy `flow_power_prices.yaml` to `config/packages/` and reload.

**Entities**
| Entity | What |
|---|---|
| `sensor.flow_price_now` | Current NSW 5-min price, $/kWh (every 5 min) |
| `sensor.flow_price_forecast_max_24h` | Highest pre-dispatch price in the next 24 h |
| `sensor.flow_price_spike_start` / `_end` | First/last interval at or above `input_number.flow_spike_threshold` (default $1/kWh) |
| `binary_sensor.flow_price_spike_active` | On during a spike: add it as a condition to pool pump, EV, dishwasher automations |
| `sensor.flow_pea_30_days` (+ `_imports`) | Your 30-day PEA, c/kWh (negative = good) |
| `sensor.flow_load_weighted_price_30_days` | What your imports have cost on average, c/kWh |

**What it changes in Happy Hour**
- Spike overlapping 17:30-21:30: evening block written with `import_limit: 0`.
- Spike between 21:30 and 08:00: reserve gets `hh_spike_extra_kwh` (default 3 kWh).
- A notification when a new spike first appears in the forecast.

**API notes:** `POST https://api.kwatch.com.au/api/v1/<method>` with header `x-api-key`. Responses are a JSON string containing JSON. Prices are $/MWh. Timestamps are NEM time (+10:00, no daylight saving) and mark the **end** of each interval. Polling: 288 + 144 + 24 calls/day.

## Reports: Live / Days / Months / Bill (`flow_reports.yaml`, optional)
The Flow Power app's day and month tiles, rebuilt from local meters, plus a running bill. Needs `flow_happy_hour.yaml` (`hh_export_window`, `hh_import_total`); `flow_power_prices.yaml` adds PEA and price. The tabs are in `dashboard.yaml`.

**Flow's maths** (checked against the app: 20.85 kWh -> $5.83 for a day; 10.25 kWh usage at -20.74c and $95.87 earnings -> -$97.99 for a month)
| Tile | How |
|---|---|
| Exported 5:30-9:30pm | Happy Hour kWh, closed nightly at 21:30 |
| Export earnings | `min(window, cap) x high rate + max(window - cap, 0) x low rate`, summed per night |
| Exported in total | All export (`sensor.flow_export_total`, never-resetting meter on daily feed-in) |
| Electricity usage | Grid import (`hh_import_total`) |
| Price adjustment | `sensor.flow_pea_30_days`: Flow's **30-day rolling** PEA (provisional), not per day/month like the app |
| Total adjustment | usage x PEA / 100 - export earnings (negative = credit) |
| Exported at high / low rate (Bill tab) | Happy Hour kWh split at the daily cap (`min(window, cap)` / `max(window - cap, 0)`), the bill's two Happy Hour FiT lines |
| PEA (Bill tab) | usage x 30-day PEA / 100: provisional, moves until the bill |
| Net before PEA (Bill tab) | usage x import rate + days x supply - export earnings: the firm part |
| Estimated bill (Bill tab) | net before PEA + PEA (= usage x import rate + days x supply + total adjustment) |

Checked against the 10 Oct - 9 Nov 2026 bill: supply $2.2256 x 27 days = $60.09, 15 kWh/day at the high rate then 10c, line amounts inc GST, feed-in ex GST.

**How periods work.** Counters only go up: import, export, Happy Hour kWh at each rate and $. At 21:30 the automation refreshes, waits a minute and adds tonight's window to the lifetime totals (once per window). `sensor.flow_energy_log` snapshots all counters at 00:00 (last 100 days plus every 1st of the month for 25 months, kept across restarts). A period = snapshot at its end (or now) - snapshot at its start, so any day in the last 100, any month, or any bill start can be shown. Bar charts use HA long-term statistics, so they keep history beyond the log.

**Backfill (once, after install):** run *Backfill from history* (Bill tab, `script.flow_reports_backfill`, optional `from_date`). It rebuilds the snapshots before the oldest one from HA's long-term statistics: daily grid consumption and feed-in (`change` per day) and the Happy Hour counter's reading at 22:00/23:00 each night (hourly `state`; counters have no max in long-term statistics) (`recorder.get_statistics`, admin only). It goes back day by day and stops at the first day with no Happy Hour reading (before `flow_happy_hour.yaml` was installed, or HA down that evening); existing snapshots are never overwritten. Earnings use today's rates. Days it can't reach show as "no full data"; for the Bill tab, cover them with the `flow_bill_pre_*` helpers. The Happy Hour bar charts start at install (no statistics before).

**Helpers** (no `initial`, so edits survive restarts)
| Helper | Default | Notes |
|---|---|---|
| `flow_rate_hh_high` / `_low` | $0.40 / $0.10 per kWh | Happy Hour export rates (Happy Hour Plus) |
| `flow_rate_hh_cap` | 15 kWh | High-rate kWh per day (tariff; separate from the optimiser's `hh_cap_kwh`) |
| `flow_rate_import` | $0.42256/kWh | Import before PEA |
| `flow_rate_supply` | $2.2256/day | Daily supply |
| `flow_view_date` | today | Day/month shown on the Days and Months tabs; back to today at midnight |
| `flow_bill_start` | today, on first run | Bill start date. Drives the snapshot used and the supply-day count |
| `flow_bill_day` | 0 (unknown) | Day of month for the monthly auto-advance. Set automatically when you change `flow_bill_start` by hand; 29-31 fall back to the month's last day |
| `flow_bill_pre_*` | 0 | Bill tab only: import, Happy Hour kWh and $ between the bill start and the first snapshot |
| `flow_last_bill_start` / `_end` | set on bill day | Dates of the last bill, for the check below |
| `flow_last_bill_*` | 0 | The last bill's import kWh, Happy Hour kWh at each rate and feed-in credit, typed from the bill |

Default rates are filled in by `flow_reports_seed` only while a rate is 0, so a rate you change in the UI stays changed. **Upgrading:** existing installs keep their old rates; set `flow_rate_hh_high` to 0.40 and `flow_rate_import` to 0.42256 by hand, then re-price (below).

**Rate change (re-price).** Nights are priced at the rates in force when they close at 21:30, so changing a rate only affects nights from then on. If a change applied earlier (Happy Hour Plus started 6 Nov 2026 but the helper still said 35c), set the new rates, then run *Re-price Happy Hour since a date* (Bill tab, `script.flow_hh_reprice`) with the first day at the new rates and the rates the nights were counted at (`from_date: 2026-11-06`, `high_was: 0.35`, `low_was: 0.10`). It adds `rate change x Happy Hour kWh since that day` to the lifetime $ total and to every snapshot after that day, so days, months and bills agree. Run it once per change. Nights before the oldest snapshot and the `flow_bill_pre_*` helpers aren't changed.

**Last bill check (Bill tab).** On bill day the closing period's dates are copied to `flow_last_bill_start` / `_end`. When the bill arrives, type its import (E1) kWh, Happy Hour kWh at each rate (the two Happy Hour FiT lines) and total feed-in credit into the `flow_last_bill_*` helpers: a table shows HA's figures for the same dates and the difference. A few % is the inverter CT vs the revenue meter and the ~15 min report granularity. A "rates changed" note appears only when the kWh match (their gaps are worth under 10% of the credit) but more than 2% of the credit isn't explained by them: a rate change wasn't re-priced. It stays hidden when the credit is off only because the kWh are. Dates before the first snapshot show as partial.

**Bill date not known yet (new customer).** Flow bills monthly, but the dates come with the first bill.
1. Set `flow_bill_start` to your switch date. That also sets `flow_bill_day`, so the period auto-advances monthly on that day.
2. Run *Backfill from history*. Only if the notification shows it couldn't reach the switch date, fill the `flow_bill_pre_*` helpers for the remaining days from the Flow app (Days tab: usage, exported 5:30-9:30pm, earnings).
3. When the first bill arrives, set `flow_bill_start` to the day after the bill's end date. The period recalculates from the snapshot for that date and the bill day is relearned.

**Bill day:** at 00:00:30 on `flow_bill_day` it notifies the closing period's estimate, then moves `flow_bill_start` to today. Automatic moves don't relearn the bill day; only your own edits do.

**Fixing by hand:** edit `flow_bill_start` for a missed or moved bill. Edit the lifetime totals for a missing or wrong Happy Hour night (the correction lands in the current day, month and bill). If HA is down at midnight, the next day's snapshot is used. If HA is down at 21:30, the window is closed on the next start, as long as that's before 06:00 (after that the counter may include 0c morning solar export; add the night by hand). Cloud API: +1 refresh/day.

**Forecast (Bill tab):** bill so far through yesterday + the daily average of the last 14 complete days (fewer if the log is shorter, else the bill so far) x days left including today. Covers usage, Happy Hour kWh and earnings; supply for the whole period; total adjustment and forecast bill as above with the current 30-day PEA. The period ends the day before the next `flow_bill_day` (or a month after the bill start while the bill day isn't known). `sensor.flow_bill_forecast` holds the end date and an `f` attribute with every figure.

**Upgrading from v1.7 (`flow_bill.yaml`):** delete `flow_bill.yaml` from `config/packages/` before adding `flow_reports.yaml` (same helpers, so rates, bill start and lifetime totals carry over). The snapshot log restarts.

## Winter
Around April, switch back to a plan with a free midday window and turn off `hh_enabled`.

## Not yet included
- Flow's own per-day/per-month figures (the API used here only exposes a 30-day PEA). Compare the Days/Months tabs with the app.

## Troubleshooting
| Symptom | Cause / fix |
|---|---|
| Flow sensors `unknown`, log shows *"do not have permission to perform this action"* | API key rejected. Check Web Data Access is on in the Flow app, copy the current key into `secrets.yaml`, then reload *REST entities* (Developer Tools -> YAML) or restart |
| `Solar tomorrow` far below what you produce | Forecast.Solar location (lat/long, from HA's home location), modules power (W), inverter size or damping. Set `hh_poor_solar_kwh` to 0 until fixed |

## Changelog
- 2026-12-15 - v1.10.1: vacation mode and the optimiser are now separate modes, one on at a time, with matching switches under Controls. Fixed the entity IDs of the two *Exported at high/low rate* tiles on the Bill tab.
- 2026-12-15 - v1.10: *Vacation mode* switch: sells down to 35% every evening whatever the forecast. Export stopping short of 15 kWh. The learned margin only ever went up (max 50), which kept raising the cut-off after a run of hot nights; it now also steps down and is kept within 0-15. New `hh_cap_target_soc` (off by default) allows a lower 08:00 plan for the high-rate kWh only, and `sensor.hh_cut_off_soc` shows the resulting cut-off. Last bill check: the "rates changed" note shows only when kWh match but the credit doesn't.
- 2026-11-16 - v1.9: checked against the first Flow bill (10 Oct - 9 Nov 2026). Defaults moved to Happy Hour Plus (40c high rate from 6 Nov 2026) and the bill's import rate (42.256c). *Re-price Happy Hour since a date* corrects nights closed at an old rate. Bill tab: Happy Hour kWh at each rate, PEA on its own, net before PEA, rates in the footnote, and a *Last bill check* table (bill vs HA for the same dates; dates filled in on bill day). "35c cap" labels say "high-rate cap" (automation IDs unchanged).
- 2026-10-28 - v1.8: Flow-app-style dashboard tabs: Live, Days (pick a day), Months (pick a month), Bill, each with the app's tiles (exported 5:30-9:30pm, export earnings, exported in total, usage, price adjustment, total adjustment) and daily/monthly bar charts. `flow_bill.yaml` becomes `flow_reports.yaml`; snapshots now include export; adjustment and estimated bill use Flow's sign convention (negative = credit). *Backfill from history* rebuilds past days from HA's long-term statistics. Bill tab forecast to the end of the period.
- 2026-10-28 - v1.7: optional `flow_bill.yaml` and a *Since last bill* dashboard section: import kWh, Happy Hour kWh and $ at each rate (closed nightly at 21:30), supply, net, and a PEA estimate labelled as 30-day rolling. Lifetime counters plus a daily snapshot log, so the bill start can be set or moved at any time (no need to know the bill date in advance); the bill day is learned from manual edits. Rates are helpers.
- 2026-10-12 - v1.6.1: Flow Power sensors go `unknown` on API errors (e.g. rejected key) instead of failing to load with a template error; troubleshooting section.
- 2026-10-12 - v1.6: optional `dashboard.yaml` (status, gauges, history/statistics graphs, controls, logbook) using built-in cards.
- 2026-10-12 - v1.5: plan for 40% SoC at 08:00 (`hh_morning_target_soc`) on top of a lower hard floor; replaces `hh_morning_buffer_kwh`. Overnight learning runs to 08:00 and adds a learned extra margin when the target is missed. Learned helpers no longer have `initial`, so they survive HA restarts (the overnight average used to reset to 6 kWh). Force discharge power defaults to 10 kW. Configurable import alert.
- 2026-10-12 - v1.4: optional Flow Power price-spike package (current/forecast prices, PEA); spike-aware reserve and `import_limit: 0` during evening spikes; placeholder entity slug instead of a real inverter serial.
- 2026-10-11 - v1.3: PV forecast is optional; a missing/unavailable forecast no longer counts as a poor solar day (it was adding ~13% to the reserve).
- 2026-10-11 - v1.2: Force Discharge falls back to Self-use after the cut-off (`second_work_mode`); floor SoC minimum raised to 10% to match the inverter.
- 2026-10-11 - v1.1: wired to `foxess_cloud.set_schedule`; real entity IDs; never-resetting load/import meters for overnight learning; pre-window refresh.
- 2026-10-11 - v1: reserve-based cut-off, 35c cap handling, overnight learning, import alerts, dry-run mode.
