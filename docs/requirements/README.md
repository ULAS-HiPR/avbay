# Requirements

First rows, 30 December 2026. Most were settled somewhere else already and bind this repository, and the last column
says where. Rows marked proposed or open aren't settled yet.

Each requirement names its source (a EuRoC rule, another board's interface, or
a stated need), the mechanism that meets it, and how it is verified. Once
frozen, a requirement changes only through a row in
[decisions.md](../../decisions.md).

Two rockets: **Ériú** flies at IREC, and the **EuRoC** rocket is the liquid one. Decision numbers are in
[Ogma2's decisions](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md) and [Fajita's](https://github.com/ULAS-HiPR/fajita/blob/main/decisions.md).

## The harness, both rockets

| ID | Requirement | Source | Mechanism | Verification | State |
| --- | --- | --- | --- | --- | --- |
| R-1 | Every power lead is tied to the sled right beside J101 (Burrito), J601 and J604 (Churro). The crimps carry no load | Ogma2 D-22Dec.1 | A tie point on the sled beside each connector | Look at every build. **Important, once, first board:** the shake and knock test ([battery path](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/reviews/2026-12-22-battery-path.md), test 6) | Set by Ogma2. How each tie is made is open |
| R-2 | No contact that was squeezed, glued or repaired ever flies | Ogma2 D-22Dec.1 | Cut it off and crimp a new one | Look at every contact before each flight | Set by Ogma2 |
| R-3 | The leads of J101 and J102 never share a bundle, all the way back to Churro's J604 and J605 | Ogma2 D-26Dec.1. If they rub through, the battery's 8.4 V reaches Burrito's 3.3 V | Two routes on the sled. J101 is at Burrito's aft edge on the left, J102 on its right edge | The harness drawing, then a look at every build | Set by Ogma2 |
| R-4 | Every connector that flies is keyed, shrouded and locking, and no plug fits another feed's socket | Ogma2 D-21Nov.12, D-19Nov.5 | A different family or size for each. **Not met yet.** On Churro the three battery sockets (J601, J602, J603) are one part, side by side. With the CATS battery's lead in J601, both recovery computers would run on one battery (EuRoC LV-0240), and Burrito would still start with normal readings (inferred, not tried). The umbilical's input and the lead to Burrito (J401, J604) are one part too: swapped, the battery's 8.4 V reaches the umbilical's contacts at the skin. Proposed: six circuits for J601 and another format for J401. Burrito's two CAN sockets (J501, J502) are a pair, 7.4 mm apart, too close for a tie: label each lead, and check at every build that each bus hears its own board. Its two SMAs are a pair, 53 mm apart: label each lead and tie it where it can't reach the other socket. Two things don't lock: the umbilical's pull-away, by design, and Burrito's USB-C, which is clamped (R-12) | Try every plug in every other socket by hand, with real parts, before the boards are ordered | Rule set by Ogma2. The trial is open, the fixes are proposed |
| R-5 | Every harness is built to a drawing (pin numbers, wire, contacts, strain relief), has slack at both ends and passes a tug test by hand | EuRoC LV-0480, LV-0490; IREC DTEG 6.12 |  | Tug and continuity test on every harness | Set by the rules. No drawing yet |

## The access panel, both rockets

| ID | Requirement | Source | Mechanism | Verification | State |
| --- | --- | --- | --- | --- | --- |
| R-6 | One panel, on the side away from the launch rail, holds everything the pad crew touches: R-7 to R-13 | Ogma2 D-21Nov.5; EuRoC LV-0280, LV-0540 | Mounted on the skin, secured for flight (LV-0260) | Mock-up first, then the rocket on a rail | Set by Ogma2 |
| R-7 | **Pyro arm.** One switch for all three of Burrito's channels. It stays where it's put, is worked from outside, and is rated above its 4 A fuse at 8.4 V DC | Ogma2 D-1Dec.10, D-21Nov.12; EuRoC LV-0530, LV-0540; IREC DTEG 6.14, 6.15 | A key or a screw, not a toggle, so vibration can't move it (proposed). Its lead goes to J6101 (Molex Mini-Fit Jr., 39281023 on the board) | Switch open: nothing at Burrito's outputs, whatever the firmware does. Shake test | Set by Ogma2. The switch is open |
| R-8 | The pyro channels fire at the lowest battery voltage through the real panel wiring, there and back | Ogma2 D-21Nov.5 | Wire thick enough for the length | Fire inert loads through the real harness, battery at its lowest | Set by Ogma2 |
| R-9 | **Salsa's arm key.** In series in Salsa's power feed (ACT), for at least 25 A | Ogma2 D-14Dec.10, D-28Dec.1; EuRoC LV-0700 | After the battery's 25 A fuse | Key open: no fin, canard or RCS valve moves | Set by Ogma2. On EuRoC's rocket the long run down and back is open (Ogma2, 28 Dec) |
| R-10 | **The CATS Vega's switch.** Its own, in its own battery's lead | Ogma2 D-18Nov.2, D-21Nov.5; EuRoC LV-0470 |  | The Vega starts and stops without touching Burrito | Set by Ogma2. The switch is open |
| R-11 | **Burrito's on/off loop.** Open means off. It isn't an arm. Churro has none | Ogma2 D-22Nov.18, D-14Dec.8 | J103: Molex Micro-Fit 3.0, two circuits, 43650-0215 on the board | Loop open: Burrito is off | Set by Ogma2 |
| R-12 | **Burrito's USB-C.** Only Burrito's: Salsa's and Fajita's stay at their boards. It changes settings and reads logs; nothing is flashed on the rail | Ogma2 D-24Nov.18, D-21Nov.4 | An extension from J4401. USB-C doesn't lock, so its plug at Burrito is clamped to the sled (D-1Dec.13) | Settings and logs through the panel with the rocket closed. The plug stays in through the shake test | Set by Ogma2 |
| R-13 | **The umbilical.** Two contacts, 5 V at up to 3 A. It only charges the batteries, and it pulls away at Go. There is no battery hatch | Ogma2 D-14Dec.7, D-16Dec.5, D-20Nov.1; EuRoC LV-0310, Appendix C | A pull-away plug at the skin; a two-way Micro-Fit at Churro (J401) | All three batteries charge at once. 50 live plug-ins with the real cable (Ogma2 D-21Nov.3) | Set by Ogma2. The plug, and who pulls it, are open (Jay, propulsion) |
| R-14 | Every switch, plug and port is labelled, with on and off marked | Ogma2's [panel brief](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/briefs/access-panel.md) |  | Somebody who has never seen it works it from the labels | Set by Ogma2 |
| R-15 | The crew at the panel hears Burrito's sounder: it says go or no-go at arming. At IREC it has to be heard with your head at least 100 mm from the rocket, in a face shield, over 76 dBA of background noise and a 32 km/h wind | Ogma2 D-19Nov.4; IREC DTEG 6.16 ([rules sweep](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/requirements/2026-11-21-rules-sweep.md), flag 2) |  | Bay closed, stand at the panel. On EuRoC's rocket the panel is far below the bay, so try it early | Set by Ogma2 |
| R-16 | Hawkeye's own switch | Hawkeye HK-17; IREC DTEG 4.3.5 (transmitters off when not in use) |  |  | Asked for by Richard, open |

## The access panel, EuRoC only

| ID | Requirement | Source | Mechanism | Verification | State |
| --- | --- | --- | --- | --- | --- |
| R-17 | The panel sits low: everything on it is reached from the ground with the rocket upright and closed, without a ladder or a stool | EuRoC LV-0260, LV-0270, LV-0540; Ogma2 D-21Nov.5, D-24Nov.21 | In the lowest 1.8 m or so, where Aerostructures puts openings (AER-18) | Mock-up at its real height, then the rocket on the rail | Set by Ogma2. The position is open (James, Jay) |
| R-18 | No arming key sits at the same clock position as a hatch it deploys | EuRoC LV-0550 |  | Check against the recovery hatches in CAD | Set by EuRoC |
| R-19 | Every wire that passes the nitrous tank has insulation made for the cold, like PTFE | EuRoC LV-0500 for the recovery wiring; Ogma2's [panel brief](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/briefs/access-panel.md) for the rest | The panel's wires go up through the tanks' downcomer, with a connector at every joint they cross | The wire's data sheet | Set by EuRoC for the recovery wiring, proposed for the rest |

**The valve power switch: proposed, not settled.** Fajita asks eight things of the panel, in its
[pull request 1](https://github.com/ULAS-HiPR/fajita/pull/1), on a page that also has the numbers, two switches that would do
and the steps at the pad. The key may end up carrying five valve servos instead of nine, with a 25 A fuse instead of
30 A, if the e-regs' vents come off it. So don't buy a switch yet.

| ID | Requirement | Source | Mechanism | Verification | State |
| --- | --- | --- | --- | --- | --- |
| R-20 | **One switch breaks the positive side** of the valve servos' wire, not GND | Fajita, row 1; EuRoC Appendix E1 | It sits in the wire itself, after the battery's slow fuse (25 A or 30 A). No chip in between | Key out: no valve servo on this wire moves, and the boards still report their pressures. Every assembly, and at the pad before filling | Proposed by Fajita |
| R-21 | It is rated for at least 50 A continuous, at 12 V DC or more | Fajita, row 2 | Candidates: SCI MBS10.1, Baywatt BD50 | The maker's rating | Proposed by Fajita. The switch is open |
| R-22 | The key comes out only when it's off | Fajita, row 3 |  | Try it | Proposed by Fajita |
| R-23 | It is reached from the ground, with the rocket closed | Fajita, row 4; EuRoC LV-0260, LV-0270 | On the panel (R-17) | With R-17 | Proposed by Fajita |
| R-24 | It is labelled "VALVE POWER", with on and off marked, and its key doesn't fit Salsa's switch | Fajita, row 5 | Two different kinds of switch, or two different keys | Try each key in the other switch | Proposed by Fajita |
| R-25 | Vibration and airflow can't turn it off in flight | Fajita, row 6 |  | **Important, once:** shake it with 5 A through it. The current never drops out | Proposed by Fajita |
| R-26 | Its two wires run side by side, 12 AWG or thicker. They and the switch stay away from the data, arming and USB wires, so their current (22 A at worst for five servos, 40 A for nine) disturbs nothing | Fajita, row 7; Seán, 30 Dec | Its own corner of the panel | 20 A through it while Burrito's USB and arm reading run: no errors (proposed) | Proposed by Fajita |
| R-27 | Its connector is keyed, shrouded and locking, takes at least 40 A, and can't mate with Salsa's key lead | Fajita, row 8 |  | The maker's rating, then R-4's trial | Proposed by Fajita |

Not on the panel: the igniter's arm. It has to work with nobody within 15 m (LV-0030), so it's done from a distance.

## The access panel, Ériú only

| ID | Requirement | Source | Mechanism | Verification | State |
| --- | --- | --- | --- | --- | --- |
| R-28 | The panel sits on the av-bay itself, away from the rail | Ogma2 D-24Nov.21 | IREC gives stepladders at the pad (DTEG 6.15.6) | Its height on the rail against what you can reach from a 10 ft stepladder | Set by Ogma2 |
| R-29 | Every arming switch works with your head at least 100 mm from the rocket, and in a face shield | IREC DTEG 6.15.3, 6.15.4 |  | Try it on the mock-up, face shield on | Set by IREC |
| R-30 | The GPS tracker has its own switch, unless IREC takes the CATS Vega as the tracker | Ogma2 D-21Nov.5; IREC DTEG 4.2.3 |  |  | Set by Ogma2. Open |
| R-31 | The switch positions go in the OpenRocket file | IREC DTEG 6.15.6 |  | Look in the file | Set by IREC |

Not on the panel: Cornstar's screw switch, which has its own hole at the nose.

See [Burrito's requirements](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/requirements/burrito.md) for a worked
example, and the [rules sweep](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/requirements/2026-11-21-rules-sweep.md)
for EuRoC SRD 1.1 and IREC 2027 against the core.
