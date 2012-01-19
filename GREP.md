**find and replace chunks of text**

`(#: .*src/nl/vpro/locale/NLLocalizationStrings.as:\d+\s)+\W*msgid "[^"]*"\W*(^"[^"]+"\s)+msgstr "[^"]*"\s+`

`(#: .*src/nl/vpro/locale/NLLocalizationStrings.as:\d+\s)+\W*msgid "[^"]*"\W*(^"[^"]+"\s)*msgstr "[^"]*"\s+`

**GREP for look in 6th or 7th csv delim text column and if it’s just NUMBERS**

`^([^\,]+,){6,7}\d+,`