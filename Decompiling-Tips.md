Here are some tips you might find that come in handy while decompiling the game.

First, get a copy of [IDA][ida]. You can use the free version, though it will prompt you to upgrade and you can't save the binary. That's ok because we don't really need to change the binary, just look at it.

 [ida]: https://www.hex-rays.com/products/ida/

When you open IDA, load the openrct2.exe file from this repository. You will see a large number of instructions without any information attached, and will probably want the debugging information that people have added so far. Email [[IntelOrca]] for the latest copy of the IDC file.

Once you have the IDC file, load it by clicking "File -> Load Script" and loading it.

## Debugging in general

RCT2 is written in [x86][x86], which is about as close to the actual CPU instructions as you are going to get. Each of the 8 CPU registers can store 32 bits (in this game), and you can perform operations on the actual bits contained in those registers. 

### Hex/Decimal/Binary

Lots of numbers and addresses in the [Tycoon Technical Depot][ttd] are written in hex. The prefix "0x" generally denotes a hex address. The letters used for hex are a superset of those used for decimal, so numbers which look like decimals ("12") can actually refer to a different value than you think (in this case, 0x12 = 1*16 + 2 = 18). In IDA these are represented as numbers with the letter "h" as a suffix, like "1Ah".

 [ttd]: http://freerct.github.io/RCTTechDepot-Archive/

To convert between these, I find it very convenient to keep a Python REPL up and make transformations between the types as necessary. It's also easy to view the binary representation of a number. Alternatively Calculator can be used.

```
# Print the decimal representation of a hex value:
>>> 0x12
18
# Convert from decimal to hex:
>>> hex(18)
'0x12'
>>> bin(0x12)
'0b10010'
```

### Pointers 

You should brush up on how pointers work, if you are unfamiliar, or coming from a higher level language like Python. I haven't found a great tutorial for this yet, but [here's something on pointers that might help][ptr].

 [x86]: http://www.cs.virginia.edu/~evans/cs216/guides/x86.html
 [ptr]: http://research.swtch.com/godata

### IDA Tips

- Use the spacebar to shuffle between the graphical layout and the line-by-line instructions.

- Press semicolon to add a comment at the end of a line.

- Press x to show all read / write / offset / jump references to an address.

- Press n to rename an address.

- If you are trying to read from the binary, note every address in the code is `0x400000` higher than its physical address in the binary. So if you have an address at `0x900123` in the code and you want to read from it in an external program, start reading at `0x500123` instead.

### Finding that section of code you want to edit

This is tricky, and note that the addresses in the [Tycoon Technical Depot][ttd] are only valid for RCT1. I would try starting with the work that's already been done and trying to branch from there to find sections of the code that are useful for you.

You can also read through the code in the OpenRCT2 project, especially the addresses in [src/addresses.h][addresses], which contains a very useful list of important addresses in the game. Most of the functions in the OpenRCT2 C code list the address of the corresponding subroutine in the docstring.

 [addresses]: https://github.com/IntelOrca/OpenRCT2/blob/master/src/addresses.h

Another approach is to work backwards from the strings or windows that exist in the game to the subroutines that you want to change. That is, find a string like "Too high for supports!" and try to figure out where it is used in the game, by searching for the hex representation of its ID. 