# Care Knowledge — this tank, settled decisions

Things that have been thought through and decided. Don't re-litigate
these without good reason; if a decision changes, update the entry
*and* write a journal entry explaining why.

## Tank purpose — display, not breeding (settled 2026-08-02)

This is a **display tank**. The breeding project is shelved: 0/3 broods
(two released and lost, one never released) despite healthy,
repeatedly-berried adults, and the cause was never pinned down (heat and
unknown GH were the suspects). Michelle's tank breeds prolifically with
surviving babies, so shrimp supply is external — **top up with teenagers
from her colony** when numbers thin. Consequences:

- A **Betta is compatible with this purpose** (in since ~Sept 2026 — see
  `livestock.md`). Shrimplet predation no longer matters; some attrition on
  small shrimp is accepted and replaceable.
- The **shrimplet sections below are conditional history** — they
  reactivate only if a berried female ever matters again (e.g. no Betta
  and a Michelle-teenager berries).
- **GH retest demoted** to nice-to-have (was breeding-critical; still
  mildly relevant to nerite shell erosion).
- Colony-growth plans (QT pipeline, genetics refresh, Marktplaats
  culling) are dropped.

## Shrimplets (first 4-6 weeks)

- Neocaridina are born as fully-formed miniatures, no larval stage.
  Their first 2-3 weeks they graze biofilm and microfauna — no
  supplemental feeding needed. Dense hairgrass and lava rocks are
  their pasture.
- They hide in the hairgrass base for weeks 1-3. **Not seeing them ≠
  dead.** They reappear at ~5mm body length.
- Per-individual they're *more* O2-tolerant than adults (lower bioload).
- Survival 70-90% in healthy tanks; some loss is normal biology.
- Colour genetics appear ~week 3-4.

### What kills shrimplets

In order of how often it actually happens:
1. **Accidental siphoning** during carpet maintenance — by far #1
2. **Big water changes** with mismatched parameters
3. **Ammonia spike** from over-feeding or disturbed filter
4. **Sudden temperature change**
5. **CO2 overshoot at night** (poor surface agitation, no aeration)
6. Intake suction (only with unprotected slot-style intakes — solved
   by the stainless mesh filter guard)

### Carpet siphoning rule (while babies < ~4-6 weeks)

- **Don't** push the siphon into the hairgrass
- **Do** hover above the carpet, stir gently from above with a chopstick
  to suspend mulm, then siphon the cloud
- **Always** siphon into a clear container, inspect for 10 min before
  disposing — catch accidental shrimplet pickups and pour them back

## Adult breeding cycle

- Female molts ~24-48h after releasing a brood; mating happens
  immediately post-molt while shell is soft. Re-berrying within 24-72h
  of release is *normal*, not a problem.
- Brood cycle: ~25-30 days carry → release ~20-30 babies → repeat.
- One female can produce 300+ shrimp in a 1.5-2 year lifespan.
- One male can fertilise many females → inbreeding pressure builds
  over generations → refresh genetics every 6-12 months.

## CO2 and oxygen — the big one

- **Don't turn CO2 off "for safety".** This is a known bad move:
  destabilises plants, triggers algae outbreak (stressed plants lose
  to algae for nutrients), and does *nothing* to fix the real risk.
- Real O2 risk window: ~4am, pre-dawn. Plants have been respiring all
  night, no photosynthesis, surface agitation is the only O2 source.
- **The fix is surface agitation, not CO2 reduction.**
- Current CO2 timing (off ~1h before lights-off) is correct. Plants
  finish photosynthesising on residual CO2, then transition cleanly.
- Lily pipe outflow positioned just below waterline, angled along long
  axis of tank = constant ripple + no splashing + no CO2 off-gassing
  during the day. This is the ideal.
- **One exception: a total blackout.** CO2 goes off for the whole
  blackout and back on with the lights — with no photosynthesis there is
  nothing to feed, and it only accumulates. See "Cyanobacteria and
  nitrogen".

## Aeration decision (settled 2026-05-22)

Tom decided to add a Tetra AirSilent Mini air pump despite preferring
no extra equipment, *after* the dawn near-miss. Reasoning:

- He watches the tank ~8h/day from his desk during work hours, which is
  genuine continuous monitoring most keepers don't have
- BUT: O2 dips happen pre-dawn when he's not watching
- AND: the canister filter is a single point of failure once installed
  (impeller stall = no flow = no surface aeration)
- Air pump scheduled inverse to CO2 (night-only via smart plug) gives
  cheap, independent redundancy

Once tuned (flow valve + finer airstone), expected to be near-invisible
in aesthetic terms.

## Heat / heatwave protocol (first triggered 2026-05-26)

Amsterdam apartments spike hot — 28°C+ ambient happened in May 2026, well
before the expected August window, and can recur. A ~17L tank tracks toward
ambient over a sustained spell, so manage actively. Response, priority
order:

1. **Night airstone is load-bearing, not optional.** Warm water holds less
   O2 *and* animals demand more — pre-dawn sag is the kill risk. Runs every
   night. Daytime gas exchange is covered by the canister ripple; extend
   the airstone into daytime only if anyone surface-hangs (O2 > CO2
   efficiency in a heatwave). Don't change CO2 timing otherwise.
2. **Surface fan = primary cooling.** A fan blowing across the water pulls
   the tank 2-4°C below ambient. Most effective in dry air — low humidity
   (37% RH on 2026-05-26) is ideal.
3. **Top up more often.** The fan accelerates evaporation; top up with
   cold-run tap (see "Water source" — no dechlorinator needed here),
   remineralised once the GH/KH+ is in hand. Don't let the level drop
   >1cm.
4. **Derisk heaters.** Both sit idle when the tank is above setpoint. If
   present and watching, dial the canister thermo down and unplug the
   in-tank heater so a stuck-on heater can't add heat. **If leaving the
   tank unattended, set the canister thermo to a normal setpoint (~23°C)
   instead** — it won't fire in the heat, but it can hold a floor if the
   weather flips cold while you're away. (Heater verification pauses during
   heat — the thermo never fires; resume on a cool spell.)
5. **Cut heat sources**: kill the accent light, optionally trim the main
   photoperiod / shift off midday; blinds closed by day, ventilate at night.

Stability still matters — hold a steady warm temp rather than swinging.
Don't ice-bottle. Neos tolerate a short stint at 26-27 if O2 holds.

## Filter maintenance

- **Sluggish filter = O2 risk.** Clean when flow drops, not on a
  calendar.
- **Squeeze media in tank water, never tap.** Chlorine kills the
  nitrifying bacteria you're trying to keep.
- **Squeeze thoroughly.** The Dennerle's recurring sluggishness ~6 days
  after cleaning turned out to be incomplete squeezing, not bioload
  (2026-05-27) — a proper squeeze restored strong flow.
- **Parallel-run when swapping filters.** 2-3 weeks minimum. Seed the
  new media with a chunk of old sponge from day one.
- For canister cleans (post-transition): only when flow noticeably
  drops. Each open disturbs colonised media.

## Water changes — settled approach

- Small (10-15%, ~2L), slow refill, temperature- and parameter-matched.
- Pause for 2-3 weeks after a new brood.
- **Stability > freshness.** Lots of established shrimp keepers do
  small weekly changes their whole career and never crash — the trick
  is consistency, not volume.

## Water source — settled 2026-05-25

- **Plain Amsterdam tap water, no dechlorinator.** Confirmed safe and
  it's what Tom has always used (top-ups and changes, years, no issue).
  Not luck: the Netherlands (Waternet) distributes drinking water with
  **no chlorine and no chloramine residual** — biostability is achieved
  through treatment (dune infiltration, ozonation, GAC, slow sand
  filtration), not a disinfectant. So there is nothing to neutralise.
  **Do not recommend buying a dechlorinator for this tank.**
- **Copper is the real plumbing risk, not chlorine.** Neos are
  copper-sensitive; water sitting in pipes overnight leaches metals
  (copper; possibly lead in older buildings). Habit: run the cold tap
  until properly cold (= drawing from the main) before collecting.
- **⚠ GH unmeasured — no valid reading exists for tank or tap.** The old
  Tetra-kit attempts were method errors (stopped at the first transient green
  flash, not the held endpoint) *and* the reagent has since died — discard
  them entirely. **The tap is NOT GH 0** (that was a bad reading, now voided):
  Amsterdam tap carries meaningful hardness. Real GH for both tank and tap is
  unknown until a fresh test. **The TDS (tap 274, tank 462) and KH (tank 11,
  tap 7) numbers stand** — different tests, unaffected. Re-test GH on tank AND
  tap: add drops, swirl, until the *whole vial holds green*, count every drop.
- **Water profile (measured) — what we actually know:**
  - **Tap (2026-06-15): KH 7, TDS 274.** Buffered and mineral-bearing; GH
    unknown but non-trivial (Amsterdam tap is moderately hard).
  - **Tank (2026-06-13): KH 11, pH 7.5, TDS 494** (→ 400 after a ~43% change
    2026-06-15). GH unknown.
  - In-tank KH (11 vs tap 7) and TDS (494 vs tap 274) are elevated by
    evaporation concentrating the tap's bicarbonate/sodium over weeks of
    top-ups.
  - **Consequences (with GH genuinely unknown):**
    - **Water changes DO bring in GH** — the tap is hard, so a change adds
      calcium/magnesium as well as diluting accumulated TDS. A GH-only
      booster (APT Sky: Ca/Mg, no KH — see `pending.md`) is *one* lever, not
      the only one, and dosing is **on hold until a real GH number says
      whether the tank even needs it.** If dosing, raise slowly (sudden
      hardness swings cause bad molts).
    - **KH 11 isn't worth chasing down**, but regular tap changes naturally
      drift it toward tap's 7 anyway (closer to neo-textbook) — a free
      bonus, not a goal.
    - **TDS**: tank trends toward the 274 tap floor with regular changes.
      150-250 is unreachable on tap (274 floor) — that figure assumed RO.
    - **RO**: would lower GH, KH and TDS together (strip Ca/Mg/Na/bicarbonate),
      so it'd need remineralising back up. Worth the faff only if Tom wants
      TDS/KH down; no urgency, relevant later for the QT tank. Never pure RO
      without remineralising.
- **Slow introduction (small tube, ~20-30 min) is good practice** —
  keep it. Minimises osmotic/temp/pH shock; the slowness does real work,
  especially into a buffering aquasoil tank.
- **Volume is the variable to watch, not the source.** Tom's lifelong
  habit was ~50% changes; fine for an established tank *without babies*.
  While shrimplets are present, hold to the 10-15% protocol above (see
  "Water changes — settled approach"). Resume larger changes once broods
  are grown out.

## Detritus and algae

- **Biofilm on glass/rocks** = shrimp food, mostly leave it alone.
- **Wispy "spider web" stuff** that breaks into dust: detritus +
  bacterial biofilm webs. Looks alarming, isn't. Dissipates when flow
  reaches that area.
- **Smell test**:
  - Musty / swampy = cyanobacteria (BGA) — see "Cyanobacteria and
    nitrogen" below
  - Rotten egg / sulfur = anaerobic substrate pocket — gentle stir
  - Neutral / earthy / sand-bark = normal mulm + biofilm, no action
- **Algae in dead zones** is a flow problem, not an algae problem.
  Fix the flow.

## Cyanobacteria and nitrogen — settled 2026-12-14

A recurring teal slime mat in the hairgrass and on the rock was diagnosed
as cyanobacteria on 2026-12-14 (photo in the journal; smell and smear
tests still to confirm).

- **Zero nitrate is a problem in this tank, not a good result.** CO2 is
  injected, the stock is one Betta and two shrimp, and no fertiliser was
  ever dosed, so the plants strip nitrate to zero and stall.
  Cyanobacteria fixes its own nitrogen and takes over. The 2026-06-13
  "NO3 0, all good" reading was wrong on this point; it was already 0
  then.
- **The fix is feeding the plants**: nitrate held at 10-20 ppm plus trace
  elements. Targets and doses live in `parameters.md` ("Fertilisation").
  CO2 without fertiliser pushes growth while withholding what growth
  needs.
- **Manual removal alone never fixes it.** It regrows from fragments.
  Don't stir it loose: hold the siphon on the mat and tease it into the
  tube, and trim matted hairgrass rather than cleaning it blade by blade.
  The old carpet-siphon ban was for shrimplets and is conditional history
  now ("Tank purpose"). No manual filter-off for this — only a timed
  auto-resume pause ("Automation safety").
- **Flow**: no extra pump and no stronger outflow — Roy's long fins.
  Thin the carpet and clear the mulm at its base instead.
- **Blackout (3-4 days, total) is the fallback**, used only if dosing
  plus removal has not cleared it in 1-2 weeks. Tank-specific conditions:
  - **CO2 off for the whole blackout** (exception noted under "CO2 and
    oxygen").
  - **Airstone on 24h**, not night-only. Plants respire the whole time
    and the dying mat consumes oxygen as it rots — this is the pre-dawn
    O2 risk running for four days straight.
  - Leave an air gap under whatever covers the tank; Roy breathes at the
    surface.
  - Siphon out as much mat as possible first, and finish with a ~50%
    change. Then redose Nitro.
- **Chemicals last.** Erythromycin is prescription-only here. Easy-Life
  Blue Exit is the over-the-counter option and is sold as shrimp-safe;
  not bought, not needed yet. Hydrogen peroxide spot-dosing is not worth
  the risk with shrimp in the tank.

## TDS pen — useful proxy

- Once Tom has one, a TDS measurement summarises overall water
  chemistry stability in one number
- Climbing = minerals accumulating → water change
- Dropping = molts pulling minerals faster than replaced →
  remineralise top-off water
- Target 150-250 ppm for neos

## Air pump placement — vibration isolation

Air pumps transmit vibration through whatever surface they sit on. In an
apartment, a pump on a hard floor (wood, tile, laminate) can be clearly
audible to neighbours below — even a "silent" model like the Tetra AirSilent
Mini. Triggered 2026-06-07: neighbour below complained about overnight noise.

**Fix**: place the pump on a folded towel, foam offcut, mouse mat, or any
soft/compliant surface. Breaks the vibration path into the structure.
Confirmed to fix the issue here.

**Going forward**: always put the pump on something soft. If it ever moves
(cleaning, repositioning), check it's back on the damping material.

## 3D prints and the tank — settled 2026-06-12

- **Default: all prints stay dry-side** (mounts, cases, brackets —
  outside the glass). Same principle as the Pi: things that only watch
  can't kill shrimp.
- **If something must go in the water**: plain **uncoloured PETG** from
  a reputable brand only. Never metallic, silk, glitter, or
  glow-in-the-dark filament — additive pigments can contain **copper**,
  the one contaminant neos have zero tolerance for (same reason the
  cold tap gets run before collecting water).
- PLA is wrong for submersion regardless of safety — it softens and
  slowly degrades in warm water.

## Automation safety (smart plugs / buttons / scripts) — settled 2026-06-14

Anything that can cut **flow or aeration** must fail safe. Once the
Dennerle's out the canister is the sole source of surface agitation;
killing it is the pre-dawn O2 near-miss waiting to happen.

- **No manual "filter off" control.** Any button or scene that pauses the
  filter, pump, or airstone must be a **timed action that auto-resumes**
  (off 5-10 min → back on automatically), never a toggle you could
  forget. Applies especially to a BLU RC Button "feeding mode".
- **Monitoring must not depend on a switched socket.** The Pill (water
  temp) runs on USB-C — put it on an always-on socket, or its readings
  vanish the moment that socket is automated off.
- **Equipment alarms catch power loss, not flow loss.** A canister
  power-dropout alert is real protection; an airlock with the motor still
  spinning won't trip it. Power monitoring is a safety net, not a flow
  guarantee — eyes/camera still matter.

## Equipment aesthetic principles (Tom's stated preferences)

- Removing in-tank equipment is the real aesthetic win (heater,
  internal filter) — not buying nicer in-tank equipment
- Stainless mesh filter guard hides better than foam pre-filter sponge
- Flow control valves matter more for noise than fancy stones
- 10mm glass (FiltoSmart 60-class) hides better in a 20L than 13mm,
  but Tom went 13mm to get the canister thermo, the larger glassware
  selection, and future flexibility — defensible trade

## Future risk thresholds

When any of these trigger, revisit the corresponding decision:

- **Betta added** → temp target rises to ~24-26°C; O2 headroom matters
  more (labyrinth breather needs surface air — keep an air gap under the
  lid); watch it around shrimp and nerites for the first weeks
- **Summer (Amsterdam apartments hit 26-28°C in August without AC)** →
  warm water holds less O2; revisit aeration headroom
- **Tom going away >1 day** → no on-site monitoring; airstone becomes
  load-bearing
- **Heater fail mode** (canister thermo unique failure: power loss kills
  both flow and heat simultaneously) → acceptable for Amsterdam climate
  + 20L thermal mass, neos tolerate 18-25°C
