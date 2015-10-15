1. Illustrate usefulness of Idris to supervisor
  * Exception handling for calling functions (check return 0)
  * Commitment scheme
  * Show idris code illustrating how to avoid edge cases (Ask for advice on Ethereum.idr)

2. Explore how we can solve important problems
  * Model ethereum effects (Three separate effects: Store, {ContractState, Transaction}, Ethereum.
  * Generate accessor/writer functions for store
  * Make sure ether sent/kept is +/- 0. All ether that should be kept should be explicitly stored before returning. 
  * Generating signatures for external functions (ABI type provider)

