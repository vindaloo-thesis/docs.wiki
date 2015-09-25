Up until now, we have focused a lot of our preliminary research on implementation. The goal has been a working compiler with the thesis describing our implementation and its development and design choices. Most of our concerns have been    with the challenges with and different ways of implementation.
Prasad proposed a shift of focus to language design by iteration: Design a dozen or so example programs/test cases and write their equivalents in LLL. By doing this we will gain a better understanding of what can and can't be done and we   have something that could be the base of a thesis even if we have trouble getting a working implementation of a compiler done. We agreed that this is sensible.
We could formulate properties of example programs and prove that these properties hold for the programs both when expressed in LLL and Vindaloo.
Some properties can be proved with temporal logic. Either: Prove stuff using temporal logic, or: Prove some other stuff and say "outside of scope, can be implemented using temporal logic" if we identify something of interest.


Look at the "Lessons and insights from a cryptopcurrency lab" paper (https://eprint.iacr.org/2015/460.pdf) and see if any of the problems encountered could be helped by Vindaloo.
Can we see problems more easily in Vindaloo than in LLL?
Make a "Reference design"

Aim for midreport: Stable suite of a dozen or so test cases.

**Possible end goals:**
* Proof system (in Agda?) (Feels like out of scope to us)
* Bunch of examples 
* Some informal proofs
* Complete implementation

Reference for using Agda for concurrency oriented stuff: http://publications.lib.chalmers.se/publication/193433
http://www.brics.dk/RS/96/4/BRICS-RS-96-4.pdf

Either way, we need something that runs to verify our claims.

Prasad will talk to Gerardo shortly to check if he's OK with our path and if he has any feedback.