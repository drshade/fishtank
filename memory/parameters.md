# Water Parameters

## Targets (Neocaridina, this tank)

| Parameter | Target | Notes |
|---|---|---|
| GH | UNKNOWN — no working test | ⚠ Prior readings VOID, and the **Tetra GH reagent is now dead** (no red base, won't hold green at 30 drops; KH from same ~18mo kit fine). Need a fresh GH test (API GH / borrow Michelle's / strip for ballpark), then retest tank + tap (drops until the whole vial holds green). **Hold dosing until GH is readable.** |
| KH | ~7-11 (don't chase) | Tank measured **11** (2026-06-13); **tap KH 7** (2026-06-15). Tank's 11 is tap's 7 concentrated by evaporation. Regular tap changes drift it toward 7 (closer to textbook) on their own — bonus, not a goal. |
| TDS | tank ~290-330 on tap (150-250 is RO-only) | **Tank 429 (2026-06-28, +35 in 3 days, heatwave evaporation; water change due); tap 274 (2026-06-15).** Trajectory 494→400→462(+GH dose)→360→394→**429**. 150-250 is unreachable on tap (274 floor) — that figure assumes RO. On tap the realistic home is ~290-330; drifts up from top-offs between changes. Largely carbonate (KH 11 ≈ 195 ppm) + Na/other ions. **Don't crash it with big changes** while a berried female is carrying. Decision tap-vs-RO pending — see `knowledge.md`. |
| pH | Stable > exact | **Measured 7.5 (2026-06-13) — alkaline; the soil's acid buffering is spent.** Consistency matters more than the number. |
| Temperature | **25°C** (Betta; neos fine to 26) | **Holding a static 25°C for months (confirmed 2026-11-10)** on the Oase thermo alone — Shelly Pill probe, water + room, see `tank.md`. Only excursions: August 2026 heatwaves, peaked ~27°C (2026-06-28 heatwave hit 27.7°C). Fan is the lever in heat; the night airstone covers the lower oxygen in warm water. |
| NO3 | **10-20 ppm** (CO2 tank) | **0 on 2026-12-14** and 0 on 2026-06-13. Zero is a deficiency here, not a good result — see `knowledge.md` "Cyanobacteria and nitrogen". Held up by dosing, see "Fertilisation" below. |
| PO4 | ~0.5-1 ppm | **Untested — no kit.** Neither fertiliser on hand adds phosphate; test before dosing any (see `pending.md`). |

## Measurements

Full append-only log: [`data/measurements.csv`](../data/measurements.csv)
(`date,tds_ppm,gh,kh,ph,temp_c,notes`). New reading → append a CSV row,
then refresh the latest-reading line below.

**Latest**: 2026-12-16 — **NO3 ~5 ppm** (about halfway between the 0 and
10 steps), a day after a 2 ml Nitro dose. First reading to hold above
zero overnight. Trend: 0 (2026-12-14) → ~1-2 (2026-12-15) → ~5
(2026-12-16). After that reading: ~50% water change, 2 ml Nitro and the
first 0.5 ml ProFito, so an estimated ~15 ppm. NO2 0 and NH3 ~0 on
2026-12-14. TDS, pH and KH not measured
since June.

**Last solid numbers for the rest (all June 2026 — stale, retest due, see
`pending.md`):** TDS — tap 274, tank 357 after the 2026-06-28 change
(494→400→462→360→394→429→**357**). KH — tank 11, tap 7. pH 7.5.

**⚠ GH unmeasured — no valid reading exists.** The old Tetra-kit attempts
(tank, tap) were method errors *and* the reagent has since died — discard them
entirely. **The tap is NOT GH 0** (that was a bad reading, now voided);
Amsterdam tap carries meaningful hardness. Real GH for both tank and tap is
unknown until a fresh test (see `pending.md`). Don't build reasoning on the
old numbers.

_Calibration: to trust absolute temp, dunk the thermometer in well-stirred
ice water (= 0°C exactly) and note the offset; subtract it from tank
readings._

## Remineralisation

- **GH-only** booster (APT Sky — Ca/Mg, leaves KH/pH alone), **not**
  GH/KH+ — KH is already 11. **Dosing is on hold pending a real GH number.**
  The tap carries meaningful hardness (it is *not* GH 0), so water changes
  already bring in some calcium — dosing is *one* lever, not the only one.
  Decide whether/how much to dose once GH is actually readable; if dosing,
  raise *slowly* (sudden hardness swings cause bad molts) and note it nudges
  TDS up too. Rationale: `knowledge.md` ("Water source"). Product/method:
  `pending.md`.
- **APT GH is gypsum-based** (calcium sulfate) — won't fully dissolve in a
  small container (cloudy stock is normal; ~2.4 g/L solubility), but 17L
  dissolves a gram fine over a few hours. **Dose the weighed powder dry into
  the strong outflow current** (away from the carpet) — a slurry settles too
  fast in the jug to dose evenly. First dose 1g on 2026-06-16.

## Fertilisation (started 2026-12-14)

The tank ran CO2 with no fertiliser until 2026-12-14. Why it now gets
dosed: `knowledge.md` "Cyanobacteria and nitrogen". Volumes assume ~17L
of actual water.

- **Easy-Life Nitro** (nitrate + potassium, phosphate-free). Label:
  10 ml per 500 L = +2 ppm NO3 and +1.3 ppm K. **1 ml ≈ +6 ppm NO3** here
  (≈ +4 ppm K). Start-up (2026-12-14 to 16): 1 ml was gone within a day; 2 ml
  left ~5 ppm a day later. **Uptake is roughly 6-8 ppm a day**, i.e.
  about 1 ml/day just to stand still (rough — the kit is coarse and
  uptake should ease as the plants catch up). Steady state: hold 10-20 ppm, test weekly, top up
  after each water change. Expect 1 ml two or three times a week with CO2
  running; let the test set the rate, not the calendar.
- **Easy-Life ProFito** (trace elements + iron, no nitrate or phosphate;
  label says crustacean-safe). Full dose 10 ml per 100 L weekly =
  **~1.7 ml/week**. Started 2026-12-16 at 0.5 ml/week (next 2026-12-23);
  reach full dose within a couple of weeks.
- **Phosphate**: not dosed. Test first (see Targets).
- Both nudge TDS up a little. That is expected and is not a water-change
  trigger.

## Water change protocol (current — display tank, no babies, no berried female)

- **Volume**: unconstrained — TDS self-limits at the 274 tap floor (even
  ~50% lands ~350, can't crash it; a ~46% change on 2026-06-28 took 429→357
  fine). The small-change regime returns only if a berried female ever
  matters again (`knowledge.md` "Tank purpose").
- **Refill**: slow drip / gentle stream over 5-10 min
- **Temperature**: match within 1°C (Tom always does)
- **Parameters**: tap is hard + buffered, so a change brings in GH/KH and
  drifts TDS toward the 274 floor — no need to pre-match
- **Frequency**: light weekly maintenance OK
- **Carpet siphoning**: allowed, and currently wanted — it is how the
  cyanobacteria mat comes out (method in `knowledge.md` "Cyanobacteria and
  nitrogen"). Redose Nitro after each change (see "Fertilisation").

## TDS / GH dynamics in shrimp tanks

- TDS climbing = minerals accumulating from food + tap top-offs →
  water change due
- TDS dropping = shrimp eating minerals via molts faster than replaced
  → remineralise top-off water
- More shrimp = more molts = faster GH depletion

## Evaporation top-up

- With lid off + surface agitation, expect ~0.5-1L/week loss
- Top up every few days, don't let water drop more than ~1cm (else
  TDS/minerals concentrate)
- **Plain Amsterdam tap is fine — no dechlorinator needed** (NL/Waternet
  distributes chlorine- and chloramine-free water by national policy).
  Run the cold tap until properly cold first to flush copper/metals from
  pipes (neos are copper-sensitive). Or use remineralised RO. Match temp
  within 1°C either way. See `knowledge.md` "Water source".
