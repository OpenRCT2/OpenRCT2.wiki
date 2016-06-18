### Enabling Debugging Tools:
* Open the options menu.

![options](http://i.imgur.com/SKW67pI.png)
* In the wrench tab, check the box for _Enable debugging tools_.

![enable](http://i.imgur.com/pFcgVCH.png)

* Click the gear icon in the menu bar that appears. Alternately, you may click and hold for a dropdown list with more items.

![console](http://i.imgur.com/9LzTONd.png)

There is also a keyboard shortcut: it's the key that's between the Tab and Escape key. On US keyboards, this key is labelled with the ` ([grave](https://en.wikipedia.org/wiki/Grave_accent)) and ~ (tilde) symbols. Other layouts will most likely have different symbols printed on them, or might require pressing twice or together with the Alt Gr function key.

##### Pressing the grave key again or typing _hide_, _quit_ or _exit_ will close the window.

### Available Commands

This list is incomplete!

| Command | Usage |
| --------| ----- |
| `clear` | Clears the terminal.|
| `hide` | Hides the terminal. |
| `echo <x>` | Echoes the input `<x>`. |
| `help`, `help <x>` | Displays this list of commands. Alternatively, shows description and usage of command `<x>`. |
| `get <x>` | Gets the value of the specified variable `<x>`. |
| `set <x> <y>` | Sets the value <y> of the specified variable `<x>`. |
| `open <x>` | Opens the specified window `<x>`. |
| `variables` | Returns a list of all available variables for use with `get` and `set`. |
| `windows` | Returns a list of all available windows for use with `open`.|
| `load_object <x>` | Loads an object `<x>` into the game by file name. `<x>` should be the filename of the object you want to load, without the ".dat" at the end. This should be used instead of `open object_selection`. |
| `object_count` | Returns the total number of objects in each category. |
| `twitch` | Related to the Twitch.tv API. Does nothing. |
| `fix_banner_count` | Fixes corrupted banner count, #667 |
| `scenario_initial_cash <amount of cash>` | Sets scenario initial cash, so you can it do more precise at the scenario editor |
| `paint_segments ` | Paints segment heights |
