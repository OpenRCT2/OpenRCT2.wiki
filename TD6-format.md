# TD6 files

The TD6 file format is well documented in the [Tycoon Technical Depot][td6]. 

### Checksums

TD6 files are stored using the Run Length Encoding format described in Tycoon Technical Depot. The checksum uses the same format as described [here][checksum]. Note that the checksum value for TD6 is -120001.

 [td6]: http://freerct.github.io/RCTTechDepot-Archive/TD6.html
 [checksum]: http://freerct.github.io/RCTTechDepot-Archive/checksum.html

#### Run-Length Encoding Implementations

There is a Go implementation of the run length encoding format available here: http://godoc.org/github.com/kevinburke/rct/rle