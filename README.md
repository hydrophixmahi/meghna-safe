# ORBITRA: Close-Approach Decision Support for Meghna-Sat 1

**Team Astrocore13**

3rd BSCF National Astronomy Camp-26, Secondary Group. Part A: SpaceTech Digital Project, **Track A (Working Prototype)**.

## Problem

A junior night-shift operator receives close-approach warning **CDM-2026-884** for Meghna-Sat 1. The tool turns the raw numbers into a risk readout, a recommended action and the next checks.

## Our idea

Meghna-Sat 1 faces a predicted 420 m miss with ±650 m uncertainty. Dodging costs fuel and mission life, while waiting too long can close the window for a burn. ORBITRA turns the alert into three answers: how serious the risk is, what to do now and what to check next. It shows its reasoning, and a human makes the decision.

## Solution design

```mermaid
flowchart TD
    A[Enter alert values] --> B{Pc at least 1 in 10,000?}
    B -- No --> M[Monitor Only]
    B -- Yes --> C{Upload deadline passed?}
    C -- Yes --> E[Escalate Now]
    C -- No --> D{Fresh radar still due before the deadline?}
    D -- Yes --> W[Prep and Wait for Fresh Radar]
    D -- No --> X[Immediate Avoidance Burn]
```

### Screen design

1. **Answer first:** the action and risk level appear at the top, color-coded.
2. **Context:** cards for fuel, debris, mission and satellite.
3. **Action:** next steps, reasons and the pre-burn checklist.
4. **Detail:** deeper checks, science and calculations.

### Key calculations

| Calculation | Sample case |
|---|---|
| Pc ÷ threshold | 8.5 × 10⁻⁴ ÷ 1 × 10⁻⁴ = 8.5 |
| Miss ÷ uncertainty | 420 ÷ 650 = 0.65 |
| Upload deadline | 26 − 12 = 14 h |
| Time to act after radar | 14 − 5 = 9 h |
| Orbital speed at 540 km | √(398600 ÷ 6918) ≈ 7.59 km/s |

## How to run

Open the live version: https://meghnasafe.vercel.app

Or run it locally:

1. Download `index.html`.
2. Open it in a modern browser with an internet connection.

No installation or API key is needed. The page loads its libraries and orbit data online.

## Run the common sample case

1. Open **Risk Assessment**.
2. Click **Enter data manually**.
3. Click **Load CDM-2026-884 sample**.
4. Leave "Fresh radar values are already entered" unticked.
5. Click **Analyze**.

## Input

| Alert parameter | Value |
|---|---|
| Protected satellite | Meghna-Sat 1, 540 km |
| Intruder object | SL-16 DEB, about 0.4 m, uncontrollable |
| Time to closest approach | 26 h |
| Predicted miss distance | 420 m |
| Combined position uncertainty | ±650 m |
| Collision probability (Pc) | 8.5 × 10⁻⁴ |
| Next radar update | in 5 h |
| Burn upload deadline | 12 h before closest approach (14 h from now) |
| Fuel remaining | 18% (one burn costs about 2 months of mission life) |
| Mission task | Coastal flood mapping, southern Bangladesh, in 18 h |

## Decision logic

The rules are checked in this order:

| Condition | Recommendation |
|---|---|
| Pc below 1 × 10⁻⁴ | Monitor Only |
| Pc high and upload deadline passed | Escalate Now |
| Pc high and fresh radar arrives before the deadline | Prep & Wait for Fresh Radar |
| Pc high and fresh radar is already entered, or would arrive too late | Immediate Avoidance Burn |

## Final recommendation for the sample case

**Prep & Wait for Fresh Radar** (risk level: HIGH)

- Pc is 8.5 times the 1 in 10,000 threshold.
- The ±650 m uncertainty is wider than the 420 m miss distance.
- Radar arrives 9 h before the upload deadline.

### Next checks

1. Prepare the burn commands now.
2. At hour 5, enter the new radar values and analyze again.
3. Decide before hour 14. If radar is late, decide at hour 12 with current data.
4. Before any burn, screen the new orbit for debris, check the flood-mapping pass, confirm fuel and get supervisor approval.

## Other features

- **Science and math panels:** explain the alert terms and show the calculations.
- **Live Tracker:** 3D globe and 2D map using SGP4 orbit propagation.
- **Satellite catalog:** includes Meghna-Sat 1 as a demo satellite (NORAD 99001).
- **Debris catalog:** fragments from Fengyun 1C, Cosmos 2251 and Iridium 33.

## Real and demo data

| Data | Source |
|---|---|
| Satellite and debris orbits | CelesTrak (may be cached; approximate offline samples are used for satellites if the feed fails) |
| Alert values | Camp sample case |
| Meghna-Sat 1 orbit | Made up for demonstration |
| SL-16 DEB path on the globe | Made up to match the 420 m miss |
| BSCF as operator | Demo assignment only |

## Future work

- Read real alert (CDM) files directly.
- Calculate Pc from full covariance data.
- Compare burn options by fuel cost and effect on the mission.

## Limitations

- The recommendation uses the Pc that is entered. The tool does not produce an official Pc.
- The Pc formula in the math panel is a simplified teaching estimate.
- It does not detect conjunctions or plan the burn (size, direction or timing).
- A human operator makes the final decision.

## AI disclosure

This project was built with help from AI coding assistance (Anthropic's Claude), including code for the risk logic, demo satellite, debris layer and this README.

## Built with

HTML, JavaScript, Tailwind CSS, three.js, Leaflet and satellite.js.
