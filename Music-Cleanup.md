###Music Cleanup

Lossless audio compression saves space compared to the original RCT2 WAV files. No audio data is lost; it is simply stored more efficiently.

The RCT2 audio is stored without much metadata. Data about original composers, performing artists, and the title of each piece of music can be added to the RCT2 music. For an implementation of these suggestions, check [this project](https://github.com/RollingStar/RCT-Music-Patch).

###Compression methods

All three of these have very similar compression ratios.

* The RCT2 soundtrack stored as [FLAC](https://www.xiph.org/flac/) is **58%** of its original size, to 251 MB from 436 MB.
* [TAK](http:wiki.hydrogenaudio.org/index.php?title=TAK#Windows) works perfectly and can restore the WAVs to checksum-identical original files, but it's not natively cross-platform and it's not available under the [GNU General Public License](https://en.wikipedia.org/wiki/GNU_General_Public_License).
* [WavPack](http:www.wavpack.com/) has near-identical compression results to TAK or FLAC, while remaining in WAV format. Neither FLAC nor WavPack can restore the WAVs to what they were like TAK can.

###Names

All tracks have names: both "_____ style" and an even more official name (check the [sound credits](http://i.imgur.com/X9ke6OF.png)). We have heard from the composer for the RCT2 soundtrack that our [track listing](http://i.imgur.com/s9VngTD.png) is correct. This listing is consistent with the [MusicBrainz](http://musicbrainz.org/) tagging style.

###Files

* css1 is a [special WAV for sound effects](http://freerct.github.io/RCTTechDepot-Archive/css1dat.html).
* css10 and css16 are nearly empty, and are probably unused. The rest are seemingly just WAV files named as DATs. Check the header: `RIFF %. WAVEfmt`.
* css35 is titled "MPEG-1 layer III audio" and though its bitrate is high (488 kbps as FLAC), it's possible that it was transcoded from MP3.

```css1.dat
css2.dat
css3.dat
css4.dat
css5.dat
css6.dat
css7.dat
css8.dat
css9.dat
css11.dat
css12.dat
css13.dat
css14.dat
css15.dat
css17.dat
css18.dat
css19.dat
css20.dat
css21.dat
css22.dat
css23.dat
css24.dat
css25.dat
css26.dat
css27.dat
css28.dat
css29.dat
css30.dat
css31.dat
css32.dat
css33.dat
css34.dat
css35.dat
css36.dat
css37.dat
css38.dat
css39.dat
css40.dat
css41.dat
css42.dat
css43.dat
css44.dat
css45.dat
css46.dat