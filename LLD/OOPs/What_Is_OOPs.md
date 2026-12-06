# Why did we reach OOPs:

## Early languages

- **Machine Language (Binary):**
  - Direct CPU instructions in 0s & 1s
  - **Drawbacks:**
    - Extremely Error-Prone: One-bit flip breaks the program
    - Tedious to Write & maintain
    - No abstraction, every detail is manual
- **Assembly Language:**
  - Introduced mnemonics (eg. `MOV A, 61h`) instead of raw bits.
  - **Drawbacks:**
    - Still hardware tied: code changes if CPU architecture changes
    - Scalability: limited to small systems

### Procedural Programming: (Structured)

- **Features Introduced:**
  - Functions for code reuse
  - Control Structures = `if-else`, `switch`, `for`/`while` loops
  - Blocks (for grouping statements)
- **Advantages:**
  - Improved Readability over assembly.
  - Modularized small to mid-size programs.
- **Limitations:**
  - **Poor real-world mapping:** Difficult to model complex entities (eg.: a ride-booking system's users, drivers, payment)
  - **Data security gaps:** no built-in access control. Everything is global.
  - **Reusability & Scalability:** Functions alone can't enforce consistent interfaces or safe extension.

### Object Oriented Programming:

- **Core Idea:** Model your application as **interacting objects**, mirroring real world
- Natural mapping of domain concepts (User, Car, Ride)
- Secure data encapsulation: control who can read or modify state.
- Code reuse: via inheritance & interfaces.
- Scalability: through loosely coupled modules.

---

### Real-world Entities in Code:

- **Object:** A real world "thing" with attributes & behaviours
- **Class:** Blueprint defining those attributes (fields) & behaviours (methods)
- **Instance:** Concrete object in memory, created via the class

---

## Parts of OOPs:

- Abstraction
- Encapsulation
- Inheritance
- Polymorphism
