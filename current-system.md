# Avbay current system

Updated 1 January 2027. Decisions live in [decisions.md](decisions.md); this file states
what is true now. Nothing is designed, built or flown yet.

Owner: Alex. Helpers: Rory. Next milestone: Bay mockup with mechanical; Alex goes through the [requirements](docs/requirements/README.md).

Seeded from the [Notion brief](https://app.notion.com/p/41ecc5f72fe281538883e08f6f233f37) and [access panel brief](https://app.notion.com/p/41ecc5f72fe281b7bb76e33f9f001313) and from Ogma2's decisions as they stood on
22 November; checked against them again on 30 December. Where they disagree, Ogma2's decisions win. The two Notion
briefs still date from November.

## Purpose

Two jobs, one owner. **Av-bay integration:** with mechanical, fit the electronics into the vehicle: mounts, vents, antennas, packs, the CATS Vega, and the wiring between bays. **Access panel and harness:** put everything the pad crew touches on one panel, on the side away from the rail, and build every harness to a drawing. On EuRoC's rocket the panel sits low; on Ériú it sits on the av-bay itself ([D-21Nov.5](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-24Nov.21](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md)).

## Must demonstrate

- A bay mockup that takes Burrito, Churro, Salsa, the CATS Vega and the packs.
- A barometer vent; antennas inside a 360° RF window at least two calibres long (about 305 mm at 6 in), not carbon fibre, each at its midpoint (LV-0780–0820).
- The two recovery chains sharing no power, wiring or vent.
- Every switch and plug reached with the rocket vertical on a rail: from the ground without a ladder on EuRoC's rocket, from a stepladder on Ériú. Every pack charging through the umbilical. Mockup first, then the vehicle.
- A tug test and a continuity check on every harness. The panel secured for flight.

## Interfaces

Set by Ogma2's decisions unless marked proposed. Changing one needs the other
owner's agreement and a row in both repositories.

| With | What | Ogma2 decision |
| --- | --- | --- |
| Burrito and Churro | Their mounting. Burrito is 60 × 126.95 mm, on six insulated M3 mounts. Churro is 60 × 48 mm, with two M3 holes and 4 mm of bare board along both short edges for rails. Two leads join them: J604 to J101, with the same Nano-Fit plug at both ends, and J605 to J102. The latches of J601 and J604 stand 1.4 mm past Churro's long edge. On Ériú, Burrito and the CATS Vega face outwards on opposite sides, and Churro and Salsa slide into rails between them. | [D-3Dec.5](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-22Nov.11](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-15Dec.3](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-27Nov.3](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-14Dec.1](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-31Dec.2](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md) |
| Burrito | Two identical SMA antenna plugs: label or key them. The pyro leads to the recovery bay (J6601, Micro-Fit, six ways). One pyro arm switch for all three channels, on J6101 (Molex Mini-Fit Jr., 39281023); the staging arm J6102 is gone. The on/off loop J103 (Molex Micro-Fit, 43650-0215). USB-C J4401, with an extension to the panel on Ériú only. | [D-1Dec.10](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-22Nov.18](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-24Nov.18](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-1Jan.1](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md) |
| Churro | The umbilical on J401, a two-way Micro-Fit: 5 V, for charging only; the pull-away plug at the skin, released at Go, is open. The three packs on J601 (avionics, Nano-Fit), J602 (actuator) and J603 (CATS Vega), both Micro-Fit. It has no on/off loops, and no valve or fin power goes through it. The packs stay in the vehicle; no battery hatch. | [D-14Dec.7](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-14Dec.8](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-14Dec.10](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-20Nov.1](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-31Dec.2](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md) |
| Fajita, the e-regs, Salsa | Bus 1 to Fajita and bus 2 to Salsa: Harwin Gecko-SL, point to point. Their power leaves the 2S actuator pack in the harness, each feed with its own fuse at the pack: Salsa's, 25 A slow, through its arm key; and propulsion's, proposed for now: one wire for the valve servos, 25 A slow, through the valve power switch, and a lead for each board's electronics, which no key cuts. | [D-21Nov.13](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-14Dec.10](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-28Dec.1](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md); Fajita's [pull request 1](https://github.com/ULAS-HiPR/fajita/pull/1) |
| Panel and bay | The panel carries the pyro arm switch, Salsa's arm key, the valve power switch (EuRoC only, proposed), the CATS Vega's switch (at IREC also the COTS tracker's), Burrito's on/off loop and the umbilical, and on Ériú Burrito's USB-C. Salsa's and Fajita's USB-C stay at their boards. Nothing is flashed on the rail. | [D-21Nov.5](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-1Dec.10](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-24Nov.18](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-1Jan.1](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md) |
| The sled | Every power lead is tied beside its connector, no repaired contact flies, and the leads of J101 and J102 never share a bundle. | [D-22Dec.1](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), [D-26Dec.1](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md) |

## Also known

- Decided (Notion brief, citing D-19Nov.4): keyed, shrouded, positive-lock connectors; a label on every switch, plug and port; the sounder beeps continuity and state at arming.
- The access rule asks for physical reach of hand-operated switches and connectors, and of the batteries (LV-0260–0280, 0310). Switches and plugs can mount straight on the skin, so no hatch is needed. The USB-C ports are our choice, not EuRoC's.

## External rules

LV-0780–0820 (RF window); LV-0240 (each recovery chain on its own battery); LV-0260–0280, 0310, 0540–0550 (access); LV-0480–0500 (wiring: cable management, secure connections, cryogenic-rated insulation near the N₂O); LV-0530 (energetics safed until in launch position); Appendix C (a charging bus with connectors at every joint); Appendix E1 (a hand-operated disconnect in the valves' power, a "should"). For Ériú, IREC's DTEG 6.15 (switches worked with your head 100 mm away and a face shield on, from a stepladder), 4.2.3 (the tracker's own switch) and 6.12 (wiring).

## Parts one person can own

1. The bay mockup: mounts, packs, CATS Vega, vents
2. Antennas and the RF window
3. The access panel: switches, plugs, labels, its position and height
4. The umbilical and the charging bus across every joint
5. Harness drawings, tug and continuity tests

## Timeline

| Milestone | Date |
| --- | --- |
| Requirements captured | First rows 30 December 2026 (planned for the 14th) |
| Schematics reviewed | New date from Alex (planned for 28 December 2026) |
| PCBs laid out and ordered | 11 January 2027 |
| Boards in hand | 1 February 2027 |
| Testing, firmware and integration | from 1 February 2027 |
| All electronics on one table | 3 weeks before the integrated vehicle |

From the [Electronics page](https://app.notion.com/p/3c8cc5f72fe28092aaf7dc3baacb4f67)'s avionics timeline.

## State

Repository created 22 November 2026. First requirements written on 30 December, for Alex to go through. Rose and Alex are
drawing Ériú's av-bay. No harness drawing or panel layout yet. Open questions are in [decisions.md](decisions.md#open).
