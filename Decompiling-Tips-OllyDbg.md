Here are some tips you might find that come in handy while decompiling the game. See also [[Decompiling Tips IDA]] as a lot of those tips will be the same.

Currently it is preferred to use IDA but if you want to use OllyDbg here are a few tips. Unlike with IDA you do not have any offsets labelled and there is no handy database to add on that will give them. You will have to decompile the code first and then trawl through the C libraries to see if an offset has been identified. You can use OllyDbg to run through original rct2 code and at the same time run through a decompiled C function.

### Getting Around ###

The most important command when using Olly is `CTRL+G` this can be used to jump to a specified address. When you want to decompile a function first find out the address and then type it into the box. This will move you to the first line of the function.

### Using Strings ###

You can use Olly to search for specific strings. To do this click the `M` button and right click at the top and search for the string. When the string has been found you can right click it and search for any references. This can be used as a way to jump between debugging the .dll file and the .exe. You will find that some of my (duncanspumpkin) code whilst it is being worked on contains random strings. I use them to ensure I can place a breakpoint before jumping back to .exe code (RCT2_CALLPROC).