# Ladder Logic development

The manual documents three iterations. These are original screenshots, not a reconstructed or independently verified PLC program.

## Iteration 1 — basic timer-based sequence

The team first implemented detection and timed outputs as a proof of concept.

![Iteration 1, network 1](../images/ladder/iteration-1-network-1.png)

![Iteration 1, network 2](../images/ladder/iteration-1-network-2.png)

## Iteration 2 — state-based design

The switching table helped relate control logic to actuator positions. The initial five-state approach was simplified to three operating states.

![Original switching table](../images/switching-table.png)

![Iteration 2, first ladder view](../images/ladder/iteration-2-view-1.png)

![Iteration 2, second ladder view](../images/ladder/iteration-2-view-2.png)

![Iteration 2, third ladder view](../images/ladder/iteration-2-view-3.png)

## Final iteration — coordinated detection, warnings and actuation

### Network 1 — Train detection logic

![Network 1 — Train detection logic](../images/ladder/final-network-1-train-detection.png)

### Network 2 — Crossing detection

![Network 2 — Crossing detection](../images/ladder/final-network-2-crossing-detection.png)

### Network 3 — Warning lights

![Network 3 — Warning lights](../images/ladder/final-network-3-warning-lights.png)

### Network 4 — Alarm

![Network 4 — Alarm](../images/ladder/final-network-4-alarm.png)

### Network 5 — Pneumatic control

![Network 5 — Pneumatic control](../images/ladder/final-network-5-pneumatic-control.png)

### Network 6 — Additional logic

![Network 6 — Additional logic](../images/ladder/final-network-6-additional-logic.png)

[Back to project overview](../README.md)
