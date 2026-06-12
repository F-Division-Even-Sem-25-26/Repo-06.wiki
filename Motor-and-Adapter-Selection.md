# Motor Sizing And Battery Sizing (MSBS)

## Motor and Adapter Selection

### DC Gear Motor Selection

A **12V DC Gear Motor** was selected for the bottle capping machine due to its ability to provide high torque at low speeds, making it suitable for bottle movement and cap tightening operations.

#### Specifications

| Parameter | Value |
|-----------|--------|
| Motor Type | DC Gear Motor |
| Rated Voltage | 12 V DC |
| Speed | 30 RPM |
| Torque | High Torque Output |
| Quantity | 2 |
| Application | Bottle Conveying and Cap Tightening |

#### Reasons for Selection

- Provides sufficient torque for capping operations.
- Operates at low speed for precise control.
- Energy-efficient and cost-effective.
- Easy to interface with ESP32 through relay modules.
- Compact size suitable for prototype development.
- Readily available and easy to replace.

---

### Adapter Selection

A **12V DC Adapter** was selected to supply power to the motors and control circuitry.

#### Specifications

| Parameter | Value |
|-----------|--------|
| Adapter Type | AC to DC Power Adapter |
| Input Voltage | 230 V AC |
| Output Voltage | 12 V DC |
| Current Rating | 2 A |
| Power Rating | 24 W |
| Efficiency | >85% |

#### Power Requirement Calculation

| Component | Voltage | Current |
|-----------|----------|----------|
| DC Gear Motor 1 | 12 V | 0.8 A |
| DC Gear Motor 2 | 12 V | 0.8 A |
| ESP32 | 5 V | 0.2 A |
| LCD & Sensors | 5 V | 0.2 A |
| **Total** | - | **2.0 A** |

Required Power:

\[
P = V \times I
\]

\[
P = 12 \times 2 = 24W
\]

Therefore, a **12V, 2A adapter** is sufficient to power the complete system safely and efficiently.

---

### Justification

- Provides stable power to all components.
- Meets the current requirements of the motors and controller.
- Prevents voltage fluctuations during operation.
- Improves system reliability and safety.
- Supports continuous operation without overheating.

The selected motor and adapter combination ensures reliable performance, efficient energy usage, and smooth operation of the Automatic Bottle Capping Machine.