Encapsulation = The bundling of an object's data (its state) & the methods that operate on that data in a single unit and the controlling of access to its inner workings.

- **2 Facets of Encapsulation:**
  - **a) Logical grouping:** Data (fields) & behaviours (methods) that belong together, live together (In the same capsule (class))
  - **b) Data Security:** Restricts direct access to sensitive fields to prevent invalid or unsafe operations.
    - **eg:** You can **read** a car's odometer, but can't set it to a value.

- **Access modifiers: (C++)**
  - **Public:** Members are accessible Everywhere
  - **Private:** Members accessible only within the class itself
  - **Protected:** Accessible in the class and its subclasses (for inheritance scenarios)

- **Getters & Setters:**
  - **Purpose:** Allow controlled mutation with checks, rather than exposing fields blindly.
  - **Getter:** reads the value of a private data member
  - **Setter:** updates the value of a private member
  - **Why use them:**
    1. **Encapsulation:** Keep class data private & control access
    2. **Validation:** Can add checks before setting a value.

```cpp
class Student {
private:
    // default -> data defined in private
    string name;
    int age;

public:
    // defining details in public
    void setName(const string &newName) {
        name = newName;
    }

    // name = whatever value that setter got
    string getName() const {
        return name;
    }

    void setAge(int newAge) {
        if (newAge > 0 && newAge < 150) {
            age = newAge;
        } else {
            cout << "invalid age!" << endl;
        }
    }

    int getAge() const {
        return age;
    }
};

int main() {
    Student s;
    s.setName("Garfield"); // -> Passing our value to a private member
    s.setAge(20);

    // Using the passed value
    cout << "Name: " << s.getName() << endl;
    cout << "Age: " << s.getAge() << endl;

    return 0;
}
```

**Output:**

```text
Name: Garfield
```

- **Benefits of Encapsulation:**
  - **Robustness:** Prevents accidental or malicious misuse of internal state.
  - **Maintainability:** Internal changes (eg. adding new constraints) do not ripple into client code.
  - **Clear Contracts:** Clients interacts only via well-defined methods (Public API)
  - **Modularity:** Code is organized into self-contained units, easing testing & reuse.
