**Format String Parser** parses format strings into a simple object model, so further analysis can be performed. eg An arg index is out of range.

An example format string: `"a: {0,-1:X2}"`
Is parsed into the following [object model](https://github.com/AdamSpeight2008/FormatStringParser/wiki/FSD-Object-Model).
```
 FormatString
   Text
   ArgHole
     OpeningBrace
     Empty
     ArgIndex
       Digits
     Empty
     ArgAlignment
       Comma
       Minus
       Digits
     ArgFormat
       Colon
       Text
     ClosingBrace
```
[Format String Grammar](https://github.com/AdamSpeight2008/FormatStringParser/wiki/Basic-Grammar-of-a-Format-String)