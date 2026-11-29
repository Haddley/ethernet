# T568B Wiring Notes — Keystone Jack (A/B labelled)

## Reference photos
- `933495013_3535711300098762_5998410311713446428_n.jpg` — blurry, jack rotated 180° vs. the second photo
- `934907180_1656878888991724_5804047664098277746_n.jpg` — clear photo used for the mapping below
- Annotated output (scratchpad, not in this folder):
  `/private/tmp/claude-501/-Users-neilhaddley-ethernet/3b25bded-85bf-46ab-b990-46e2129fcefc/scratchpad/T568B_labeled.png`

## T568B colour order (RJ45 pin 1–8)
| Pin | Wire |
|---|---|
| 1 | White/Orange |
| 2 | Orange |
| 3 | White/Green |
| 4 | Blue |
| 5 | White/Blue |
| 6 | Green |
| 7 | White/Brown |
| 8 | Brown |

## Reading the jack's label strip
- Four colour blocks, each with an **A** column and a **B** column. Use **B**.
- Only the orange and green pairs differ between A and B. Blue and brown are the same.
- In each column, the icon with the white diagonal stripe = white/colour wire; the solid square = solid wire.

## Slot-by-slot map (photo orientation: rear view, punch-down slots facing you, label strip in the middle)
| Slot | Pin | Wire |
|---|---|---|
| Left, 1st from top | 1 | White/Orange |
| Left, 2nd | 2 | Orange |
| Left, 3rd | 7 | White/Brown |
| Left, 4th (bottom) | 8 | Brown |
| Right, 1st from top | 6 | Green |
| Right, 2nd | 3 | White/Green |
| Right, 3rd | 5 | White/Blue |
| Right, 4th (bottom) | 4 | Blue |

Layout:
```
 L1 pin1 W/Orange     pin6 Green    R1
 L2 pin2 Orange       pin3 W/Green  R2
        [ A B | B A ]
 L3 pin7 W/Brown      pin5 W/Blue   R3
 L4 pin8 Brown        pin4 Blue     R4
```

## Gotchas
- The top-right green block is reversed (solid on top, striped below), so Green (pin 6) is above White/Green (pin 3). An earlier draft had these swapped.
- Order within each pair was inferred by lining up the label icons with the slots; it wasn't verified against the jack's circuitry. Check the icons on the jack before punching down.
- The other end of the cable must also be T568B (straight-through run).
- Untwist each pair only as far as needed (under about 13 mm), punch down with the blade facing the outside edge.
- Test the finished run with a cable tester; a swapped orange/green pair is the most common mistake.
