# Engine Control Module

## Overview
The **Engine Control Module** is designed to manage engine speed by controlling gradual acceleration and deceleration within predefined safety limits. This foundational module supports engine state management and provides a clean API for integration with automotive systems.

---

## Features
- **Engine States:**  
  Supports `ENGINE_OFF` and `ENGINE_ON` states to track and control engine power status.

- **Speed Limits:**  
  Defines minimum (`ENGINE_SPEED_MIN_RPM = 0 RPM`) and maximum (`ENGINE_SPEED_MAX_RPM = 5100 RPM`) allowable engine speeds.

- **Speed Request Validation:**  
  Clamps requested engine speeds within allowed ranges to prevent unsafe operation.

- **Smooth Speed Transition:**  
  Implements gradual ramp-up and ramp-down of engine speed using a fixed increment (`SPEED_INCREMENT_STEP = 75 RPM`) to avoid abrupt changes.

- **MISRA-Compliant API:**  
  Provides documented functions for initialization, speed setting, status retrieval, and periodic updates.

---

## Module Architecture

### Header File: `EngineControl.h`
Defines macros, types, and function prototypes:
- **Macros:** Speed limits, engine states.
- **Type:** `EngineState` enum as `uint8_t`.
- **Functions:**
  - `EngineControl_Init()`
  - `EngineControl_SetSpeed(uint16_t speed)`
  - `EngineControl_GetSpeed()`
  - `EngineControl_GetState()`
  - `EngineControl_Update()`

### Source File: `EngineControl.c`
Implements:
- Internal static variables for engine state and speeds.
- Initialization to set engine off and speed to minimum.
- Validation logic for requested speed.
- Gradual engine speed control logic, changing speed incrementally toward target in periodic updates.

## Configuration Parameters

| Parameter                  | Description                          | Default Value |
|----------------------------|------------------------------------|---------------|
| `ENGINE_SPEED_MIN_RPM`      | Minimum engine speed (RPM)          | 0             |
| `ENGINE_SPEED_MAX_RPM`      | Maximum engine speed (RPM)          | 5100          |
| `SPEED_INCREMENT_STEP`      | Increment for speed ramp-up/down    | 75            |

---

## Future Enhancements
- Integrate real-time sensor input and CAN bus communication.
- Add fault detection and engine protection mechanisms.
- Implement additional engine states and modes.
- Refine ramp-up/down slope for adaptive control.

---

## Coding Guidelines
- Code is compliant with MISRA C standards for automotive safety.
- Fixed-width integer types used for portability and clarity.
- No dynamic memory or pointer arithmetic; all variables are statically scoped.
- Defensive programming with input validation and default safe states.

---

## References
- [MISRA C:2012 Guidelines](https://www.misra.org.uk/)
- [Semantic Versioning Specification](https://semver.org/)
- GitHub Wiki Home
