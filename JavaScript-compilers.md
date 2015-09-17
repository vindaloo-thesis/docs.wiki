# Haskell to JavaScript projects
Here, we present the state of the field when it comes to turning Haskell into JavaScript - a short summary of notable projects and their approaches. JavaScript is the one high-level language of major interest today and looking at how maki  ng Haskell code run inside a web browser provides insight in how it can be ported to the EVM.

## Glossary

* **GHC:** Glorious Glasgow Haskell Compiler. By far the biggest and most used Haskell compiler.
* **Core:** Intermediate minimal language used in the compilation pipeline of GHC. Can be seen either as a subset of Haskell or as a typed lambda-calculus extended with algebraic data types, equality constraints and coercions. GHC does the ma  jority of its optimizations as transformations on the Core representation. Somewhat readable. Architecture independent.
* **STG:** Spineless tagless G-machine. The next level of representation in GHC’s compilation, between Core and C--. A minimal functional language.  Platform-dependent. Code is represented in execution model with heap and stack. 
* **UHC:** Utrecht Haskell Compiler
* **C--**: Assembly language with C-like syntax      


## Projects

### [JMacro](https://wiki.haskell.org/JMacro)
**Approach:** EDSL

Not a compiler, but an EDSL. Syntax implemented with [quasiquoting](https://wiki.haskell.org/Quasiquotation).

### [Haste](http://haste-lang.org/)
**Approach:** Cross-compilation via STG using GHC
 
**Steps:**

    Haskell -[GHC]-> STG -[Haste]-> AST -[Haste.link]-> AST -[Haste.prettyprint]-> JavaScript code

Result of a Chalmer's [master thesis](http://haste-lang.org/hastereport.pdf) project. Still maintained. Sizable runtime (around 60k)



### [GHCJS](https://github.com/ghcjs/ghcjs)
**Approach:** Cross-compilation via STG using GHC. 

**Steps:**

    Haskell -[GHC]-> STG -[GHCJS]-> JS

Goes directly to JS code from STG without intermediate symbolic representation. Build pocess and workflow not really documented. Code footprint big (100s of kb for trivial example).

### [UHC backend](https://wiki.haskell.org/UHC)
**Approach:** Cross-compilation via UHC core through a UHC backend

**Steps:**

    Haskell -[UHC]-> Essential Haskell -[UHC]-> UHC Core -[JS backend]-> JavaScript

Code footprint huge (couple of MB for trivial program). Slow.

### [Fay](https://github.com/faylang/fay)
**Approach:** Subset of Haskell that compiles to JavaScript.

**Steps:**

    Fay -[GHC.Typechecking]-> Fay -[haskell-src-exts.Parsing/Lexing]-> Annotated Haskell AST -[Desugaring]-> AST -[haskell-names.Annotate] -> Further annotated AST -[Code generation]-> JavaScript AST -[Printing]-> JavaScript code

### [glomm](https://github.com/soenkehahn/glomm)

**Approach:** Core to JavaScript compiler

**Steps:**

    Haskell -[GHC]-> Core -[extcore]-> AST -[glomm]-> JavaScript

Very immature, but of interest because it takes GHC Core dump as input (rather than STG) and has a small runtime.