_Always code as if the person who ends up maintaining your code is a violent psychopath who knows where you live._

# General Standards

Coding standards are a set of guidelines, best practices, programming styles and conventions that developers adhere to when writing source code and documentation for a project.

## Purpose

- Readability - Minimize the time it takes for someone, including the author, to gain a sufficient understanding of the code.
- Maintainability - Stems from readability
- Avoidance of Errors - Highlight problems and make bugs stand-out [...] visible to everyone. [REF](https://www.joelonsoftware.com/2005/05/11/making-wrong-code-look-wrong/)

## Line Length

~80 characters

## Tabs v.s. Spaces
2 options:
- Tab equivalent to 4 spaces
- 4 spaces

## Naming Conventions

All code entities (variables, functions, classes, etc) should be named descriptively where possible. In the tradeoff between meaningfulness and shortness, give priority to meaningfulness.

- Constants and Enums - CAPITAL_SNAKE_CASE
- Variables - camelCase
- Public Methods - camelCase
- Private Methods - camelCase
- Structs - StudlyCaps

One character variable names should only be used in loops or as temporary variables.

## Comments

Good comments clarify intent.

- A FIXME comment is used to make a note that you intend to return and address. So you can grep/search for one word and see the complete list.
- Comments should be included to explain why a convention has not been applied, a novel solution or unique constraints
- Comments should not be long and overly complicated.
- Long conditionals should have an explanatory comment

# Include files (.h)

## Include guards:
* Each .h file must have include guards.
* Format:
```c
#ifndef RENSSELAERMOTORSPORT_FILE_NAME_H
#define RENSSELAERMOTORSPORT_FILE_NAME_H
```

## Includes:
* Standard library before local includes.
* Space between standard library and local includes.
```c
#include <string.h>

#include "local.h"
```

## Defines and typedefs
* Define constants, typedefs, and other needed definitions here.

## Enums:
* Each type should be capitalized.
```c
typedef enum {
    ONE,
    TWO,
    THREE
} Type;
```

## Structs:
* Each struct should have a meaningful name and be documented if necessary.
```c
/**
 * @brief Represents an object with a number and a boolean status.
 */
typedef struct {
    int num;
    bool on;
} Object;
```

## Function declarations:
* Header files should only contain function declarations, not implementations.
* **Function documentation should be included above the function declaration.**.
* Multi line Doxygen comment style.
```c
/**
 * @brief Adds two numbers.
 *
 * @param num1 The fist number to be added.
 * @param num2 The second number to be added.
 * @ return sum The total from the calculation.
 */
int add(int num1, int num2);
```

## Include Gard Ending:
* Include a comment with the name of the definition at the end of the include guard.
`#endif // RENSSELAERMOTORSPORT_EXTERNAL_SYSTEM_H`

# C files (.c)

## Includes:
* .h file of current .c at top.
* Local includes before standard library. 
* Space between standard library and local includes.
```c
#include "local.h"

#include <string.h>
```

## Comments
### Inline Comments

- Use inline comments sparingly to clarify code. Place inline comments on a new line above the code if they are long.
```c
// Increment the counter
counter++;

// Check if the user is logged in and has the correct permissions
if (user_is_logged_in && user_has_permission) {
        // code
    }
```

### Block Comments

- Use block comments to describe more complex logic or provide detailed explanations.
```c
/*
 * This function processes the input data and applies the necessary
 * transformations. It is crucial to ensure that the data is validated
 * before processing to avoid any runtime errors.
 */
void processData() {
    // code
}
```

### Logic
- If else statements should be exasperated.
- Use guard clauses where possible.
```c
if (/* boolean expression */) {
    // some logic
}
else if (/* boolean expression */) {
    // other logic
}
else {
    // other other logic
}
```

_Be Reasonable_