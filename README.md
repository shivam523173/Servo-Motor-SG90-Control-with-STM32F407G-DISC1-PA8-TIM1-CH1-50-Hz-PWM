# SG90 Servo Control with STM32F407G-DISC1 (PA8 • TIM1 CH1 • 50 Hz PWM)

Control a micro servo (SG90) using TIM1 CH1 PWM on **PA8**. Timer clock is set to **1 MHz**, ARR to **20000** (20 ms), producing a **50 Hz** signal. Pulse width is mapped **0.5–2.5 ms** to angles **0°–180°**. Includes a sweep demo.

## 🔌 Hardware Connections
- Servo **Signal (orange)** → **PA8**
- Servo **VCC (red)** → **+5 V external**
- Servo **GND (brown/black)** → **GND**
- **Common ground** between STM32 and the 5 V supply is mandatory.

## 🛠 STM32CubeIDE Setup
1. Create a project for **STM32F407G-DISC1**.
2. In Pinout, set **PA8 → TIM1 CH1**.
3. **TIM1 Config**: PWM Gen CH1, Prescaler **84-1**, Period **20000-1**, Pulse **1500**.
4. Generate code, build, and flash.

## ▶️ Run
- The servo sweeps from **0°→180°→0°** in steps.
- Adjust `Servo_SetAngle()` duty to position to a specific angle.

## ⚠️ Notes
- Do **not** power the servo from 3.3 V.
- Use a **5 V ≥ 1 A** supply for reliable movement.
- Always share **GND** between the STM32 and servo supply.
- If jitter occurs, check supply capacity and wiring.

## 🧪 Observation
| Command | Expected |
|--------|----------|
| 0°     | Horn at one end |
| 90°    | Center |
| 180°   | Opposite end |
| Sweep  | Smooth motion |

## License
MIT — educational use.
