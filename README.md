# PLC-Based Railway Crossing Automation

**ENG251 Project 1 · Murdoch University · Semester 1, 2026**  
**Team project:** Corey Scott-Lobmiller, Thomas Arentz and James Liam Jones

An educational railway level-crossing control prototype developed in Siemens TIA Portal. The team designed a ladder-logic program to coordinate simulated train detection, audible and visual warnings, and pneumatic boom gates, with attention to sequencing, abnormal conditions and power-loss response.

> **Scope:** University laboratory prototype, not a certified railway signalling or safety system. This repository documents the team's design and reported results; it is not a construction or deployment guide.

## Project overview

The objective was to translate a railway crossing control problem into a PLC-based sequence. Push-button inputs simulated train detection. The controller managed warning outputs and gate actuation, while the design considered train clearance, multiple trains and emergency override conditions.

| Platform / feature | Project specification |
|---|---|
| PLC | Siemens S7-1500, S7-1512C-1 PN |
| Engineering software | Siemens TIA Portal; V19 project files recovered |
| Programming | Ladder Logic (LAD) |
| Control hardware | Digital inputs/outputs, solenoid valves, pneumatic cylinders, relays, LEDs and siren |
| Control supplies | 24 V; final wiring drawing also labels a 12 V supply |
| Timing logic | TONR timers, clock memory, SR toggles and input validation |
| Development | Three documented iterations |

## My involvement

I collaborated with Thomas Arentz and James Liam Jones on the ENG251 group project. The project demonstrates team experience with industrial PLC programming, sequential control, electrical design and technical documentation. The available manual credits the three authors jointly and does not identify which individual authored every network or drawing; no exclusive ownership of shared work is claimed.

## Control sequence

The following is a high-level summary of the documented prototype, not a safety-rated control specification:

1. **Idle:** monitor simulated train inputs.
2. **Approach detection:** validate the input and retain the train-present condition.
3. **Warning:** activate the visual and audible indications.
4. **Gate control:** operate the pneumatic actuators after the warning interval.
5. **Crossing occupied:** retain warning and gate conditions while the train is present.
6. **Clearance/reset:** release the warning state only when the programmed clearance conditions are met; the design also considers a second approaching train.

The team considered emergency override and de-energised gate behaviour in its design. The reported 10-second warning-to-gate interval, 1 Hz alternate warning indication and fixed timing are laboratory design settings, not independently validated rail safety parameters.

## Ladder Logic implementation

The final iteration used several interconnected networks instead of the initial simple timer sequence. Screenshots below are original team documentation.

### Warning outputs

![Final ladder logic network 3: warning lights](images/ladder/final-network-3-warning-lights.png)

Alternating output logic uses clock memory and the train-present / crossing conditions.

### Input validation and crossing detection

![Final ladder logic network 2: crossing detection](images/ladder/final-network-2-crossing-detection.png)

The controller uses a timer to validate the simulated crossing input.

[View all final ladder networks and development iterations](docs/ladder-logic.md).

## Electrical design

![Final iteration electrical wiring diagram](images/wiring-final.png)

*Final wiring diagram from Appendix A.5 of the team manual. This is original educational documentation, not a verified installation schematic.*

The earlier wiring diagram is preserved separately so the evolution of the design can be reviewed. See [design development](docs/design-development.md).

## Results and engineering reflection

The technical manual reports a successful educational demonstration of the PLC-based control design following three development iterations. Its final design incorporated bidirectional detection, warning and gate sequencing, train-clear logic and emergency override provisions. No independent test log, raw timing measurements or certified safety validation has been supplied with this portfolio.

The team identified limitations in fixed timing, absence of integration with nearby road traffic controls, and lack of vehicle detection. Future work could investigate adaptive timing and interface coordination in simulation, with any safety-critical implementation subject to appropriate professional design and verification.

[Read the testing and limitations summary](docs/testing-and-limitations.md).

## Technical skills demonstrated by the team

- Industrial PLC programming in Siemens TIA Portal and Ladder Logic.
- State-based sequencing and timer / memory logic.
- Digital input and output mapping, pneumatic actuation and warning outputs.
- Iterative design, troubleshooting and technical documentation.
- Safety-oriented control concepts and abnormal-condition analysis.

## Source files and attribution

This case study is based on the team's ENG251 Project 1 User Technical Manual (2026), particularly its final design, analysis and Appendix A. Original images are reproduced from that manual. The native TIA Portal archives are kept separate for private review, rather than included in the proposed public repository. No licence is granted for redistribution of team or university material; obtain permission before publishing. All source code and wiring would require verification before any use.
