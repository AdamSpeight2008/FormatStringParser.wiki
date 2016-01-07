**Text**  

`(Escaped | Text-Char)+`

```
Escaped ::= Escaped-Opening-Brace | Escaped-Closing-Brace
Escaped-Opening-Brace ::= '{' '{'
Escaped-Closing-Brace ::= '}' '}'
Text-Char ::= <Any Char  >
```
Note: `{` and `}` are allowed but are treated as if they are opening and closing braces. 

---

**Arg Hole**  

`OpeningBrace Index Alignment? Format? ClosingBrace`   

Note: There is no optional whitespace after the opening brace.

---

**Arg Index**

`Digit+ Whitespace?`

```
Digit ::= '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'
Whitespace ::= ' '+
```
*This represents which argument (from the supplied arguments) to use.*  

* If `value < 0`  
    Error: Negative Index Not Allowed 
* If `value >= SuppliedArgs.Count`  
    Error: ArgIndex exceeds range (0 <= < 2 ) 
* If `value >= 1000000`  
    Error: ArgIndex exceeds .net framework limit. 



---

**Arg Alignment**

`Comma Whitespace? MinusSign? Digit+ Whitespace?`

```
Comma ::= ','
MinusSign ::= '-'
```

----

**Arg Format**

`Colon Whitespace? Arg-Format-Char?`
```
Colon ::= ':'
Arg-Format-Char ::= Escaped | <Any Char except { and } >
```