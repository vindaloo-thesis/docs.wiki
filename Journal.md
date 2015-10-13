This is a journal to keep track of what we have tried and done. Outsiders are not guaranteed to understand anything.
### 2015-10-12
* Meeting with Prasad. We will focus on deducing if we can use dependent types to handle money leaking, and if we can handle state using effects. We have the week to do this.
* Explored modeling the data store schema. 

### 2015-10-09
* Continued reading on Idris. Investigated of Effects can be used to manage side effects (persisting variables)
* Experiments with Effects and foreign function calls in Idris.

### 2015-10-08
* Experimented with special syntax for state type, implicit state in types and lenses to handle it.
* Started reading up on Idris. It seems *very* promising for our purposes.

### 2015-10-07
* Tried a new approach when annotating for participants (added a value, so that we have `(min,max,delta)`).
* Noticed that this is not applicable in the MultiSig-example. This functionality is probably too specific to include in the syntax. Will focus more on basics.

### 2015-10-06
* Continued annotating for participants, noticed problems with consistency.

### 2015-10-05
* Started writing programs using annotations specifying 'participants', as a way to implicitly constrain the state machine.

### 2015-10-01
* Read more on lambda-auth. There's definitely inspiration to be had both there and in ObliVM, even though their domains/purposes are quite different.
* Important question: *"What information do we need from developers to be able to generate safe code for them?"*
* Wrote the RPS example in a Haskell-like syntax, with annotations to handle cryptography and number of parties. Tomorrow: more examples and a more formal definition of the semantics.

### 2015-09-30
* Found presentation by Elaine Shi on (un)safe contract languages. Her aim is basically the same as ours, and she points to relevant research. We should contact her with questions/discussion when we have read up a bit more:
  * Read about ObliVM. Not directly related to our work, but some design choices in ObliVM-lang is definitely of interest as a potential source of inspiration.
  * Started reading about Lambda-auth. Seems to be same as above, although slightly more applicable due to its functional nature.

### 2015-09-29
* Finished planning report (again) and got it approved.
* Tried writing some programs in some different styles.

### 2015-09-25
* Tried writing some Vindaloo programs.
* [[Prasad's comments on the planning report]]
* [[Meeting with Anton Ekblad]]

### 2015-09-24
* "Finished" the planning report and sent it to Prasad for approval.

### 2015-09-23
* Refreshed memory on different formal semantics:
  * **Operational semantics** specifies program meaning in terms of implementation on some machine. Good for small examples and implementation, hard to reason about.
  * **Denotational semantics** specifies meaning in terms of maths. Good for doing provably correct implementations.
  * **Axiomatic semantics** defines axioms or inference rules for different expressions in the language, which gives ability to transform assertions on the program to new assertions: pre-/postconditions, etc. Good for reasoning about particular properties and formal verification.
* Wrote planning report
  * Entered the results of [[Supervisor meeting 2015-09-22]] into the planning report.
  * Finished the actual time plan.

### 2015-09-22
* Wrote planning report, started on the actual time plan.
* Meeting with Prasad, notes: [[Supervisor meeting 2015-09-22]]

### 2015-09-21
* Wrote planning report.
* Went through paper and code for Haskell->.NET compiler, glomm, example code for working with core, haste

### 2015-09-18
* Wrote planning report.
* Read parts of a master's thesis, concerning compiling functional languages with rich type systems to object-oriented VMs.

### 2015-09-17
* Read up a bit more on existing Haskell compilers
* Compiled wiki for supervisor (reading list, JavaScript compilers and considerations). Summarized our progress and thoughts so far.
* Migrated journal to wiki.
* Got some input from ConsenSys on our thoughts so far.

### 2015-09-16
* Mandatory writing seminar.
* Read through the relevant sections of Ekblad's master's thesis.
  * It is not clear whether Core or STG is the optimal language to use as a basis for the code generation. (Ekblad chose STG) Core is lazy, which is hard to implement, but on the other hand STG might be too low-level. We will probably have to study Core, STG and LLL/EVM more closely to identify the better choice.
  *  We don't yet understand Ekblad's distinction between different function applications, and whether this is relevant for us.
  * Good specification of the project, metrics of success and limitations. Everything is not directly relevant but there is a lot of inspiration to be gathered for sure.
  * Do we need an RTS as well?
  * Some of the problems noted in Ekblad's thesis probably carries over to our work and should be considered during decision making:
    * GHC's assumptions on the machine running the final code
    * Redundant low-level operations; many operations already exist in the target language

### 2015-09-15
* Found out that GHC's QuasiQuotation-extension could be used to give users of an EDSL a reasonable syntax (instead of using TemplateHaskell). However, this would include writing our own parser for the language.
* Found out that Anton Ekblad, PhD-student at Chalmers, took the same approach as we're leaning towards in his master's thesis (using the GHC API and then implementing code generation), where he compiled Haskell to JavaScript. We should have a lot of insights to gain from studying his work.

### 2015-09-14
* Continued investigating EDSL-approach. In order to give users decent syntax for e.g. function definition, we will have to use Template Haskell to transform the AST:s of Haskell-expressions into our representation of the EDSL, which can then be translated to a target language. *Or* we could just use TH to go Haskell -> target language.
* Compiled approach seems more promising, since GHC Core is a much smaller language than Haskell, so it should be easier to translate into almost any target language.
* Continued looking into GHC and extcore for compilation. GHC has removed support for dumping core files in more recent versions - currently using version 7.6.3 for compatability. Set up Dockerfile based on GHC Dev machine (with GHC changed from 7.8.3 to 7.6.3), which compiles GHC fine. Found a Core-to-JS project in early stages called glomm that we survey for inspiration. Some work with setting up environment and dependencies. Got 7 out of 13 tests running - strings not working.

### 2015-09-11
* Set up project web page, trello board, calendar etc.
* decided to focus on Haskell as a base for the language
* Started parallell minimal implementation of EDSL and compiler.
* Investigated compiler approach. We will not write our own parser/lexer from scratch. Currently investigating the GHC API and toolchain. The road from Haskell source to binary looks roughly like follows:

  `[Parse tree] -Desugar-> [Core] -STGify-> [STG] -CodeGen-> C-- -Backend-> [LLVM/C/Native code]`

  Core is a minimal reduced representatino of the Haskell source based on System FC (an extended typed lambda calculus).
  STG (Spineless Tagless G-machine) is a functional, low-level language that work directly with an internal representation of a stack, a heap and registers. 
  C-- is a portable assembly language.

  Since Haskell has a lot of syntactic sugar and other high-level constructs, it would be beneficial to work with something more minimal. C-- and STG are both a bit too close to machine code to be compiled to LLL. Using the GHC API to compile to Core and then trnsform that to LLL seems like the best alternative if we are to take the compiler approach. We spent some time reading up on GHC, STG and Core and the native code generation, as well as trying to get some code to run. Thee is a library called extcore for working with Core files - unfortunately it doesn’t compile with the most recent stable version of GHC. We will try to see if we can get this working.
* Investigated EDSL approach. Made a small stab at a shallow embedding but am having a hard time figuring out how to deal with function arguments and other language features.
