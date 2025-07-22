# Debounce Logic and Implementation

## Overview

`dBounce` is a non-blocking Arduino library designed to handle noisy mechanical switches and rotary encoders. It uses a digital filtering method based on shift registers to detect clean transitions between pressed and released states — even under extreme signal noise.

This method avoids traditional blocking approaches (like `delay()`) and is suitable for applications requiring responsive, concurrent input handling.

---

## Why Traditional Debouncing Falls Short

Most simple debounce implementations rely on either:
- `delay()` after detecting a state change (blocking)
- Single reads with timing gates (can miss glitches)

These approaches:
- **Block the main loop**, making them unsuitable for multitasking
- **Fail under extreme bounce** (especially rotary encoders or old switches)

---

## The dBounce Strategy

Instead of waiting or averaging, `dBounce`:
- Continuously samples each input pin at a configurable interval (e.g. every 50µs)
- Stores the last **16 readings** in a shift register (`uint16_t`)
- Matches patterns to determine if a **stable state** has been reached

---

## Bit Pattern Logic

For each button:
- A `uint16_t` holds the current sampled state history
- Another holds the last known stable pattern

### Example: Button Release

A button is considered **released** if the last 5 bits are 1s:

```
History register:  0bXXXXXXXXXXXX11111
Mask applied:      0b1100000000011111
Match → Released
```

### Example: Button Press

A press is detected when the upper 2 bits are 0s:

```
History register:  0b1100000000000000
Mask applied:      0b1100000000011111
Match → Pressed
```

### Debounced States

- `0`: Pressed (debounced)
- `1`: Released (debounced)
- `2`: Pressed (still bouncing)
- `3`: Released (still bouncing)


---

## 🔄 Continuous Bounce Handling (What Sets It Apart)

Many debounce strategies simply wait for a fixed delay after detecting a change. But if the signal **bounces again within that delay**, they either ignore it or restart the timer — possibly **missing or misclassifying** input events.

`dBounce` handles this differently:

- It **monitors every sampled transition** in a 16-bit history buffer.
- A press or release is only recognized after a **pattern of stable readings** is confirmed.
- **Intermediate bounces are recorded**, and if the signal doesn't settle, the state remains in **"debouncing"** mode.
- This means **no valid state is returned** until the contact becomes reliably stable.

### ➕ Benefit
- Avoids false transitions
- Handles extremely noisy or worn switches
- No missed events due to overly optimistic timeouts

### 🔁 Example

Imagine a button is bouncing like this:

```
Time →    | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
Readings → [unstable] → [stable 0 detected after enough 0s]
```

Your logic will:
- Accumulate these bits in the history register
- Not classify the press until the lower 5 bits match the defined **press pattern**
- If further bouncing occurs, it resets and **waits again**
---

## Non-Blocking by Design

The polling mechanism uses `micros()` to determine when the next read should occur.  
No blocking calls (`delay()`), timers, or interrupts are used.  
This ensures:
- Smooth performance in main loop
- Immediate reaction to other inputs or tasks
- Scalable to multiple buttons or encoders

---

## Rotary Encoder Handling

The `dBounce` library supports rotary encoders with detents by monitoring two channels: `CLK` (clock) and `DT` (data). A rotation is detected on the falling edge of `CLK`, and the direction is inferred from the state of `DT` at that moment.

### Timing Diagram (detent-to-detent)

```
CLK: ──────┐     ┌─────┐     ┌─────┐
           └─────┘     └─────┘     └───── Falling edge (detect transition)

DT:   ─────┐ ┌─────┐ ┌─────┐ ┌─────┐
           └─┘     └─┘     └─┘     └─┘
```

On each falling edge of `CLK`, the current state of `DT` is evaluated:

- If `DT` is **high** → Clockwise
- If `DT` is **low** → Counter-clockwise

This method assumes the encoder outputs a full pulse per detent.

### Implementation Notes

To prevent repeated detection from a single transition:
- `dBounce.getBtnState()` is used to check `CLK` state
- An auxiliary state variable (like `buttons[Enc1_CLK]`) records previous stable value
- After detecting a valid transition, the state is manually reset

---

## Long vs Short Press Detection

The `dBounce` class includes a simple timing utility:

```cpp
void setTimer(uint8_t slot);
uint32_t getTimer(uint8_t slot);
```

Use it like this:
- Call `setTimer(n)` when a button is pressed
- Call `getTimer(n)` on release to measure the duration (in µs)

Example:

```cpp
if (Debounce.getTimer(0) > 1000000) {
  Serial.println("Long press");
} else {
  Serial.println("Short press");
}
```

---

## Visualized Bit Patterns

The core of the `dBounce` system is a **16-bit shift register** that stores the history of sampled readings for each input.

### Noisy Button Press

```
1 1 0 1 0 1 0 0 0 0 0 0 0 0 0 0
Register: 0b1101010000000000 → Debouncing
```

### Stable Button Press

```
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
Register: 0b0000000000000000 → Pressed (debounced)
```

### Stable Button Release

```
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
Register: 0b1111111111111111 → Released (debounced)
```

---

## Class Structure and API Summary

```cpp
class dBounce {
public:
  dBounce(uint8_t buttons[], int count);
  void update();
  uint8_t getBtnState(uint8_t index);
  void setPollTime(uint16_t micros);
  void setTimer(uint8_t slot);
  uint32_t getTimer(uint8_t slot);
};
```

| Method             | Description |
|--------------------|-------------|
| `update()`         | Polls all buttons and updates history |
| `getBtnState(n)`   | Returns button `n` state (0–3) |
| `setPollTime(us)`  | Sets polling interval in microseconds |
| `setTimer(n)`      | Starts timer at slot `n` |
| `getTimer(n)`      | Returns time (in µs) since `setTimer(n)` |

---

## Common Use Cases

### Pushbutton

```cpp
if (debouncer.getBtnState(0) == 0) {
  Serial.println("Pressed");
}
```

### Rotary Encoder

```cpp
if (debouncer.getBtnState(CLK) == 0 && previousCLK != 0) {
  if (debouncer.getBtnState(DT) == 0) {
    // Counter-clockwise
  } else {
    // Clockwise
  }
}
```