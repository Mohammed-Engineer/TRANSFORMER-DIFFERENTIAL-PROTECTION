
# âš¡ Transformer Differential Protection
# Ladder Logic Programme

![PLC](https://img.shields.io/badge/PLC-Ladder_Logic-orange?style=for-the-badge)
![IEC 60255](https://img.shields.io/badge/IEC_60255-Protection_Relays-blue?style=for-the-badge)
![IEC 60076](https://img.shields.io/badge/IEC_60076-Transformers-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

> Transformer differential protection in PLC ladder logic â€” automatically compares primary and secondary currents, detects internal faults and trips both HV and LV circuit breakers instantly.

---

## ðŸ” How Differential Protection Works

```
PRIMARY CT (11kV side)  â†’  Measures current IN  â†’  100A
SECONDARY CT (415V side) â†’  Measures current OUT â†’  95A
DIFFERENCE              â†’  5A  â†’  Below 20A threshold â†’ NORMAL âœ…

INTERNAL FAULT:
PRIMARY CT              â†’  100A
SECONDARY CT            â†’  50A  (current lost inside transformer!)
DIFFERENCE              â†’  50A  â†’  Above 20A threshold â†’ TRIP âŒ
```

---

## ðŸ—ï¸ System Scenario

| Parameter | Value |
|---|---|
| Transformer | 11kV/415V Distribution Transformer |
| Primary CB | CB1 â€” 11kV HV Circuit Breaker |
| Secondary CB | CB2 â€” 415V LV Circuit Breaker |
| Rated Current | 100A primary |
| Trip Threshold | 20A differential (20%) |
| Trip Speed | < 20 milliseconds |

---

## ðŸš¨ Fault Condition â€” What Happens

1. Internal winding fault occurs
2. DIFF HIGH activates immediately
3. CB1 (HV side) trips â€” 11kV isolated
4. CB2 (LV side) trips â€” 415V isolated
5. Alarm sounds â€” engineer notified
6. LOCKOUT prevents dangerous auto-reclose
7. Engineer investigates, clears fault, resets

---

## ðŸ“‹ Ladder Logic Rungs

| Rung | Function |
|---|---|
| Rung 1 | SUBTRACT: Primary minus Secondary = DIFF |
| Rung 2 | COMPARE: DIFF greater than 20A threshold |
| Rung 3 | DIFF HIGH triggers CB1 TRIP (HV side) |
| Rung 4 | DIFF HIGH triggers CB2 TRIP (LV side) |
| Rung 5 | DIFF HIGH triggers ALARM |
| Rung 6 | Both CBs tripped â†’ LOCKOUT activated |
| Rung 7 | RESET clears lockout after fault cleared |

---

## ðŸ’¼ Based On Real Experience

Built from real transformer testing experience at **Powerstar Manufacturing Birmingham UK** â€” routine and type testing FAT of distribution transformers up to 22kV/4MVA including turns ratio, winding resistance, IR, DGA, SFRA and BDV tests.

---

## ðŸ“ Standards Applied

![IEC 60076](https://img.shields.io/badge/IEC_60076-Power_Transformers-grey?style=flat-square)
![IEC 60255](https://img.shields.io/badge/IEC_60255-Protection_Relays-grey?style=flat-square)
![IEC 61131](https://img.shields.io/badge/IEC_61131--3-Ladder_Logic-grey?style=flat-square)

---

**Platform:** PLC Fiddle Simulator | **Standard:** IEC 61131-3  
**Author:** Mohammed Azam Ali MIET | Final Testing Engineer â€” Schneider Electric Leeds UK  
**Previously:** Transformer Testing Engineer â€” Powerstar Manufacturing Birmingham  
**GitHub:** github.com/Mohammed-Engineer
