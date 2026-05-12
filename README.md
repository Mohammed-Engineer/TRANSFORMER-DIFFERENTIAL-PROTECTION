# Transformer Differential Protection
# Ladder Logic Programme

## About
Transformer differential protection system
designed in ladder logic based on real
transformer testing experience at Powerstar
Manufacturing Birmingham UK.

## What Is Differential Protection?
Compares current flowing INTO transformer
with current flowing OUT of transformer.
If difference is too high — internal fault!
Both circuit breakers trip immediately!

## Scenario
11kV/415V Distribution Transformer
Primary Side: 11kV HV Circuit Breaker CB1
Secondary Side: 415V LV Circuit Breaker CB2
Rated Current: 100A primary

## Normal Condition
Primary CT = 100A
Secondary CT = 95A
Difference = 5A
5A is less than 20A threshold
No trip — system normal! ✅

## Fault Condition
Internal winding fault detected!
Primary CT = 100A
Secondary CT = 50A
Difference = 50A
50A exceeds 20A threshold
FAULT DETECTED! ❌

## What Happens On Fault
- DIFF HIGH activates
- CB1 HV side trips immediately
- CB2 LV side trips immediately
- Alarm sounds
- Lockout prevents dangerous reclose
- Engineer investigates and resets

## Ladder Logic Rungs
- Rung 1: SUBTRACT PRIMARY minus SECONDARY = DIFF
- Rung 2: COMPARE DIFF greater than 20A
- Rung 3: DIFF HIGH triggers CB1 TRIP
- Rung 4: DIFF HIGH triggers CB2 TRIP
- Rung 5: DIFF HIGH triggers ALARM
- Rung 6: Both CBs tripped activates LOCKOUT
- Rung 7: RESET with no lockout resets system

## Protection Features
- Percentage differential 20% threshold
- Both HV and LV isolation
- Lockout prevents auto reclose
- Manual reset after fault cleared
- Speed less than 20 milliseconds

## Based On Real Experience
Powerstar Manufacturing Birmingham UK
Transformer testing up to 22kV 4MVA
Routine and type testing FAT
Turns ratio winding resistance IR testing
DGA SFRA BDV oil tests

## Platform
PLC Fiddle Simulator
Ladder Logic IEC 61131-3 Standard
Math subtract and compare functions used

## Related Standards
IEC 60076 Power Transformers
IEC 60255 Measuring Relays
Percentage differential protection principle

## Author
Mohammed Azam Ali MIET
Final Testing Engineer
Schneider Electric Leeds UK
Transformer Testing Engineer
Powerstar Manufacturing Birmingham UK
GitHub: github.com/Mohammed-Engineer
