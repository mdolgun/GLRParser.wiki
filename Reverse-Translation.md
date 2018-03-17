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

```python
import sys
sys.path.append("..")
from GLRParser import *

grm_dir = "../GLRParser/grm/"

parser = Parser(None,None)
parser.load_grammar(grm_dir+"simple_trans.grm")
parser.compile()

rparser = Parser(None,None)
rparser.load_grammar(grm_dir+"simple_trans.grm",True)
rparser.compile()

sents = ["i saw the man in the house with the telescope", "the man with the telescope saw the man in the house"]

for sent in sents:
    parser.parse(sent)
    tree = parser.make_tree()
    ttree = parser.trans_tree(tree)
    trans = list(ttree.enum())
    print(sent)
    for rsent in trans:
        print("*",rsent)
        rparser.parse(rsent)
        rtree = rparser.make_tree()
        trtree = rparser.trans_tree(rtree)
        rtrans = list(trtree.enum())
        for rrsent in rtrans:
            print("* *",rrsent)


```
The above program gives the following output:
```
i saw the man in the house with the telescope
* teleskop -la ev -de adam -ı gördü -m
* * i saw the man in the house with the telescope
* teleskop -la ev -deki adam -ı gördü -m
* * i saw the man in the house with the telescope
* teleskop -lu ev -de adam -ı gördü -m
* * i saw the man in the house with the telescope
* teleskop -lu ev -deki adam -ı gördü -m
* * i saw the man in the house with the telescope
* * i saw the man in the house with the telescope
* teleskop -lu ev -deki adam -ı gördü -m
* * i saw the man in the house with the telescope
* * i saw the man in the house with the telescope
the man with the telescope saw the man in the house
* teleskop -lu adam ev -de adam -ı gördü
* * the man with the telescope saw the man in the house
* teleskop -lu adam ev -deki adam -ı gördü
* * the man with the telescope saw the man in the house
```
