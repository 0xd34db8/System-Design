Abstraction `hides unnecessary details` from the client and exposes only what is essential to use an object's functionality.

- **Real-world analogies:** Driving a car
  - **What you do:** Insert key, press pedals, turn steering wheel
  - **What you don't need to know:**
    - How the fuel-injection system works,
    - How the transmission synchronizes gears,
    - How the engine control unit computes ignition timing.
  - **Abstraction:** The car provides a simple interface (`'start'`, `'accelerate'`, `'brake'`) & Hides all mechanical complexity under the hood.

- **Language level Abstraction:**
  - **Control structures as Abstraction:**
    - Keywords like `if`, `for`, `while` let you express complex branching & loops.
    - The compiler high-level constructs to assembly or machine code behind the scenes.

- **Code based Abstraction:** Abstract classes & Interfaces

```cpp
class Car { // -> Abstract classes

public:
    // Pure virtual methods (-> Interfaces)
    virtual void startEngine() = 0;
    virtual void shiftGear(int newGear) = 0;
    virtual void accelerate() = 0;
    virtual void brake() = 0;

    virtual ~Car() {} // -> virtual destructor
};
```

`=>` Inheriting & Extending this class: (concrete class)

```cpp
class SportsCar : public Car {
public:
    // Extending the class
    string brand;
    string model;
    bool isEngineOn;
    int currentSpeed;
    int currentGear = 0;

    SportsCar(string b, string m) { // -> function to 'take' in values
        this->brand = b;
        this->model = m; // -> mapping taken values to extended class
        isEngineOn = false;
        currentSpeed = 0;
        currentGear = 0; // -> defining default values
    }

    // Implementing the interface
    void startEngine() {
        isEngineOn = true;
        cout << brand << "," << model << "Engine is On" << endl;
    }

    void shiftGear(int gear) {
        if (!isEngineOn) {
            cout << "Engine is off! Can't shift gear." << endl;
            return;
        }
        currentGear = gear;
        cout << "Shifted to gear" << currentGear << endl;
    }

    void accelerate() {
        if (!isEngineOn) {
            cout << "Engine is off!" << endl;
        }
        currentSpeed = += 20
        cout << "Accelerated to << currentSpeed << "km/h" << endl;
    }
```

**Using the interface:**

```cpp
int main() {
    Car* c = new SportsCar("Ford", "Model 4")

    c->startEngine();
    c->shiftGear(1);

    delete c;

    return 0;
}
```

The abstract class "Car" declares **what** operations must exist, but not **How** they work.
Clients use `Car*` pointers with inherited classes to use the operations, without needing concrete details (Implementation).

- **Benefits of Abstraction:**
  - Simplified Interface
  - Ease of maintenance
  - Code Reuse: multiple concrete classes can use the same abstract class.
  - Reduced complexity.

---
