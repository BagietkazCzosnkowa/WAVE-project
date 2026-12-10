
Type: ASV

Layout: Catamaran, with two independent floats and platform between them.

Production technology: 3D printing

# Dimensions:
## Float:
Length: < 500 mm

Width: < 220 mm

Height: < 220 mm

## Overall:
Length: < 500 mm

Width: < 1000 mm

Height: < 1000 mm 

Floats spacing(full gap): 250-500 mm

Mass: < 5kg

## Board computer:
SBC - Single Board Computer, most probably Raspberry Pi 3B, or 3B+, because USB ports are needed, and Zero 2 W doesn't have them, and 3 A has only one. 

Steering loop will be handled with separate MCU or on a separate core of SBC.
## Navigation:
INS + GNSS.

I haven't chosen specific models for now, but it would be some of the cheaper ones. 

## Power:
Cheap, multi-use battery. Preferably not LiPo, due to costly chargers. 

Target is to get something over 10 Ah and preferably 12V.

## Propulsion:
Double underwater thrusters. This solution is definitely less complex, then own-made propulsion, with grommets, shafts, motors and controllers. 

08.12.2026 - After quick internet search i decided to go with ApisQueen U01 underwater thrusters. They have acceptable price, and can go with ESC included.  

## Steering:
Differential steering, using double thrusters.

## Communication:
WiFi for short-range large-amount data extraction from ASV

LoRa for telemetry and monitoring for WMCP

## Data collection:
Temperature sensor - for sure this one has to be. It's easiest and cheapest. 

Some other - depends on budget. 

## Budget:
Keep one ASV below 250$ ~ 1000pln. 

## Endurance:
It would be nice to get 1-2 hours of battery life.

## Screws:
M2.5
M5

## Inserts:
| Parameter                            | M2.5 × 4 × 4               | M5 × 8 × 8                 |
| ------------------------------------ | -------------------------- | -------------------------- |
| Insert outer diameter                | 4.0 mm                     | 8.0 mm                     |
| Insert length                        | 4.0 mm                     | 8.0 mm                     |
| Hole diameter                        | 3.5 mm                     | 7.4 mm                     |
| Hole depth (total, from top surface) | 5.0 mm                     | 9.5 mm                     |
| Seat diameter                        | 4.1 mm                     | 8.1 mm                     |
| Seat depth                           | 0.5 mm                     | 1.0 mm                     |
| Edge chamfer at top of seat          | 0.3 mm × 45°               | 0.5 mm × 45°               |
| Wall around hole (minimum)           | 2.0 mm                     | 3.0 mm                     |
| Boss outer diameter (minimum)        | 7.5 mm                     | 14.0 mm                    |
| Perimeters (minimum)                 | 3                          | 4                          |
| Test hole sizes                      | 3.4 / 3.5 / 3.6 / 3.7 mm   | 7.3 / 7.4 / 7.5 / 7.6 mm   |
| Screw length                         | clamped thickness + 3–4 mm | clamped thickness + 6–8 mm |

