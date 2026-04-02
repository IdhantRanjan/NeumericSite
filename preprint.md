# Closed-Loop Bioelectric Control of Chronic Wound Healing Using Hierarchical Sensing, Edge Inference, and Adaptive Biphasic Stimulation

---

## Abstract

Chronic wounds remain a major clinical and economic burden, in part because current therapies are primarily open-loop and do not adapt to the wound's evolving biochemical and bioelectric state. Here we propose a wearable closed-loop bioelectronic platform for chronic wound management that combines hierarchical sensing, edge-based temporal inference, and adaptive stimulation. The proposed system integrates impedance, pH, lactate, and temperature sensing with a low-power spiking neural network controller that estimates wound state in real time and triggers charge-balanced biphasic electrical stimulation when healing stalls. The initial clinical target is Wagner Grade 2 diabetic foot ulcers, with the goal of improving closure rates, reducing time to closure, and lowering complication burden. We further outline a development pathway from a wound-control wedge to a non-invasive NV-diamond magnetometry interface for biological field sensing and, ultimately, to a bioelectric operating system for living systems.

---

## Introduction

Chronic wound care is still dominated by dressings, passive monitoring, and intermittent clinical review. However, recent closed-loop bioelectronic wound systems demonstrate that adaptive sensing and therapy can be combined in wearable form factors to improve wound management. These developments motivate a new class of devices that do not merely cover tissue but instead estimate tissue state and intervene dynamically.

We hypothesize that chronic wounds can be treated as non-stationary control systems. In this framing, the wound bed has measurable state variables that evolve over time and can be nudged toward a regenerative attractor through appropriately timed intervention. Bioelectronic sensing and stimulation provide an interface to this state space.

---

## System Concept

The proposed platform consists of five functional layers:

1. **Sensing:** impedance, pH, lactate, temperature, moisture, and safety monitoring.
2. **State estimation:** a spiking neural network or reservoir-style temporal model.
3. **Actuation:** charge-balanced biphasic stimulation with current limits.
4. **Telemetry:** wireless data transfer and clinical audit logging.
5. **Safety:** drift calibration, thermal safeguards, and disconnect logic.

The sensing layer is intentionally hierarchical. Impedance serves as a stable reference channel for recalibrating chemical sensors, while pH and lactate function as primary biochemical indicators. This structure supports self-calibration in moist, variable wound environments.

---

## Drift Calibration

Chemical sensors in wound settings are subject to drift, fouling, and cross-sensitivity. A self-calibrating controller can use impedance data as a reference to periodically re-baseline pH and lactate sensors. If sensor disagreement exceeds a threshold, the system should suppress stimulation and revert to safe monitoring. This is essential for robust closed-loop operation in real tissue.

---

## Adaptive Stimulation

The actuation layer should use charge-balanced biphasic pulses rather than direct current. Biphasic stimulation minimizes charge accumulation at the electrode-tissue interface and reduces the risk of polarization and tissue damage. A high-impedance disconnect state should be triggered whenever contact quality, thermal behavior, or impedance stability fall outside safe limits.

---

## Edge Inference

The controller is designed for low-power edge deployment. Spiking neural networks are a strong candidate because they can model temporal patterns efficiently and are compatible with low-power inference workflows. The objective is not to maximize stimulation but to minimize the distance between the observed wound state and a learned healthy healing trajectory.

---

## Clinical Translation

The initial use case is Wagner Grade 2 diabetic foot ulcers. This indication is clinically important, commercially legible, and suitable for a narrowly scoped De Novo strategy. The desired endpoints are complete closure at 12 weeks, faster reduction in wound area, and reduced escalation to infection or amputation.

---

## Development Pathway

The system should progress through:

1. Benchtop phantoms.
2. Skin phantoms.
3. Ex vivo porcine or cadaveric skin.
4. Small animal wound models.
5. Large animal models.
6. Pilot human feasibility.

This staircase is necessary because the product sits at the intersection of device engineering, signal processing, and living tissue control.

---

## Long-Term Platform Trajectory

The longer-term roadmap extends beyond wound care. NV-diamond magnetometry offers a potential non-invasive, room-temperature biosensing modality for weak biological fields. In parallel, automated organoid culture and scalable 3D biology are making wetware systems increasingly reproducible and instrumentable. The same sensing-control stack used for wound therapy may therefore become a general interface for living computation.

---

## Conclusion

Closed-loop bioelectric wound therapy is emerging as a credible therapeutic category. A system that combines hierarchical sensing, edge inference, and safe adaptive stimulation could create a clinically meaningful improvement in chronic wound outcomes while building a long-term platform for bioelectric sensing and living computation.
