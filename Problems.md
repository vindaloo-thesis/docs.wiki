# Common problems when writing smart contracts

## Leaking money in corner cases

**Source**:https://eprint.iacr.org/2015/460.pdf

Example of logical error in encoding state machine. Money disappearing in the void in cases not taken into consideration.

Obvious solution: Dependent types

Example: RPS: Third player joins, money lost. Player sends excessive amount.

## Sending input in cleartext when it should be encrypted

**Source**:https://eprint.iacr.org/2015/460.pdf

Can use commitments. Maybe introduce a type class for "publicly available" that has to be derived in order for value to be used in parameters and stored in cleartext?

## Gas depletion handling

**Source**:https://eprint.iacr.org/2015/460.pdf

Make sure to catch depletion in subcontracts

##
