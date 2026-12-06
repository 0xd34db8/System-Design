# SOLID Design Principle:

### S = Single Responsibility Principle:

one class should have exactly one responsibility _(no matter how many methods it has, they all should do only one task)_

---

### O = Open/Close Principle:

A class should be open for extension but closed for modification

| You can write:                            | You can't:              |
| :---------------------------------------- | :---------------------- |
| New features<br>New variants<br>New rules | touch the original code |

`=>` achieved through:

- Interfaces / abstract classes
- polymorphism
- Dependency Inversion
- Strategy Pattern.

**Violation of OCP:**

```cpp
class DiscountCalculator {
public:
    double calculate(string type, double price) {
        if (type == "STUDENT") return price * 0.8;
        if (type == "SENIOR") return price * 0.7;
        return price;
    }
};
```

`=>` If you want to add a new discount `=>` you modify this class
`=>` OCP violated

**Following OCP:**

```cpp
class Discount {
public:
    virtual double apply(double price) = 0;

class StuDiscount : public Discount {
public:
    double apply(double price) override {
        return price * 0.8;
    }
};

class SeniorDiscount : public Discount {
public:
    double apply(double price) override {
        return price * 0.7;
    }
};

class DiscountCalculator {
public:
    double calculate(Discount& discount, double price) {
        return discount.apply(price);
    }
};
```

`=>` to add a new discount `=>` Just create a new class
`=>` OCP followed

---

### Liskov Substitution Principle (LSP):

If class B inherits from A, then you should be able to replace A with B without breaking anything.

**Violation of LSP:**

```cpp
// 1. Interface
class Bird {
public:
    virtual void fly() {}
};

class Penguin : public Bird {
public:
    void fly() override {
        throw runtime_error("I can't fly");
    }
}; // => You can't replace Base with Child
```

**Following of LSP:**

```cpp
// 2. Interface
class Bird {};

class FlyingBird : public Bird {
public:
    virtual void fly() = 0;
};

class Sparrow : public FlyingBird {
public:
    void fly() override {}
};

class Penguin : public Bird {};
```

**Rules to remember:**

- a subclass must NOT require more than the base class,
- should never narrow-down the base class, but extend it

---

### Interface Segregation Principle (ISP):

Clients shouldn't be forced to depend on methods they don't use.
`=>` don't make god interface `=>` make small, specific interfaces
If a class only needs 2 methods, it shouldn't be forced to implement 10.

**Violation of ISP:**

```cpp
class Machine {
public:
    virtual void print() = 0;
    virtual void scan() = 0;
    virtual void fax() = 0;

class Printer : public Machine {
public:
    void print() override {}
    void scan() override {} // -> meaningless
    void fax() override {}  // -> meaningless
```

**ISP:**

```cpp
class Printer {
public:
    virtual void print() = 0;
};

class Scanner {
public:
    virtual void scan() = 0;
};

class Fax {
public:
    virtual void fax() = 0;
};

class SimplePrinter : public Printer {
public:
    void print() override {}
};
```

- ISP reduces coupling
- Improves testability
- Makes changes safer

---

### (DIP) Dependency Inversion Principle:

High-level code shouldn't depend on low-level code. Both should depend on abstraction.
`=>` Your business logic shouldn't care **how** something is done, only **what** is done.

```cpp
class Database {
public:
    virtual void save() = 0; // Pure virtual abstract func.
};

// Low-level module
class MySQLdb : public Database {
public:
    void save() {
        ...
    }
};

// High-level module
class UserService {
    Database* db // -> depends on abstraction
public:
    UserService(Database* d) {
        db = d; // -> Injected dependency
    }
    void saveUser() {
        db->save();
    }
};

int main() {
    MySQLdb mysql;

    UserService service(&mysql); // can swap implementation easily
    service.saveUser();
}
```

`=>` DB is now pluggable
Business logic depends on abstraction

```text
High level -> Low-level             X
High level -> Interface <- Low-level ✓
```
