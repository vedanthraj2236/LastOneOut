# LastOneOut

**Team VERTEX · THINK MIT Pitchfest 2026 · Maharaja Institute of Technology Mysore**
Domain: Green Energy and Water

## The problem
At lunch and after 4 PM, fans, lights and PCs stay on in empty classrooms and labs.
Nobody switches them off because everyone assumes someone else will.

Our estimate: **up to 38.5 kWh wasted per day** across 38 classrooms and 8 labs.
This is an estimate from assumptions, not a metered reading.

## Our solution
An ESP32 controller that checks whether a room is really empty, checks the class
timetable, **warns first**, and only then switches off.

- Motion sensor plus timetable decide when a room is empty
- Buzzer warning before switch-off, and a one-button override
- Relays switch off lights and fans
- Lab PCs shut down over the network, so unsaved work is kept
- Fail-safe: if the ESP32 fails, devices stay powered
- Planned: mmWave presence sensor for people sitting still, and a dashboard

### Rules used in the simulation
| Situation | Warning | Switch-off |
|---|---|---|
| Outside class time | after 10 empty minutes | at 11 minutes |
| During class time | after 30 empty minutes | at 31 minutes |

## Live demo
3D software simulation of a classroom running these rules:
**[Open the simulation](https://vedanthraj2236.github.io/LastOneOut/)**

You can add or remove people, change the timetable and the current time,
trigger sensor and ESP32 faults, and watch the savings counter.

## Estimated cost and savings
Assumptions: fan 70 W, light 20 W, PC 120 W, 30 PCs per lab, 1 idle hour a day,
24 days a month, tariff Rs 6.80 per unit, 11-minute delay, Rs 1,500 hardware per room.

- Savings: about 31 kWh a day, about Rs 5,130 a month
- Campus hardware: about Rs 0.69 lakh (installation extra)
- Payback: about 13 months
- Hardware demo (one room): about Rs 1,100

## Status
Software simulation only. No hardware has been built yet.
Next step: a one-room hardware demo (ESP32, PIR sensor, relay, LEDs, buzzer).

## Team
- Vedanth K (Technical Lead)
- Unnathi M (Innovation Lead)
- Vaishali M C (Business Lead)

CSE-IC, MIT Mysore · vedanthraj789@gmail.com
