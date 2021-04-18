# TD6 files
The TD6 file format is well documented in the [Tycoon Technical Depot][td6]. 

### Checksums
TD6 files are stored using the Run Length Encoding format described in Tycoon Technical Depot. The checksum uses the same format as described [here][checksum].

 [td6]: https://freerct.github.io/RCTTechDepot-Archive/TD6.html
 [checksum]: https://freerct.github.io/RCTTechDepot-Archive/checksum.html

#### Run-Length Encoding Implementations
There is a Go implementation of the run length encoding format available here: https://godoc.org/github.com/kevinburke/rct/rle