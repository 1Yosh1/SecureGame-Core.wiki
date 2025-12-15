Welcome to the SecureGame-Core wiki!
# SecureGame-Core Wiki

Welcome! This wiki is the living documentation for **SecureGame – Gamified MFA Trainer** (core engine + logic).
It explains what the system does, how to run it, and how the main modules fit together.

## What is SecureGame?
SecureGame is a gamified training environment that simulates realistic authentication sessions and security decisions:
logins, MFA challenges, step-up authentication, lockouts, anomaly triggers, and explainable risk scoring.

The goal is to make MFA behavior **observable, configurable, and explainable**, not a black box.

## Repository focus
This repository contains the **core logic**:
- Discrete-event **Simulation Engine**
- **Risk Engine** (rules + interpretable ML on synthetic simulator data)
- **Anomaly Workflow** (multi-signal scoring + fusion)
- **Phish-o-Meter** (reasoning-based phishing severity + explanations)
- Scenario configuration via **JSON**

External utilities (GeoIP, TF-IDF, TOTP/WebAuthn libs) are used only as helpers.

## Quick start (when code is ready)
- Build: `./gradlew build`
- Run demo scenario: `./gradlew run`  
  Output shows the session timeline, risk score, decision (ALLOW / STEP-UP / DENY), and top reasons.

## Core concepts
**Session timeline**
A simulated session is a sequence of timestamped events (e.g., login attempt → risk eval → MFA → decision).

**Determinism**
The simulator can run with a fixed seed so the same scenario produces the same result.

**Explainability**
Every decision produces a short “why” list (top reasons that increased risk).

## Modules
- **simulation/**: event queue, state machine, policy evaluation, deterministic runs
- **risk/**: features, rule scoring, logistic regression inference, top-k reasons
- **anomaly/**: signal extraction (time/geo/device/UA/failures) + fusion logic
- **phish/**: message/url checks, severity score, explanation phrases
- **scenarios/**: JSON scenarios + loader/compiler
- **data/**: synthetic dataset export (CSV)

## Scenarios
Scenarios live in `/scenarios/` and describe:
- user baseline (typical location/time/device)
- attacker vs normal behavior settings
- seed, event templates, and thresholds

Example scenarios (planned):
- `normal_login.json`
- `attacker_new_device_far_geo.json`

## Team
- Hanan Abdella
- Eyoas Zewdie

## Notes
This wiki will evolve as implementation progresses. If something is unclear, we document it here rather than hiding it in code.