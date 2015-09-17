Haskell to JavaScript projects
======================================
Here, we present the state of the field when it comes to turning Haskell into JavaScript - a short summary of notable projects and their approaches. JavaScript is the one high-level language of major interest today and looking at how maki  ng Haskell code run inside a web browser provides insight in how it can be ported to the EVM.

Glossary
--------                                                                                                                                                                                                                                      
* GHC: Glorious Glasgow Haskell Compiler. By far the biggest and most used Haskell compiler.
* Core: Intermediate minimal language used in the compilation pipeline of GHC. Can be seen either as a subset of Haskell or as a typed lambda-calculus extended with algebraic data types, equality constraints and coercions. GHC does the ma  jority of its optimizations as transformations on the Core representation. Somewhat readable. Architecture independent.
* STG: Spineless tagless G-machine. The next level of representation in GHC’s compilation, between Core and C--. A minimal functional language.  Platform-dependent. Represents 

JMacro
------
**Approach:** EDSL

Haste
-----
**Approach:** Cross-compilation via STG using GHC 
**Steps:** Haskell -[GHC]-> STG -[Haste]-> AST -[Haste.link]-> AST -[Haste.prettyprint]-> JavaScript code]

GHCJS
-----
**Approach:** Cross-compilation via STG using GHC. 
**Steps:** Haskell -[GHC]-> STG -[GHCJS]-> JS

Goes directly to JS code from STG without intermediate symbolic representation. Build pocess and workflow not really documented. Code footprint big (100s of kb for trivial example).

UHC backend
-----------
**Approach:** Cross-compilation via UHC core through a UHC backend
**Steps:** Haskell -[UHC]-> Essential Haskell -[UHC]-> UHC Core -[JS backend]-> JavaScript

Code footprint huge (couple of MB for trivial program). Slow.

Fay
---
**Approach:** Subset of Haskell that compiles to JavaScript.
**Steps:** Fay -[GHC.Typechecking]-> Fay -[haskell-src-exts.Parsing/Lexing]-> Annotated Haskell AST -[Desugaring]-> AST -[haskell-names.Annotate] -> Further annotated AST -[Code generation]-> JavaScript AST -[Printing]-> JavaScript code