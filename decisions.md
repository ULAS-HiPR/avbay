# Avbay decisions

One row per decision, newest first. **Decided** rows override older text
anywhere in this repository. **Proposed** rows wait for the owner. **Open**
rows need an answer and someone to give it. **Replaced** rows are kept so old
references still resolve. Only Alex moves a row to Decided.

IDs: `D-<day><month>.<n>`, as in Ogma2 (D-2Dec.1 is the first decision of
2 December).

Decisions about the core that bind Avbay live in [Ogma2's decisions](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md);
[current-system.md](current-system.md) lists them.

## Decided

| ID | Date | Decision | Why | Still to check |
| --- | --- | --- | --- | --- |

## Proposed

| ID | Date | Proposal | Why | Downside | Alternative | Smallest test |
| --- | --- | --- | --- | --- | --- | --- |

## Open

| ID | Question | Who answers | Note |
| --- | --- | --- | --- |
| O-1 | Where the packs and the CATS Vega sit | Alex with mechanical |  |
| O-2 | Whether the module sits just above or just below the av-bay | Alex with mechanical |  |
| O-3 | The drogue joint above the module | James |  |
| O-4 | Wires and the charging bus through the RADAX joints (Anav thinks wires pass through) | Alex, Anav |  |
| O-5 | Interference from our electronics on the quantum magnetometer | Arnav |  |
| O-6 | Switch and plug parts; the panel's position and height; the wires' route | Alex | No raceways: the wires go through the tanks' downcomer (Ogma2's current system). What each switch has to carry is in the [requirements](docs/requirements/README.md) |
| O-7 | How the umbilical is pulled | Jay, propulsion | Its contacts are settled: two, 5 V at up to 3 A (Ogma2 D-14Dec.7, D-16Dec.5) |
| O-8 | Where the E1 valve disconnect sits | Alex with Fajita | Proposed 30 December: a keyed switch on the access panel, in the valve servos' wire (Fajita's [pull request 1](https://github.com/ULAS-HiPR/fajita/pull/1); R-20 to R-27). Still open: how many servos it carries, which switch, and where on the panel |

## Replaced

| ID | Was | Replaced by |
| --- | --- | --- |
