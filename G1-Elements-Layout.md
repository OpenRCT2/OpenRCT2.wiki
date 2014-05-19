A G1 element is typically a sprite. It is basically an image.
It appears as though the G1 elements bits pointer has the following layout.

The first y dwords are offsets to the corresponding y line. You use this to jump to the correct line if you do not require info from the first line.

`[line 0 offset][line 1 offset] ...`

`[dword][dword] ...`

When you have jumped to the correct line there are 2 bytes that inform you of the number of bytes in the next data section and the number of pixels it represents after it (gap length). The reason there are two values for representing the pixels is for empty pixels. To draw the correct image you have to do each section and remember to jump over each gap on the drawing surface. The next line will start immediately at the end of the previous line. If the most significant bit of the no. bytes field is set then this the last data section of a line and a new line will start after this data section.

`line0:[no. bytes in data 1][gap length 1][data 1 of no. bytes length][no. bytes in gap 2]...line1:...`

`[byte][byte][bytes*no.bytes][byte]...`