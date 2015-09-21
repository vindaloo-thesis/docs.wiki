# Reading list
This page should give a reasonable introduction to the concepts related to our thesis work. Most of it is links, but in some cases we were unable to find a concise summary of a topic and wrote it ourselves instead. The reading list is split into two parts, the first gives an introduction to the technologies that are relevant when implementing our language, while the second explains the domain of our language.

## Language implementation tech
This section introduces the technologies we might be using or extending when implementing our language. It is split into two parts, the first discusses how our source language could be embedded and translated, while the second gives an overview of the different options for a target language.

A [Haskell to .NET CLR compiler paper](https://nerget.com/thesis.pdf) explaning a lot of the process involved. .NET/OO specific stuff is irrelevant to us, but still gives some insight.

### Source language embedding
We see two possible approaches for embedding our language: either constructing a compiler for it, or embedding it in a host language.

#### Compiling
Writing a compiler is the traditional approach when implementing a language, but creating a lexer, parser, type checker and all the other parts of the pipeline from scratch is probably too much of an undertaking for our resources (and not much of a contribution to the field anyway). However, using an existing Haskell compiler, we can make use of the work of others for parsing, lexing, typechecking and maybe some optimization. This is the path taken by a majority of projects similar to ours. The two considerable alternatives are GHC and UHC.

* [GHC's architecture](http://www.aosabook.org/en/ghc.html) (start reading at the heading "Compiling Haskell Code", inclusive, and stop at "Key Design Choices", exclusive.) GHC has a huge API that can output code in all its intermediate formats. This could be used as the basis for code generation in our target language.
* UHC has neither an API nor documentation of its internals, but we could possibly create a new backend for it.

#### EDSL
Implementing an embedded domain specific language (EDSL) is a common way of quickly developing a small language without having to write a whole compiler from scratch. It is embedded in a host language, often piggybacking off of its type system and other language features. Programs in the EDSL is written directly in the host language, but using mostly/only functions and values from the EDSL. A small example with an EDSL for 2D geometric shapes in Haskell is shown below.

	-- Functions and types from the EDSL
	type Position = (Int,Int)         -- a position is specified by two integers

    circle :: Position -> Shape       -- creates a unit circle at a position
    square :: Position -> Shape       -- creates a unit square at a position
    union  :: Shape -> Shape -> Shape -- joins two shapes into one
    scale  :: Shape -> Int -> Shape   -- scale a shape by a factor

    -- Example usage of the EDSL
    newShape :: Shape
    newShape = circle (5,0) `union` (square (3,3) `scale` 5)

Since we are planning to implement a full-fledged programming language, we will have to provide some kind of constructs for specifying function arguments and bodies. Representing this internally is not hard, but giving developers a reasonable syntax for doing it *inside* Haskell is harder. (Simply defining them directly as Haskell functions will not work, as this will not result in a representation we can transform to what we want.) We have found two potential solutions, QuasiQuotations and Template Haskell.

* [QuasiQuotations](https://wiki.haskell.org/Quasiquotation) is a language extension which allows for EDSLs to specify a completely new syntax, for use within Haskell. An example, taken from the link: `[expr|1 + 3 + 5|]` evaluates to the abstract syntax tree for the expression `1 + 3 + 5` given that `expr` is a QuasiQuoter for the EDSL, a data type whose values contains a parser. That is, we have to write a parser for our EDSL in order to use this approach.
* [Template Haskell](https://web.archive.org/web/20100703060856/http://www.haskell.org/bz/thdoc.htm) is Haskell's metaprogramming functionality. It allows the programmer to write functions that take Haskell code, transforming it into new Haskell code. Using this, we could let the programmer specify their functions as if they were regular Haskell functions, which are then transformed by a TH function, either to our EDSL representation or directly to the target language. 

### Target language(s)
The machine we will be implementing our language for is called the Ethereum Virtual Machine (EVM). It is programmed using bytecode/assembly instructions, but there also exist three higher-level languages which compile down to it: LLL, Solidity and Serpent. These are inspired by LISP, JavaScript and Python, respectively. Solidity is the language currently pushed for and most actively maintained and documented.

As explained on the [[Considerations]] page, our current plan is to compile our language to LLL.

Some links to resources follow. They shouldn't have to be read thourougly, they are mostly supplied for reference and completeness.

* [EVM instructions](http://gavwood.com/Paper.pdf) (page 22-29)
* [LLL overview](https://github.com/ethereum/cpp-ethereum/wiki/LLL-PoC-6)
* ([Solidity tutorial](https://github.com/ethereum/wiki/wiki/Solidity-Tutorial))
* ([Serpent tutorial](https://github.com/ethereum/wiki/wiki/Serpent))


## Blockchains, Ethereum and smart contracts

To have a full understanding of the Ethereum blockchain and smart contracts is not necessary to follow our work. The EVM is, for our purposes, a target platform just as any other. Still, a general understanding of the capabilities, limitations, current state of development and what makes it special will be helpful.

Below is an ordered(!) list of recommended reading for understanding how our language will be used. Most of the links are to the same page, namely the Ethereum white paper. Since it lacks numbered sections, we chose to link directly to the relevant parts. In other words, in these cases it is only necessary to read from the linked position to the next heading; the next section is relevant iff it is linked to from here, including sub-sections.

### Blockchain basics
These articles explain what blockchains are through a real-world example: Bitcoin, which was in fact the first example of a blockchain.
* [The bitcoin white paper](https://bitcoin.org/bitcoin.pdf), the original description of a blockchain (sections 1-5, 9)
* https://github.com/ethereum/wiki/wiki/White-Paper#bitcoin-as-a-state-transition-system

### Evolving blockchain tech
These sections explain how blockchain tech can be useful in domains other than money.
* https://github.com/ethereum/wiki/wiki/White-Paper#alternative-blockchain-applications
* https://github.com/ethereum/wiki/wiki/White-Paper#scripting

### Ethereum
Here we take a closer look at some of the technical details of Ethereum, the blockchain with a Turing-complete VM for which we intend to implement a programming language.
* https://github.com/ethereum/wiki/wiki/White-Paper#ethereum
* https://github.com/ethereum/wiki/wiki/White-Paper#ethereum-accounts
* https://github.com/ethereum/wiki/wiki/White-Paper#messages-and-transactions
* https://github.com/ethereum/wiki/wiki/White-Paper#messages

### Potential applications
As a bit of an optional aside, this section gives examples of applications that could be implemented on Ethereum, and as such, hopefully also in our programming language.
* https://github.com/ethereum/wiki/wiki/White-Paper#applications (This is an exception to what was said before: all sub-sections are relevant. Thus, read until you reach the heading "Miscellanea And Concerns".)
* [IBM uses Ethereum for Internet of things](https://pdf.yt/d/esMcC00dKmdo53-_) (page 4-7, 12)