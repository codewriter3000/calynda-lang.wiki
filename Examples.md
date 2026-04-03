# Calynda Code Examples

A collection of practical Calynda code examples.

## Table of Contents

1. [Hello World](#hello-world)
2. [Fibonacci Sequence](#fibonacci-sequence)
3. [Factorial](#factorial)
4. [Array Operations](#array-operations)
5. [Closures](#closures)
6. [Higher-Order Functions](#higher-order-functions)
7. [Template Literals](#template-literals)
8. [Recursive Data Processing](#recursive-data-processing)

---

## Hello World

```cal
import io.stdlib;

start(string[] args) -> {
    stdlib.print("Hello, World!");
    return 0;
};
```

---

## Fibonacci Sequence

### Recursive Fibonacci

```cal
import io.stdlib;

start(string[] args) -> {
    var fib = (int32 n) -> 
        (n <= 1) ? n : fib(n - 1) + fib(n - 2);
    
    var result = fib(10);
    stdlib.print(`fib(10) = ${result}`);
    
    return 0;
};
```

**Output**: `fib(10) = 55`

---

## Factorial

### Recursive Factorial

```cal
import io.stdlib;

start(string[] args) -> {
    var factorial = (int32 n) -> 
        (n <= 1) ? 1 : n * factorial(n - 1);
    
    var result = factorial(5);
    stdlib.print(`5! = ${result}`);
    
    return 0;
};
```

**Output**: `5! = 120`

---

## Array Operations

### Array Sum

```cal
import io.stdlib;

start(string[] args) -> {
    var numbers = [10, 20, 30, 40, 50];
    
    var sum = (int32[] arr, int32 index, int32 acc) -> 
        (index < 0) 
            ? acc 
            : sum(arr, index - 1, acc + arr[index]);
    
    var total = sum(numbers, 4, 0);
    stdlib.print(`Sum: ${total}`);
    
    return 0;
};
```

**Output**: `Sum: 150`

### Array Maximum

```cal
import io.stdlib;

start(string[] args) -> {
    var numbers = [45, 23, 78, 12, 90, 34];
    
    var max = (int32[] arr, int32 index, int32 current_max) ->
        (index < 0)
            ? current_max
            : max(arr, index - 1, (arr[index] > current_max) ? arr[index] : current_max);
    
    var result = max(numbers, 5, numbers[0]);
    stdlib.print(`Maximum: ${result}`);
    
    return 0;
};
```

**Output**: `Maximum: 90`

---

## Closures

### Counter Closure

```cal
import io.stdlib;

start(string[] args) -> {
    var makeCounter = () -> {
        var count = 0;
        var increment = () -> {
            count = count + 1;
            return count;
        };
        return increment;
    };
    
    var counter = makeCounter();
    var c1 = counter();
    var c2 = counter();
    var c3 = counter();
    
    stdlib.print(`Count: ${c1}, ${c2}, ${c3}`);
    
    return 0;
};
```

**Output**: `Count: 1, 2, 3`

### Multiplier Factory

```cal
import io.stdlib;

start(string[] args) -> {
    var makeMultiplier = (int32 factor) -> 
        (int32 x) -> x * factor;
    
    var times2 = makeMultiplier(2);
    var times10 = makeMultiplier(10);
    
    stdlib.print(`5 * 2 = ${times2(5)}`);
    stdlib.print(`5 * 10 = ${times10(5)}`);
    
    return 0;
};
```

**Output**:
```
5 * 2 = 10
5 * 10 = 50
```

---

## Higher-Order Functions

### Map (Transform Array)

```cal
import io.stdlib;

start(string[] args) -> {
    var map = (int32[] arr, var fn, int32 index) -> {
        var result = [0, 0, 0, 0, 0];
        var mapHelper = (int32 i) -> {
            if (i < 0) {
                return result;
            };
            result[i] = fn(arr[i]);
            return mapHelper(i - 1);
        };
        return mapHelper(index);
    };
    
    var numbers = [1, 2, 3, 4, 5];
    var double = (int32 x) -> x * 2;
    
    var doubled = map(numbers, double, 4);
    
    stdlib.print(`Original: ${numbers[0]}, ${numbers[1]}, ${numbers[2]}, ${numbers[3]}, ${numbers[4]}`);
    stdlib.print(`Doubled: ${doubled[0]}, ${doubled[1]}, ${doubled[2]}, ${doubled[3]}, ${doubled[4]}`);
    
    return 0;
};
```

### Filter (Not Yet Possible)

**Note**: Without library-based control flow, complex iteration patterns are limited in v0.1.0.

---

## Template Literals

### Multi-Line Messages

```cal
import io.stdlib;

start(string[] args) -> {
    var name = "Alice";
    var age = 30;
    var city = "New York";
    
    var profile = `Name: ${name}
Age: ${age}
City: ${city}`;
    
    stdlib.print(profile);
    
    return 0;
};
```

**Output**:
```
Name: Alice
Age: 30
City: New York
```

### Nested Template Expressions

```cal
import io.stdlib;

start(string[] args) -> {
    var a = 5;
    var b = 3;
    
    var message = `${a} + ${b} = ${a + b}, ${a} * ${b} = ${a * b}`;
    stdlib.print(message);
    
    return 0;
};
```

**Output**: `5 + 3 = 8, 5 * 3 = 15`

---

## Recursive Data Processing

### String Reversal (Conceptual)

```cal
import io.stdlib;

start(string[] args) -> {
    // Note: String reversal requires library support
    // This example shows the pattern
    
    var reverseArray = (int32[] arr, int32 left, int32 right) -> {
        if (left >= right) {
            return arr;
        };
        var temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        return reverseArray(arr, left + 1, right - 1);
    };
    
    var numbers = [1, 2, 3, 4, 5];
    var reversed = reverseArray(numbers, 0, 4);
    
    stdlib.print(`Reversed: ${reversed[0]}, ${reversed[1]}, ${reversed[2]}, ${reversed[3]}, ${reversed[4]}`);
    
    return 0;
};
```

**Output**: `Reversed: 5, 4, 3, 2, 1`

---

## Next Steps

- **[Language Guide](Language-Guide.md)** — Learn more about Calynda
- **[Standard Library](Standard-Library.md)** — Explore library functions
- **[Advanced Features](Advanced-Features.md)** — Deep dives

---

*Last updated: April 2026 (v0.1.0)*