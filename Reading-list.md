# Reading list (under construction)

## Compiler tech
This is a list of recommended reading for understanding the technologies we will be using or extending.

### EVM, LLL, Solidity and Serpent
The machine we will be implementing our language for is called the Ethereum Virtual Machine (EVM). It is programmed using bytecode/assembly instructions, but there also exist three higher-level languages: LLL, Solidity and Serpent. These are inspired by LISP, JavaScript and Python, respectively. Solidity is the language currently pushed for and most actively maintained and documented.

We do want to produce bytecode for the EVM in the end, but it might be beneficial to take a detour past another language that has already implemented some of the higher-level constructs that we will be using. Serpent uses this approach - it is compiled to LLL. We think this approach seems very appealing, because
* LLL's LISP-like syntax is basically an abstract syntax tree, so having a compiler generate it should be very easy.
* It is very low-level. In fact, all EVM opcodes are valid LLL syntax, so it gives us the flexibility of choosing the most suitable level of abstraction for each language feature we implement.

Some links to resources follow. They shouldn't have to be read thourougly, they are mostly supplied for reference and completeness.

* [EVM instructions](http://gavwood.com/Paper.pdf) (page 22-29)
* [LLL overview](https://github.com/ethereum/cpp-ethereum/wiki/LLL-PoC-6)
* ([Solidity tutorial](https://github.com/ethereum/wiki/wiki/Solidity-Tutorial))
* ([Serpent tutorial](https://github.com/ethereum/wiki/wiki/Serpent))

### GHC

### EDSLs

## Blockchains, Ethereum and smart contracts
This is a list of recommended reading for understanding the domains our language will be used in. They are meant to be read in order.

Most of the links are to the same page, namely the Ethereum white paper. Since it lacks numbered sections, we chose to link directly to the relevant parts. In other words, in these cases it is only necessary to read from the linked position to the next heading; the next section is relevant iff it is linked to from here, including sub-sections.

### Blockchain basics
These articles explain what blockchains are through a real-world example: Bitcoin, which was in fact the first example of a blockchain.
* [The bitcoin whitepaper](https://bitcoin.org/bitcoin.pdf), the original description of a blockchain (sections 1-5, 9)
* [Another way of viewing bitcoin](https://github.com/ethereum/wiki/wiki/White-Paper#bitcoin-as-a-state-transition-system)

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
* IBM uses Ethereum for Internet of things: https://pdf.yt/d/esMcC00dKmdo53-_ (page 4-7, 12)
