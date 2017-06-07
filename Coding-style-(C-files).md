**Note:** Currently the code base does not completely conform to this style and is not a priority. All new C++ files and existing ones should adopt [this style](https://github.com/OpenRCT2/OpenRCT2/wiki/Coding-Style-(C-plus-plus)) instead.

Coding style can be based on the following example source code. `///` comments are just for the purpose of this coding style page.

- **Indent:** spaces
- **Indent width:** 4ch
- **Max line width:** 128ch

## Source files
**example.c:**
```c
/// Start with a description of the contents of this source file.
/**
 * Functions related to guest creation and guest animation logic.
 */

/// Alphabetically ordered standard headers
#include <stdlib.h>
#include <string.h>
/// Alphabetically ordered library headers
#include <SDL/SDL.h>
/// Alphabetically ordered application headers
#include "addresses.h"
#include "example.h"
#include "park.h"
#include "window.h"

/// Global (extern) variables are prefixed with 'g', followed by title case.
int gNumGuests = 0;

/// Local (static) variables are prefixed with '_', followed by lower camel case.
static int _nextGuestIndex;

/// Local function declarations
rct_peep *example_get_last_guest();

/// All functions should be prefixed with the name of the source file followed 
/// by '_'. In this case 'example_'. The name of the function should be lower
/// case with underscores for spaces.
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
    /// if statements with only one line underneath the if and the
    /// else (if present) can have braces omitted.
    if (gNumGuests == 0)
        return NULL;

    /// Flag checking and integers representing booleans do not need 
    /// to use boolean comparison operators.
    if (!(gParkFlags & PARK_FLAG_OPEN))
        return;

    /// Do not place comments on the same line as a brace
    if (gNumGuests == 1) {
        return gSprites[_nextGuestIndex];
    } else {
        /// Block comments use // not /* */
        // The following will iterate through the linked list
        // until the last peep is found.
        /// Pointer asterisks are placed next to the variable name.
        /// E.g. int a, *ptrA, *ptrB
        rct_peep *peep = gSprites[_nextGuestIndex];
        /// Always be explicit with NULL checks
        while (peep->next != NULL) {
            peep = peep->next;
        }

        /// Avoid comments that describe what the code says, e.g.
        // Returns the peep
        return peep;
    }
}

/// Use regions to allow text editors to collapse large blocks of code
#pragma region Animation Tables

/// Structure members are lower case with underscores for spaces.
/**
 * Represents a currently running animation.
 */
typedef struct {
    int animation_index;
    int animation_length;
} peep_animation;

/// Local constants do not require underscore prefix. They are title case.
static const int WalkingAnimation[] = {
    0, 0, 0, 1, 1, 1, 2, 2, 3, 2, 3, 2, 1, 0,
    3, 0, 0, 1, 1, 1, 2, 2, 3, 2, 2, 2, 1, 0
};

static const int JumpingAnimation[] = {
    8, 7, 9, 5, 5
};

#pragma endregion

/// Feel free to sign parts of the code with your name / user name

// ~IntelOrca: This should be moved into animation.c in the future.
peep_animation animation_create(int startFrameIndex, int length)
{
    peep_animation result;
    result.animation_index = startFrameIndex;
    result.animation_length = length;
    return result;
}

/// If a function definition runs over the line length limit, the arguments
/// should be broken up as follows:
void animation_show(
    int columns, int rows, int isResizable
) {
    /// Function calls with many arguments can be broken up like the following.
    /// The closing parenthesis should line up with the name of the function.
    window_create(
        gDefaultWindowX,
        gDefaultWindowY,
        columns * 200,
        rows * 300,
        isResizable ? WF_RESIZABLE : 0
    );
}

```

## Header files
**example.h:**
```c
/// Use the following header guard style to prevent multiple inclusions.
#ifndef _EXAMPLE_H_
#define _EXAMPLE_H_

/// Keep includes to a minimum in header files. Usually just the header files necessary
/// for the rest of the header file.
#include "rct2.h"

/// Global (extern) variables are prefixed with g and then title case.
extern int gNumGuests;

/// Documentation for global functions are kept in the header file and use javadoc style.
/**
 * Creates a new guest ready to enter the park.
 * @param spawnIndex The index of the spawn spot to create the guest at.
 * @return A new peep. 
 */
rct_peep *example_create_guest(int spawnIndex);

#endif
```