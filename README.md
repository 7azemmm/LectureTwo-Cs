# C++ Programming Basics - Lecture 2

## Basic Program Structure
```cpp
#include <iostream> // standard library for input and output
using namespace std;
// using namespace std
// allows us to use standard library functions without 'std::'

int main(){
    cout << "Hello, World!" << endl;
    return 0; // indicates program ended successfully
}
```

**Important Notes:**
- `main()` function is the entry point - all code must be inside the curly braces `{}`
- Code outside `main()` will not work
- `return 0;` means the program ended successfully

---

**Types of Comments:**
- **Single line comment**: Use `//` - everything after `//` on that line is a comment
- **Multiple line comment**: Use `/* */` - everything between `/*` and `*/` is a comment

**Important:**
- Comments are NOT executed in the code
- Comments are for explaining code to humans
- Use comments to document your code to be easier to understand

---

## Output with `cout`

### Basic Syntax:
```cpp
cout << "text" << endl;
```

**Rules:**
- `cout` is for printing to console
- Use `<<` symbol after `cout`
- `endl` creates a new line (it's `endl` not `end1` or `endI`)
- Put text inside double quotes `" "`
- End the line with semicolon `;`

### Examples:
```cpp
#include <iostream>
using namespace std;

int main(){
    cout << "Hello, World!" << endl;
    return 0;
}
```

### Multiple Outputs:
```cpp
cout << "Hello" << " " << "World" << endl;
```

---

## Math Operations in `cout`

You can do math directly inside `cout`:
```cpp
#include <iostream>
using namespace std;

int main(){
    cout << "The sum of 2 and 3 is: " << 2 + 3 << endl; 
    // prints: The sum of 2 and 3 is: 5
    
    cout << "The product of 4 and 5 is: " << 4 * 5 << endl; 
    // prints: The product of 4 and 5 is: 20
    
    return 0;
}
```

### Complex Operations (use parentheses):
```cpp
#include <iostream>
using namespace std;

int main(){
    cout << "The result of (2 + 3) * 4 is: " << (2 + 3) * 4 << endl; 
    // prints: The result of (2 + 3) * 4 is: 20
    
    return 0;
}
```

### Important Rule:
- Anything inside double quotes `" "` is text
- Numbers inside quotes = text (not for calculation)
- Numbers outside quotes = for calculation
```cpp
#include <iostream>
using namespace std;

int main(){
    cout << "2 + 3 = " << 2 + 3 << endl; // prints: 2 + 3 = 5
    cout << "The year is " << 2024 << endl;
    // prints: The year is 2024
    
    return 0;
}
```

---

## Math Operation Order (Left to Right)

1. Operations inside parentheses `()`
2. Multiply `*` or Divide `/`
3. Add `+` or Subtract `-`

---

## Data Types

You must specify the type of data a variable will hold.

| Data Type | Used For | Example |
|-----------|----------|---------|
| `int` | Whole numbers | `1`, `2`, `3` |
| `char` | Single character (single quotes) | `'a'`, `'b'`, `'c'` |
| `bool` | True or False | `true`, `false` |
| `float` | Decimal numbers | `3.14`, `2.5` |
| `double` | Double precision decimals | `3.14159265359` |
| `string` | full Text (double quotes) | `"Hello"`, `"World"` |

---

## Variables

**Variables = containers that hold data**

### Steps to Create a Variable:

1. Choose the data type
2. Choose a variable name
3. Assign a value using `=`
4. End with `;`

**Syntax:**
```cpp
dataType variableName = value;
```

### Valid Examples:
```cpp
int age = 25;
char grade = 'A';
bool isStudent = true;
float gpa = 3.5;
string name = "Hazem";
```

### Invalid Examples:
```cpp
int int = 6;              // wrong: 'int' is reserved word
char 1grade = 'A';        // wrong: name starts with number
bool is Student = true;   // wrong: space in name
int age 25;               // wrong: missing '='
true = bool isStudent;    // wrong: wrong order
```

---

## Variable Naming Rules

✅ **Allowed:**
- Start with letter or underscore `_`
- Can contain letters, numbers but not in the begining , underscores
- Examples: `age`, `student_name`, `_count`

❌ **Not Allowed:**
- Cannot use reserved words (`int`, `char`, `return`, etc.)
- Cannot have spaces
- Cannot have special characters (except `_`)
- Cannot start with a number

---

## Signed vs Unsigned Variables

- **Signed**: Can hold positive and negative values
- **Unsigned**: Can hold only positive values
```cpp
signed int temperature = -10;   // can be negative
unsigned int age = 25;          // only positive
```

---

## Type Combinations (More Memory Space)
```cpp
short int smallNumber = 10;
long int bigNumber = 1000000;
double preciseNumber = 3.14159265359;
long double veryPreciseNumber = 3.14159265358979323846;
```

---

## Printing Variables

Print variable names **without quotes**:
```cpp
#include <iostream>
using namespace std;

int main(){
    int age = 25;
    char grade = 'A';
    bool isStudent = true;
    float gpa = 3.5;
    string name = "Hazem";

    cout << "Name: " << name << endl;          // prints: Name: Hazem
    cout << "Age: " << age << endl;            // prints: Age: 25
    cout << "Grade: " << grade << endl;        // prints: Grade: A
    cout << "Is Student: " << isStudent << endl; // prints: Is Student: 1 (true = 1)
    cout << "GPA: " << gpa << endl;            // prints: GPA: 3.5

    return 0;
}
```

---

## Input with `cin`

### Getting Data from User:

**Syntax:**
```cpp
cin >> variableName;
```

**Rules:**
- Use `>>` symbol after `cin`
- Must create variable first before using `cin`
- Variable will store the value user enters

### Example:
```cpp
#include <iostream>
using namespace std;

int main(){
    // declare variables
    string name;
    int age;
    
    // get user input
    cout << "Enter your name: ";
    cin >> name;
    
    cout << "Enter your age: ";
    cin >> age;

    // print user input
    cout << "Name: " << name << endl;
    cout << "Age: " << age << endl;

    return 0;
}
```

---

## Math Functions Library

For advanced math functions, include `<cmath>` library:
```cpp
#include <iostream>
#include <cmath> // library for math functions
using namespace std;

int main(){
    double number, squareRoot, power;
    
    cout << "Enter a number: ";
    cin >> number;

    squareRoot = sqrt(number);    // square root function
    power = pow(number, 2);       // power function (number^2)

    cout << "Square Root: " << squareRoot << endl;
    cout << "Power (squared): " << power << endl;

    return 0;
}
```

**Common Math Functions:**
- `sqrt()` - square root
- `pow(base, exponent)` - power
- `sin()`, `cos()`, `tan()` - trigonometric functions

---

## Summary

- Use `cout <<` for output
- Use `cin >>` for input
- Anything inside double quotes " " is text
- Always declare variables with correct type
- Follow naming rules for variables
- Use quotes `" "` for text, no quotes for variables/numbers
- Include `<cmath>` for advanced math functions
