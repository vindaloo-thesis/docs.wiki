# Major design decisions

Here, we present the different paths that can be taken to achieve our goal, together with judgements on which are viable and motivations for our judgements. Any unfamiliar concepts should be looked up in the [[Reading-list]].

## Requirements and considerations

The EVM is a bit special as an execution platform when compared to other modern machines such as x86, ARM, the JVM or a modern browser running JavaScript. These differences play a major role in our design decisions and what we can support. First off, both execution and storage is expensive in the EVM. In the foreseeable future, any realistic smart contract will have a small footprint and not have a significant running time. Every instruction costs ether. Therefore it is very important to keep use of memory (both code size and allocation during runtime) and execution time to a minimum and not introduce any nasty surprises for the developer. Specifically, we will prioritize:

* A small resulting output footprint. Any additional runtime or wrapping code should be kept to a very bare minimum.
* Predictability on how expensive the resulting code will be.
* Execution cost. It should not be significantly more expensive than to implement an equivalent program in any of the existing languages targetting the EVM. 

## Compilation or (E)DSL

There are three major ways to implement Haskell (or a language derived from it) for a new platform: Compiled, interpreted or as an embedded domain-specific lannguage (EDSL). The interpreted approach is a non-option for our purposes of outputting smart contracts for the EVM.

## EDSL

See [[Reading-list]] for an explanation of EDSLs in Haskell.

### Pros

* Easy to get started and working incrementally improving on.
* Natural way to create an algebraic representation of the language
* Guaranteed to be type safe

### Cons

* Have to do everything from scratch. All language features have to be considered and implemented.
* Not trivial to get the desirable syntax for functions etc (this can be achieved using quasiquotation and Haskell templates, which we are not familiar with at the moment).

After surveying this approach and what it would entail, as well as Fay (a Haskell-to-JavaScript EDSL, see reading list), we decided that compilation seems much more fruitful.

## Compilation (using GHC APIs)

Creating a lexer, parser and all the other parts of a compiler pipeline from scratch is probably too much of an undertaking for our resources (and not much of a contribution to the field anyway). However, using an existing Haskell compiler, we can make use of the work of others for parsing, lexing, typechecking and maybe some optimization. This is the path taken by a majority of projects similar to ours (see [[Reading-list]]). The Haskell compilers we have looked at are:

* GHC (Glorious Glasgow Haskell Compiler). The de-facto compiler since a long time. Has an API that has been used extensively, is actively maintained and has a big community. Its API is used by the majority of projects similar to ours. Has several popular language extensions that are heavily used in the field. GHC can output code in all its intermediate formats and libraries exist for parsing and creating ASTs from these files. 
* UHC (Utrecht Haskell Compiler). Compiles almost all of Haskell and has pluggable backends. Could have been interesting, but the severe lack of documentation and a codebase that does not accomodate well for external developers makes it less attractive.
* YHC (York haskell Compiler). Has its own Core language that has been ported to JavaScript and Erlang in the past. However, it is not finished and not maintained or under development and was therefore not considered.
* Yale Haskell. Implemented in Lisp and also has a backend that compiles to Lisp. Not actively maintained for at least a decade or two and was not considered.
* LHC (LLVM Haskell Compiler). Compiles Haskell to LLVM. While a LLVM->EVM compiler would be very interesting and would accomodate also for other languages, it was considered out of scope of our work and therefore not considered.

See the [[Reading-list]] and [[JavaScript-Compilers]] pages for similar projects that have used them and external references. 


### Pros

* Can make use of work of others (using GHC for parsing, lexing and maybe optimization)

### Cons

* More upfront overhead in setting up and understanding GHC and external APIs and libraries.
* Documentation is lacking and a lot of the links on the online GHC documentation is dead and not mirrored elsewhere.

### Source language

Having decided to go for a compiled approach, we have to make a decision on how far we want to use the GHC compilation pipeline. In the Haskell -> Haskell AST -> Core -> STG -> C-- -> Binary flow, we could potentially use either of the intermediate steps as input. Currently we are weighing between Core and STG, and Core seems like the best bet at the moment.

#### Haskell AST

A parsed and lexed representation of the original input code. Since Haskell has a lot of sugar and higher-level constructs that map to lower-level functions, using this as input means that we have a big language to cover.

#### Core

Basically a minimal subset of Haskell, while still not transformed to encapsulate the execution model (which is adapted to run fast and well on more traditional architectures). Syntactic sugar is gone and only a bare minimum is left from the original Haskell. We can choose which optimizations we want GHC to do for us - some might be beneficial to get more aptimized code while other might actually add extra overhead on the EVM platform.

#### STG

After all optimization, Core is converted to STG - an even more minimal language. One thing that speaks against STG as an input is that thunks have been generated to implement laziness - something that is beneficial for most platforms but might be too expensive on the EVM today.

#### C--

Too low-level and platform dependent to be considerable.

### Target language

We can choose between emitting EVM bytecodes directly, or go via one of the existing EVM languages and use an existing compiler to conduct the last step. Of the current languages, Solidity and LLL compile diretly to bytecode while Serpent compiles to LLL. We are currently leaning towards generating LLL as well.

#### EVM bytecode


#### LLL
Given LLLs LISP-like, very simple/small syntax, its functional nature (i.e. somewhat closer to Haskell than the others) and low-level capabilities, it would be the language of choice if any. It has both its own somewhat high-level operations *and* all EVM operations available. The include function would also help us with linking. Basically, LLL provides us with a superset of the functionality we would have available if we would generate pure EVM bytecode.


## Language features

### Laziness

In GHC, laziness is implemented through thunks. It is not yet clear if this is realistic in the EVM, since it makes it much harder to predict the execution cost of the resulting code as well as an extra exection cost that might be too high. This has to be further evaluated.

### Strings

In Haskell, strings are (linked) lists of Chars. In the EVM languages, they are managed as byte arrays. The Haskell approach is likely too expensive, so true Haskell-y strings might not be realistic.
