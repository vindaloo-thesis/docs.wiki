* Use something similar to ioe_run (Idris-dev/test/effects002/test025.idr) to have a cleanup/error handler
* If we enforce not leaking ether: all transactions have to add up with input. Add a "save eth" function that is essentially a no-op but makes the compiler happy. Any ether stuck in the contract has to be explicitly expressed. Maybe offer a variant that enforces this and one that doesn't.
* Specify invariants on (parts of) the state.
* Specify pre- and postconditions on functions.
* Use dependent types to model the state and constrain it in functions.
* Specify the state of the contract with special syntax (just sugar), in order to
  1. allow devs to omit it from their function types.
  2. enforce one state per contract.
* Distinguish between constant parameters and state. Example: multisig: `[allowedSigners]` and `#minSigners` should be able to set as a constant in the init-function/constructor.
* Should pure functions be exportable? Yes probably, why not? If so, all ether should be sent back automatically.