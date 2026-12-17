# Testing and limitations

The source is the ENG251 Project 1 User Technical Manual, analysis and conclusion sections. The team reports successful prototype demonstration; separate raw measurements or test recordings were not provided. The table separates reported design features from independently verified results.

| Area | Documented feature or outcome | Evidence limitation |
|---|---|---|
| Train detection | Simulated inputs and time validation; bidirectional detection described | No independent scenario-by-scenario test logs supplied |
| Warning outputs | Alternating lights and audible warning logic | Ladder screenshots; timing not independently measured |
| Pneumatic control | Timed gate deployment described | No raw actuator timing measurements supplied |
| Abnormal conditions | Emergency override, second-train logic and power-loss response considered | No independent fault-injection or safety certification evidence |
| Iterative development | Three code iterations documented | Original screenshots and native project archives; not recompiled or rerun |

## Limitations acknowledged by the team

- Fixed timing does not adapt to train speed.
- No communication with nearby traffic light systems.
- No road vehicle detection.

## Future development

Investigate adaptive timing, traffic coordination and more systematic simulation-based test documentation. Any real-world railway application would require qualified safety engineering, appropriate standards verification and independent validation.

[Back to project overview](../README.md)
