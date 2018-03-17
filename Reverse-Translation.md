Reverse Translation
Consider the previous grammar used for translation (see GLRParser/grm/simple_trans.grm):
```
S -> i VP : VP -m
S -> NP VP : NP VP
VP -> VP in NP : NP -de VP
VP -> VP with NP : NP -la VP
NP -> the man : adam
NP -> the telescope : teleskop
NP -> the house : ev
NP -> NP-1 in NP-2 : NP-2 -deki NP-1
NP -> NP-1 with NP-2 : NP-2 -lu NP-1
VP -> saw NP : NP -ı gördü
```
As you can guess, the grammar is completely symmetric, and same grammar can still be used for translation from destination language back into source language. For reverse translation, following points should be considered:
* In order to reverse translate you should switch left and right sides of the grammar. This can be done manually, but there is an easy way: `Parser.load_grammar` function has a parameter reverse, which has a default value of False. However, we can use the same grammar file by setting reverse to True.
* Turkish is an agglutinative language. Base word gets lots of suffixes and sounds change based on preceding or succeeding sounds. So parsing a word with  many suffixes is not easy task. 

To show that translation is symmetric, i.e. RevTrans(FwdTrans(sent))==sent, we can use the following simple program (see example/demo_reverse.py):
```
i saw the man in the house with the telescope
```
using following code to parse and translate (see example/demo_trans.py:
```python
    parser = Parser() # initialize parser object

    parser.load_grammar("..\GLRParser\grm\simple_trans.grm") # load grammar from a file
    sent = "i saw the man in the house with the telescope" # sentence to parse

    parser.compile() # constructs parsing tables
    parser.parse(sent) # parse the sentence

    tree = parser.make_tree() # generates parse forest
    ttree = parser.trans_tree(tree) # translate the parse forest

    print(ttree.pformat(False)) # pretty-print the translated parse forest

    for trans in ttree.enum(): # enumerate and print all alternative translations in the parse forest
	    print(trans.replace(" -","")) # concat suffixes
```
We will get 5 alternative translations:
```
teleskopla evde adamı gördüm
teleskopla evdeki adamı gördüm
teleskoplu evde adamı gördüm
teleskoplu evdeki adamı gördüm
teleskoplu evdeki adamı gördüm
```
