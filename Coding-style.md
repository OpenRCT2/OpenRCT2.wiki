# WIP

***

Coding style can be based on the following example source code. `///` comments are just for the purpose of this coding style page.

- **Indent:** spaces
- **Indent width:** 4ch

## Source files
**example.c:**
```c
/// Alphabetically ordered standard headers
#include <stdlib.h>
#include <string.h>
/// Alphabetically ordered library headers
#include <SDL/SDL.h>
/// Alphabetically ordered application headers
#include "addresses.h"
#include "example.h"
#include "window.h"

/// Global (extern) variables are prefixed with 'g', followed by title case.
int gNumGuests = 0;

/// Local (static) variables are prefixed with '_', followed by lower camel case.
static int _nextGuestIndex;

/// Local function declarations
rct_peep *example_get_last_guest();

/// All functions should be prefixed with the name of the source file followed by '_'. In this case 'example_'. The name of the function should be lower case with underscores for spaces.
/// Only local functions need documentation (javadoc style)
/// Global functions should have their documentation in the header file.

rct_peep *example_create_guest(int spawnIndex);
{

}

/**
 * Gets the last guest in the linked list of guests.
 * @return A reference to the last peep.
 */
rct_peep *example_get_last_guest()
{
    /// if statements with only one line underneath the if and the else (if present) can have braces omitted.
    if (gNumGuests == 0)
        return NULL;
}

```

## Header files
**example.h:**
```c
#ifndef _EXAMPLE_H_
#define _EXAMPLE_H_

/// Global (extern) variables
extern int gNumGuests;

/**
 * Creates a new guest.
 * @param spawnIndex The index of the spawn spot to create the guest at.
 * @return A new peep. 
 */
rct_peep *example_create_guest(int spawnIndex);

#endif
```