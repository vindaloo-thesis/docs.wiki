* Specify invariants on (parts of) the state.
* Specify pre- and postconditions on functions.
* Use dependent types to model the state and constrain it in functions.
* Specify the state of the contract with special syntax (just sugar), in order to
  1. allow devs to omit it from their function types.
  2. enforce one state per contract.
* Distinguish between constant parameters and state. Example: multisig: `[allowedSigners]` and `#minSigners` should be able to set as a constant in the init-function/constructor.
