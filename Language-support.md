# RollerCoaster Tycoon 2
RCT2 was released in the following languages:
* British English
* American English
* French
* German
* (European?) Spanish
* Italian
* Dutch
* Swedish
* (Brazilian?) Portuguese
* Korean
* Traditional Chinese
* Simplified Chinese

Chris Sawyer's website suggests there was also a Japanese version. We have not been able to find one. However, some files in the TTP version of RCT2 do contain Japanese translations. Whether these were actually used or just put in in anticipation of an actual release is not known.

# Strings in .DAT files
RCT2's DAT files contain translations. Each of them is preceded by a code. Strings are terminated with a 00 character.

|Code|Language|Used in original|Used in expansions|Comments|
|----|--------|----------------|------------------|--------|
| 0|British English|Yes|Yes||
| 1|American English|Yes|No|Falls back to British English|
| 2|French|Yes|Yes||
| 3|German|Yes|Yes||
| 4|Spanish|Yes|Yes||
| 5|Italian|Yes|Yes||
| 6|Dutch|Yes|Yes||
| 7|Swedish|Yes|Yes||
| 8|Japanese|No|No|Found in the base game files, but not present on the disk version.|
| 9|Korean|Yes|?||
|10|Simplified Chinese|Yes|?||
|11|Traditional Chinese|Yes|?||
|12|Unknown|No|No||
|13|Brazilian Portuguese|Yes|?||

RCT2 used its own encoding, which is based on [Windows-1252](https://en.wikipedia.org/wiki/Windows-1252). It has support for characters used in the above languages, but not much more.

For the non-Latin languages, the following code pages are used:
- Japanese: 932
- Korean: 949
- Simplified Chinese: 936
- Traditional Chinese: 950

# OpenRCT2
Starting from 0.0.3, OpenRCT2 supports UTF-8. In addition, languages that RCT2 supported will also use the translations in the .DAT files in OpenRCT2, extra languages will use British English.

The languages that are available in OpenRCT2:

**Fully Translated**
* [English (UK)](https://github.com/OpenRCT2/OpenRCT2/blob/develop/data/language/en-GB.txt)
* [English (US)](https://github.com/OpenRCT2/Localisation/blob/master/data/language/en-US.txt)
* [Czech](https://github.com/OpenRCT2/Localisation/blob/master/data/language/cs-CZ.txt)
* [Dutch](https://github.com/OpenRCT2/Localisation/blob/master/data/language/nl-NL.txt)
* [French](https://github.com/OpenRCT2/Localisation/blob/master/data/language/fr-FR.txt)
* [German](https://github.com/OpenRCT2/Localisation/blob/master/data/language/de-DE.txt)
* [Italian](https://github.com/OpenRCT2/Localisation/blob/master/data/language/it-IT.txt)
* [Korean](https://github.com/OpenRCT2/Localisation/blob/master/data/language/ko-KR.txt)
* [(Brazilian) Portuguese](https://github.com/OpenRCT2/Localisation/blob/master/data/language/pt-BR.txt)
* [Spanish](https://github.com/OpenRCT2/Localisation/blob/master/data/language/es-ES.txt)
* [Swedish](https://github.com/OpenRCT2/Localisation/blob/master/data/language/sv-SE.txt)
* [Traditional Chinese](https://github.com/OpenRCT2/Localisation/blob/master/data/language/zh-TW.txt)

**Work In Progress**
* [Finnish](https://github.com/OpenRCT2/Localisation/blob/master/data/language/fi-FI.txt)
* [Hungarian](https://github.com/OpenRCT2/Localisation/blob/master/data/language/hu-HU.txt)
* [Japanese](https://github.com/OpenRCT2/Localisation/blob/master/data/language/ja-JP.txt)
* [Norwegian](https://github.com/OpenRCT2/Localisation/blob/master/data/language/nb-NO.txt)
* [Polish](https://github.com/OpenRCT2/Localisation/blob/master/data/language/pl-PL.txt)
* [Russian](https://github.com/OpenRCT2/Localisation/blob/master/data/language/ru-RU.txt)
* [Simplified Chinese](https://github.com/OpenRCT2/Localisation/blob/master/data/language/zh-CN.txt)


As OpenRCT2 supports UTF-8 now, translations in any language should work. However, specific support for non-Latin languages will have to be added per language, as it needs a specific font and outlining.


# Contributing
Languages are maintained in [the Localisation repository](https://github.com/OpenRCT2/Localisation). You can submit new languages or corrections for existing ones there. Changes are merged into the main repository every night.