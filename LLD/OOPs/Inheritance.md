### Inheritance:

**Real world eg.:**

- **Parent class:** `Car` (Generic)
  - **Common attributes:**
    - Brand
    - Model
    - isEngineOn
    - Current Speed
  - **Common behaviours:**
    - `startEngine()`
    - `stopEngine()`
    - `accelerate()`
    - `brake()`
- **Child class:** `Manual Car`
  - **Specific attributes:** Current Gear
  - **Specific behaviour:** `shiftGear()`
- **`Electric Car`**
  - **Specific attributes:** Battery Percentage
  - **Specific behaviours:** `chargeBattery()`

#### Access Specifiers

- **Public:** accessible from anywhere: Same class, derived class, Outside class
  - _(DEFAULT in `struct`)_
  - _(Used for APIs, Interfaces)_
- **Protected:** accessible from: inside the class, Derived class
  - _(Can't access from outside, used for inheritance-only internals)_
- **Private:** accessible from: Only inside the class
  - _(DEFAULT in `class`, Can't access from derived or outside)_
