# Calynda Language Guide

A comprehensive guide to the Calynda programming language.

## Table of Contents

1. [Program Structure](#program-structure)
2. [Types](#types)
3. [Variables and Bindings](#variables-and-bindings)
4. [Functions and Lambdas](#functions-and-lambdas)
5. [Operators](#operators)
6. [Control Flow](#control-flow)
7. [Arrays](#arrays)
8. [Template Literals](#template-literals)
9. [Closures](#closures)
10. [Type Casting](#type-casting)
11. [Error Handling](#error-handling)

---

## Program Structure

Every Calynda program consists of:

```cal
package com.example.myapp;        // Optional package declaration

import io.stdlib;                  // Import declarations
import math.functions;

start(string[] args) -> {          // Required entry point
    // Your code here
    return 0;
};

// Global bindings
int32 globalVar = 42;
var add = (int32 a, int32 b) -> a + b;
```

### Package Declaration

```cal
package com.example.myapp;
```

- Optional
- Must be first if present
- Uses Java-style dot notation

### Import Declarations

```cal
import io.stdlib;
import math.functions;
```

- Import external modules
- Qualified names accessed via dot notation

### Entry Point: `start`

```cal
start(string[] args) -> {
    return 0;  // Exit code
};
```

- **Required** — every program must have exactly one `start` function
- Takes `string[] args` (command-line arguments, `args[0]` is first user argument)
- Returns `int32` (exit code: 0 = success, non-zero = error)

---

## Types

### Primitive Types

Calynda provides sized primitive types:

| Type | Description | Size |
|------|-------------|------|
| `int8` | Signed 8-bit integer | 1 byte |
| `int16` | Signed 16-bit integer | 2 bytes |
| `int32` | Signed 32-bit integer | 4 bytes |
| `int64` | Signed 64-bit integer | 8 bytes |
| `uint8` | Unsigned 8-bit integer | 1 byte |
| `uint16` | Unsigned 16-bit integer | 2 bytes |
| `uint32` | Unsigned 32-bit integer | 4 bytes |
| `uint64` | Unsigned 64-bit integer | 8 bytes |
| `float32` | 32-bit floating point | 4 bytes |
| `float64` | 64-bit floating point | 8 bytes |
| `bool` | Boolean (true/false) | 1 byte |
| `char` | Single character | 2 bytes |
| `string` | String of characters | Variable |

### Special Types

- **`void`** — For functions that don't return a value
- **`null`** — The null literal value

### Array Types

Arrays are declared with `[]` brackets:

```cal
int32[] numbers;           // Array of integers
string[] names;            // Array of strings
float64[][] matrix;        // 2D array (array of arrays)
```

### Type Inference with `var`

Use `var` to let the compiler infer types:

```cal
var x = 42;                // Inferred as int32
var name = "Alice";        // Inferred as string
var isActive = true;       // Inferred as bool
```

---

## Variables and Bindings

### Top-Level Bindings

```cal
int32 count = 0;
var add = (int32 a, int32 b) -> a + b;
```

### Local Bindings

```cal
start(string[] args) -> {
    var x = 10;
    int32 y = 20;
    var sum = x + y;
    return 0;
};
```

### Modifiers

#### `final` — Immutable Bindings

```cal
final int32 MAX_SIZE = 100;
MAX_SIZE = 200;  // ERROR: cannot assign to final binding
```

#### `public` and `private`

```cal
public int32 publicVar = 42;     // Accessible from other modules
private int32 privateVar = 10;   // Module-private
```

**Note**: Visibility modifiers only apply to top-level bindings, not local variables.

---

## Functions and Lambdas

### Lambda Syntax

**All functions in Calynda are lambdas.** There are no special function declarations.

#### Lambda with Expression Body

```cal
var add = (int32 a, int32 b) -> a + b;
```

#### Lambda with Block Body

```cal
var greet = (string name) -> {
    var message = `Hello, ${name}!`;
    stdlib.print(message);
    return message;
};
```

#### Zero-Parameter Lambdas

```cal
var getAnswer = () -> 42;
```

### Calling Functions

```cal
var result = add(5, 3);
var greeting = greet("Alice");
```

### Void Functions

Functions that don't return a value:

```cal
var printMessage = (string msg) -> {
    stdlib.print(msg);
    // Implicitly returns null
};
```

Or explicitly use `void`:

```cal
void printMessage = (string msg) -> {
    stdlib.print(msg);
    return;  // or just omit
};
```

### `exit` Statement

In void-typed lambdas, use `exit;` to return early:

```cal
var process = () -> {
    if (someCondition) {
        exit;  // Equivalent to return null;
    }
    // More processing...
};
```

### First-Class Functions

Lambdas can be stored, passed, and returned:

```cal
var operations = [
    (int32 x) -> x + 1,
    (int32 x) -> x * 2,
    (int32 x) -> x - 1
];

var applyOp = (int32 value, var op) -> op(value);

var result = applyOp(10, operations[0]);  // 11
```

---

## Operators

### Arithmetic Operators

```cal
var sum = a + b;        // Addition
var diff = a - b;       // Subtraction
var product = a * b;    // Multiplication
var quotient = a / b;   // Division
var remainder = a % b;  // Modulo
```

### Comparison Operators

```cal
a == b    // Equal
a != b    // Not equal
a < b     // Less than
a > b     // Greater than
a <= b    // Less than or equal
a >= b    // Greater than or equal
```

### Logical Operators

```cal
a && b    // Logical AND (short-circuit)
a || b    // Logical OR (short-circuit)
!a        // Logical NOT
```

### Bitwise Operators

```cal
a & b     // Bitwise AND
a | b     // Bitwise OR
a ^ b     // Bitwise XOR
~a        // Bitwise NOT
a ~& b    // Bitwise NAND
a ~^ b    // Bitwise XNOR
a << n    // Left shift
a >> n    // Right shift
```

### Assignment Operators

```cal
x = 10;       // Simple assignment
x += 5;       // x = x + 5
x -= 3;       // x = x - 3
x *= 2;       // x = x * 2
x /= 4;       // x = x / 4
x %= 3;       // x = x % 3
x &= 0xFF;    // x = x & 0xFF
x |= 0x01;    // x = x | 0x01
x ^= 0xAA;    // x = x ^ 0xAA
x <<= 2;      // x = x << 2
x >>= 1;      // x = x >> 1
```

### Ternary Operator

```cal
var max = (a > b) ? a : b;
var status = isActive ? "active" : "inactive";
```

### Unary Operators

```cal
-x        // Negation
+x        // Unary plus
!flag     // Logical NOT
~bits     // Bitwise NOT
```

### Operator Precedence (Highest to Lowest)

1. Postfix: `()` `[]` `.`
2. Unary: `!` `~` `-` `+`
3. Multiplicative: `*` `/` `%`
4. Additive: `+` `-`
5. Shift: `<<` `>>`
6. Relational: `<` `>` `<=` `>=`
7. Equality: `==` `!=`
8. Bitwise AND: `&`
9. Bitwise XNOR: `~^`
10. Bitwise XOR: `^`
11. Bitwise NAND: `~&`
12. Bitwise OR: `|`
13. Logical AND: `&&`
14. Logical OR: `||`
15. Ternary: `?` `:`
16. Assignment: `=` `+=` `-=` etc.

---

## Control Flow

Calynda has **no built-in control flow statements** (no `if`, `for`, `while`). Control flow is provided through **library functions** and **the ternary operator**.

### Conditional Logic with Ternary

```cal
var max = (a > b) ? a : b;

var message = (score >= 60) 
    ? "Pass" 
    : "Fail";
```

### Library-Based Control Flow

Control flow functions like `if`, `loop`, `forEach` are expected to be provided by libraries (not in 0.1.0):

```cal
// Future example (not yet implemented)
stdlib.if(condition, () -> {
    // then branch
}, () -> {
    // else branch
});
```

---

## Arrays

### Array Literals

```cal
var numbers = [1, 2, 3, 4, 5];
var names = ["Alice", "Bob", "Charlie"];
var empty = [];
```

### Array Indexing

```cal
var first = numbers[0];    // Access first element
numbers[1] = 10;           // Modify element
```

### Multi-Dimensional Arrays

```cal
var matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

var element = matrix[1][2];  // Access element at row 1, col 2 (value: 6)
```

### Typed Arrays

```cal
int32[] scores = [85, 92, 78, 95];
string[] names = ["Alice", "Bob"];
```

---

## Template Literals

Template literals use backticks and support interpolation:

```cal
var name = "Alice";
var age = 30;

var message = `Hello, ${name}! You are ${age} years old.`;
// Result: "Hello, Alice! You are 30 years old."
```

### Expression Interpolation

You can embed any expression:

```cal
var a = 5;
var b = 3;
var result = `${a} + ${b} = ${a + b}`;
// Result: "5 + 3 = 8"
```

### Auto-Calling Zero-Argument Functions

Zero-argument lambdas are automatically called in template interpolations:

```cal
var getGreeting = () -> "Hello";
var message = `${getGreeting} World!`;
// Result: "Hello World!"
```

**Note**: The lambda must have a non-void return type.

### Escape Sequences

```cal
var text = `Line 1\nLine 2`;     // Newline
var tabs = `Col1\tCol2`;          // Tab
var quote = `She said \"Hi\"`;   // Escaped quote
var backslash = `Path: C:\\app`; // Escaped backslash
var dollar = `Price: \$10`;      // Escaped dollar sign
```

---

## Closures

Lambdas automatically capture variables from their enclosing scope:

```cal
start(string[] args) -> {
    var multiplier = 10;
    
    var multiply = (int32 x) -> x * multiplier;
    
    var result = multiply(5);  // 50
    stdlib.print(`Result: ${result}`);
    
    return 0;
};
```

### Nested Closures

```cal
var makeCounter = () -> {
    var count = 0;
    
    var increment = () -> {
        count = count + 1;
        return count;
    };
    
    return increment;
};

var counter = makeCounter();
counter();  // 1
counter();  // 2
counter();  // 3
```

---

## Type Casting

### Explicit Casting

Use function-style casts:

```cal
var x = 42;
var y = float64(x);        // int32 -> float64

var pi = 3.14159;
var truncated = int32(pi); // float64 -> int32 (truncates to 3)
```

### Supported Casts

```cal
// Numeric conversions
int32(someFloat);
float64(someInt);
uint32(signedInt);

// String casts handled by runtime
```

---

## Error Handling

### Throwing Exceptions

Use the `throw` keyword:

```cal
var divide = (int32 a, int32 b) -> {
    if (b == 0) {
        throw "Division by zero";
    }
    return a / b;
};
```

### Try-Catch (Library Function)

While `throw` is a keyword, `tryCatch` is expected to be a library function (future):

```cal
// Future example
stdlib.tryCatch(
    () -> { divide(10, 0); },
    (var error) -> { stdlib.print(`Error: ${error}`); }
);
```

---

## Advanced Topics

### Member Access

Access members of imported modules:

```cal
import io.stdlib;

stdlib.print("Hello!");      // Call stdlib's print function
stdlib.readLine();           // Call stdlib's readLine function
```

### Qualified Names

```cal
package com.example.utils;

import com.example.math.functions;

start(string[] args) -> {
    functions.sqrt(16);
    return 0;
};
```

### Index and Member Stores

```cal
// Array index assignment
numbers[0] = 42;

// Member assignment (future feature)
object.field = value;
```

---

## Code Style Recommendations

### Naming Conventions

- **Variables and functions**: camelCase (`myVariable`, `calculateSum`)
- **Constants**: UPPER_SNAKE_CASE or camelCase (`MAX_SIZE`, `maxSize`)
- **Packages**: Lowercase with dots (`io.stdlib`, `com.example`)

### Formatting

```cal
// Consistent spacing
var add = (int32 a, int32 b) -> a + b;

// Block formatting
start(string[] args) -> {
    var message = "Hello";
    stdlib.print(message);
    return 0;
};

// Indent with 4 spaces
var nested = () -> {
    var inner = () -> {
        return 42;
    };
    return inner;
};
```

---

## Next Steps

- **[Standard Library](Standard-Library.md)** — Library functions reference
- **Examples** — More code examples
- **[Advanced Features](Advanced-Features.md)** — Deep dives into specific topics

---

*Last updated: April 2026 (v0.2.0)*