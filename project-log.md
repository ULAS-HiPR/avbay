# Project Log

Append-only; oldest to newest. Add a dated correction instead of rewriting an
earlier entry. Spelling and broken links may be corrected in place.

[`current-system.md`](current-system.md) is the canonical snapshot. This log
preserves how it changes.

## 22 November 2026: repository created

- Seán made this repository in ULAS-HiPR and asked for it to be set up the way
  Ogma2 is arranged.
- Seeded from the [Notion brief](https://app.notion.com/p/41ecc5f72fe281538883e08f6f233f37) and [access panel brief](https://app.notion.com/p/41ecc5f72fe281b7bb76e33f9f001313) and Ogma2's decisions as of 22 Nov: purpose,
  what it must demonstrate, interfaces, external rules, the parts one person
  can own, and the open questions (as Open rows in `decisions.md`).
- Owner: Alex. Helpers: Rory.
- Discussion lives in the Avbay post in Discord's avionics-projects forum.

## 22 November 2026: Notion brief brought in line

- The Notion brief disagreed with Ogma2's decisions (see the entry above's
  seed). Fixed in Notion the same evening, so the "Known discrepancy" section
  leaves `current-system.md`.

## 22 November 2026: brought in line with Ogma2's later decisions

- Seán asked for every avionics brief to match the latest decisions. Checked
  the Notion brief and this repository against Ogma2's decisions up to
  D-22Nov.30 and fixed what had gone stale: USB-C stays at the av-bay, not the
  panel (D-21Nov.4); the arm-switch headers (D-21Nov.12); the umbilical's
  Churro end, J801 (D-22Nov.6); the PROP and ACT branches retry after a fault
  and limit at 19.4 A minimum (D-22Nov.4), whichever of these applies here.

## 30 December 2026: first requirements, and the pages catch up with Ogma2

- Seán: the two harness rules of 22 and 26 December go into this repository's requirements (R-1 to R-3).
- The eight things the panel has to provide for the valve power switch come from Fajita (R-20 to R-27). They're proposals:
  the key may carry five servos instead of nine, with a 25 A fuse instead of 30 A.
- What Ogma2 already said about the panel is written out, split by rocket: both, EuRoC only, Ériú only.
- `current-system.md` still described the vehicle of 22 November. Put right: one pyro arm switch, not two; the umbilical
  is two contacts at 5 V, for charging only; Churro has no on/off loops and no valve power; Burrito's USB-C reaches the
  panel; Ériú's panel is on the av-bay; the boards are joined by leads and no longer bolted edge to edge.
- O-8 has a proposed answer; O-6 and O-7 are narrower.
- Drafted for Alex. He decides.
- Checked against Ogma2 and the rules before Alex's review, and three rows changed. R-4 now says where the boards as drawn
  don't meet it yet. R-15 has IREC's rule for hearing the sounder. R-19 covers every wire past the nitrous tank.

## 31 December 2026: Churro's avionics battery gets a plug of its own

- Ogma2 D-31Dec.2: J601 and J604 are Nano-Fits, so the avionics battery's plug fits its own socket alone and the lead to
  Burrito has the same plug at both ends. On paper that meets R-4 for the power sockets, except two pairs: the
  umbilical's plug and Burrito's on/off socket, which is still open, and the actuator's and the CATS Vega's batteries,
  which need labels.
- Ogma2 D-31Dec.1: Churro's plugs aren't tried in each other's sockets before the order. R-4 compares that family on
  paper and keeps the trial by hand for every other connector, on the first boards for Burrito and Churro. R-27 names
  its own trial.
- R-5 names the plugs of Churro's leads.
- For the bay's CAD: the latches of J601 and J604 stand 1.4 mm past Churro's long edge.

## 1 January 2027: the cable pipe is 15 mm inside, and EuRoC's panel has no USB

- Ogma2 D-31Dec.4: on EuRoC's rocket the pipe through each tank is 18 mm outside and 15 mm inside (Jay's figure, agreed
  by Seán on 31 December). R-32 says what has to fit in it, and how to try it before the tanks are made.
- Ogma2 D-1Jan.1: on EuRoC's rocket Burrito's USB-C stays in the av-bay. R-12 covers both rockets, and asks for the mode
  to be read before EuRoC's bay is closed. R-26 drops the USB.
- Fajita's page changed on 31 December: five servos on the key, not nine, and a 25 A fuse. R-20, R-26, R-27 and the
  paragraph above them follow it.
