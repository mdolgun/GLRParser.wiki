A grammar is of the form:
```
Rule ::= Head "->" Prod [ ":" Prod ] [ Feat ] [ "#" Comment ]
Prod ::= ( Terminal | NonTerminal [ "-" Suffix ] [ FParam ] )* [ "{" Cost "}" ] 
Feat ::= "[" [ Name "=" Value ( "," Name "=" Value )* ] "]"
FParam ::= "(" [ Name [ "=" Value ] ( "," Name [ "=" Value ] )* ")"
```
where lexical symbols are:
```
Terminal : Words starting with lowercase or "-" or any characters between double quotes
NonTerminal : Words starting with uppercase, may contain alphanumerics and "_",  may end with single quotes
Suffix : Words containing alphanumerics
Name : Words containing alphanumerics
Value : Words containing alphanumerics
Cost : Integer
```