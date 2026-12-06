# POLYMORPHISM

_(poly -> many, morphism -> forms)_ — One stimulus, different responses

## Types:

### Static polymorphism: compile-time

-> **Method overloading:** Same method name, different params

```cpp
class A {
public:
    int addNum(int a, int b) { // method 1
        return a+b;
    }

    // Params vary in number/Type
    int add(int a, int b, int c, double D) { // method 2
        return a+b+c+d; // -> return type can be same/different
    }
};
```

### 2) Dynamic Polymorphism: Runtime (dynamic binding)

-> **Method Overriding** = Child class replacing a parent method

- Same Method Signature
  - _(Method Signature = func name + no. of params + data type of params + order of params (the sequence that params appear in))_
- Same Method Name
- Same Params
- Same Return type
- Base Method Should be Virtual

```cpp
class Parent {
public:
    virtual void show() { // -> Base method -> Virtual
        cout << "Parent\n";
    }
};

class Child : public Parent {
public:
    void show() override {
        cout << "Child\n";
    }
};
```

#### Operator overloading:

Compile time (just a type of Method overloading, only for operators)
`+, -, *, /, ==, !=, <, >, <<, >>, [], (), ++, --`
Modifying the work that an operator does (for your own class)

```cpp
class A {
public:
    int x, int y;

    // constructor (initializer list) -> x=a, y=b
    A(int a, int b) : x(a), y(b) {}

    A operator+(const &A a) {
        return A(x + a.x, y + a.y); // x + a.x -> adds current object's x with a's x
    }
};
```

**Usage:**

```cpp
A obj1(1, 2), obj2(3, 4);
A obj3 = obj1 + obj2; // calls operator+ [obj1.operator+(obj2)] -> (x, y) & (a.x, a.y) -> (x+a.x, y+a.y)
```

`=> obj3.x = 4`
`obj3.y = 6`
