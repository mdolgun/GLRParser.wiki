# Welcome to the GLRParser wiki!

GLRParser is not just a parser. It's 
* Natural Language Parser which handles ambiguous grammars
* Unification Engine which handles unification of features 
* Translation Engine for Syntax-Based Translation of Natural Languages

## GLRParser as Natural Language Parser
Consider the sentence: 
I saw the man in the house with the telescope
This sentence has five interpretations, hence five different parse trees:
1. saw(in the house) saw(with the telescope)
1. man(in the house) saw(with the telescope)
1. saw(in the house) house(with the telescope)
1. man(in the house) man(with the telescope)
1. man(in the house) house(with the telescope)