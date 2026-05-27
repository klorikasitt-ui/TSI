# TSI
# Transistor Saturation Integrity (TSI) - Engineering Documentation

## 1. Introduction
TSI (Transistor Saturation Integrity) is a performance metric designed to quantify the difference between an "ideal switch" and the "actual operating state" of semiconductor components (BJT, MOSFET, IGBT) in power electronics and switching circuits. It serves as a critical diagnostic tool to determine whether a transistor is operating in the saturation region or incorrectly in the linear (active) region.

## 2. Methodology and Formula
The TSI metric calculates transistor efficiency not only by evaluating voltage drop but also by incorporating the effect of operating temperature on conduction losses:

$$TSI = \frac{V_{CE(sat\_theoretical)}}{V_{CE(measured)}} \times \eta_{thermal}$$

### Parameters
* **$V_{CE(sat\_theoretical)}$**: The ideal saturation voltage at nominal load current as specified in the component's datasheet. This value represents the reference point where the component functions as a perfect switch.
* **$V_{CE(measured)}$**: The actual voltage drop measured under real operating load. Deviations from the ideal value indicate increased internal resistance ($R_{DS(on)}$ or $V_{CE(sat)}$).
* **$\eta_{thermal}$ (Thermal Efficiency Coefficient)**: A coefficient that normalizes losses proportional to transistor temperature ($0 < \eta \le 1$). As the device heats up, internal resistance increases, leading to performance degradation. $\eta_{thermal} = 1$ represents cold (ideal) operation, while $\eta_{thermal} < 1$ indicates operation under thermal load.

## 3. Performance Evaluation Scale
Interpreting the TSI score allows for rapid diagnosis of errors in system design:

| TSI Score | Analysis | Engineering Interpretation |
| :--- | :--- | :--- |
| **0.9 - 1.0** | Ideal | Transistor fully saturated, losses minimized. |
| **0.6 - 0.8** | Acceptable | Drive current (Base/Gate) is sufficient, but thermal management can be improved. |
| **0.3 - 0.5** | Warning | Critical region. Transistor is not fully saturated, resulting in efficiency losses. |
| **< 0.3** | Faulty | "Expensive Resistor" state. Transistor is operating in the linear region, posing a severe risk. |

## 4. Why Use TSI?
* **Real-Time Health Monitoring:** When combined with temperature data, you can monitor the device's lifespan and the adequacy of the cooling system.
* **Early Diagnosis:** Detect shifts into the "resistive region" to protect the system before the transistor fails or undergoes thermal runaway.
* **Efficiency Optimization:** Validate that the gate/base drive voltage ($V_{GS}$ or $V_{BE}$) is at the optimal level for full saturation.

## 5. Implementation Tips
1. **Dynamic Measurement:** Always perform measurements after the system reaches a steady state.
2. **Temperature Sensing:** Use an NTC sensor to measure the case temperature of the transistor to refine the $\eta_{thermal}$ value.
3. **Linear Region Warning:** If the TSI score drops below 0.3, check the gate/base voltage; the transistor is likely not being driven "hard" enough for full switching.

---
*This documentation provides a reference framework for transistor performance monitoring processes.*
