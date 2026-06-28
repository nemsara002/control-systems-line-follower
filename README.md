# Control Systems Contribution — Line-Follower Digital Twin (MC3113, Team 04)
> Part of a team project: [Team04-MC3113-Project](https://github.com/KDR1001-lk/Team04-MC3113-Project) (private during grading).

**Role:** Control Systems Engineer
**Responsibility:** Design, tuning, and progressive improvement of the line-following controller across the project's three assessment milestones (CA2 → CA3 → CA4).

---

## Overview

I was responsible for the controller that drives the line-follower digital twin. Over three
development iterations I took the controller from a basic fixed-gain PID — capable only of simple
line tracking — to a **multi-mode adaptive controller** that handles normal tracking, obstacle
avoidance, and fault recovery as distinct operating scenarios (S1 / S2 / S3).

The work focused on three themes: **tuning the core PID for faster, cleaner tracking**, **adding
robustness** (anti-windup, derivative filtering and limiting, saturation handling), and
**extending the controller into a scenario-aware state machine** for obstacle and fault handling.

---

## Controller evolution at a glance

| Aspect | CA2 — Baseline | CA3 — Robust PID | CA4 — Adaptive Multi-Mode |
|---|---|---|---|
| **Controller structure** | Basic PID | Hybrid PID / LQI-style | Multi-mode adaptive (S1/S2/S3) |
| **Proportional (Kp)** | Fixed, Kp = 5.6 | Increased, Kp = 17.0 | Per-scenario (17.0 / 18.0) |
| **Integral (Ki)** | Small, Ki = 0.1 | Stronger + anti-windup, Ki = 1.8 | Anti-windup retained, reset on mode change |
| **Derivative** | Raw derivative term | Filtered derivative | Filtered + mode-specific tuning |
| **Operating modes** | Single mode | Three modes (S1/S2/S3) | Mode switching with state resets |
| **Obstacle handling (S2)** | — | Reduced speed + higher gains | Clearance-based avoidance + direction selection |
| **Fault handling (S3)** | — | Basic fault-safe mode | Fault confirmation + controlled recovery |

---

## Key engineering decisions

### Core PID tuning
- Raised proportional gain (5.6 → 17.0) for **faster response and better disturbance rejection**.
- Strengthened integral action (0.1 → 1.8) to **eliminate steady-state tracking error**, paired with
  anti-windup so the stronger integral term couldn't accumulate during saturation.
- Replaced the raw derivative term with a **filtered derivative**, cutting oscillation and
  sensitivity to sensor noise.

### Robustness improvements
- **Low-pass filtering** applied first to the line-error signal, then to the derivative estimate,
  improving robustness against measurement noise.
- **Integral anti-windup** (limiting + saturation correction) to prevent excessive integral buildup.
- **Derivative limiting / clipping** to suppress spikes from sudden sensor changes — later split into
  separate limits per scenario.
- **Steering saturation** to prevent aggressive maneuvers and improve stability.
- Introduced a **soft deadband** to reduce unnecessary steering near zero error.

### Scenario-aware control (the CA3 → CA4 jump)
- Extended the single-mode controller into a **three-mode state machine**: line tracking (S1),
  obstacle avoidance (S2), and fault handling (S3).
- Added **controller-state management** — resetting PID states on mode transitions to reduce
  transients when switching scenarios.
- **Obstacle avoidance (S2):** moved from a simple "slow down + raise gains" response to a
  **clearance-based avoidance strategy with dynamic left/right direction selection**, targeting
  zero-contact navigation.
- **Fault handling (S3):** added a **fault-persistence check** (confirm the fault over a control
  cycle before reacting) to reduce false triggers, plus controlled recovery with state reset and
  fault-memory management for a smoother return to normal operation.

---

## Outcome

The final controller delivered improved tracking performance (better IAE and stability over the
baseline) while adding obstacle avoidance and fault tolerance that the original PID could not handle
at all — turning a single-purpose line follower into a controller that adapts its behaviour to the
scenario it's operating in.

---

*This document summarises my individual control-systems contribution to a team project
(MC3113 Line-Follower Digital Twin, Team 04). The full repository is owned and maintained by the team.*
