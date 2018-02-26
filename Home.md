# GLRParser

GLRParser is not just a parser. It's 
* Natural Language Parser which handles ambiguous grammars
* Unification Engine which handles unification of features 
* Translation Engine for Syntax-Based Translation of Natural Languages

## GLRParser as Natural Language Parser
Consider the sentence:

`I saw the man in the house with the telescope`

This sentence has five interpretations, hence five different parse trees:

```
1. saw(in the house) saw(with the telescope) 
2. man(in the house) saw(with the telescope)
3. saw(in the house) house(with the telescope)
4. man(in the house) man(with the telescope)
5. man(in the house) house(with the telescope)
```
To be able to parse sentence we need a simple grammar (see simple.grm):
```
S -> NP VP 
S -> S PP
NP -> i 
NP -> the man
NP -> the telescope 
NP -> the house 
NP -> NP PP 
PP -> in NP 
PP -> with NP
VP -> saw NP
```
And we write the following short program to load the grammar and parse the sentence:
```python
from GLRParser import Parser, ParseError, GrammarError
parser = Parser()
try:
    parser.load_grammar("GLRParser/simple.grm")
    sent = "i saw the man in the house with the telescope"

    parser.compile()
    parser.parse(sent)
    tree = parser.make_tree()
    
    print(Parser.pformat_tree(tree))
except ParseError as pe:
    print(pe.args)
except GrammarError as ge:
    print(ge.args)
```
it produces the following parse tree:
```
S[](
    S[](
        S[](
            NP[](
                i
            )
            VP[](
                saw
                NP[](
                    the
                    man
                )
            )
        )
        PP[](
            in
            NP[](
                the
                house
            )
        )
    )
    |
    S[](
        NP[](
            i
        )
        VP[](
            saw
            NP[](
                NP[](
                    the
                    man
                )
                PP[](
                    in
                    NP[](
                        the
                        house
                    )
                )
            )
        )
    )
    PP[](
        with
        NP[](
            the
            telescope
        )
    )
)
|
S[](
    S[](
        NP[](
            i
        )
        VP[](
            saw
            NP[](
                the
                man
            )
        )
    )
    PP[](
        in
        NP[](
            NP[](
                the
                house
            )
            PP[](
                with
                NP[](
                    the
                    telescope
                )
            )
        )
    )
)
|
S[](
    NP[](
        i
    )
    VP[](
        saw
        NP[](
            NP[](
                NP[](
                    the
                    man
                )
                PP[](
                    in
                    NP[](
                        the
                        house
                    )
                )
            )
            PP[](
                with
                NP[](
                    the
                    telescope
                )
            )
        )
        |
        NP[](
            NP[](
                the
                man
            )
            PP[](
                in
                NP[](
                    NP[](
                        the
                        house
                    )
                    PP[](
                        with
                        NP[](
                            the
                            telescope
                        )
                    )
                )
            )
        )
    )
)
```