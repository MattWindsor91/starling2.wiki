The PVC type system is a static, strong refinement type system based loosely on that of Pascal.

# Primitive types

- `Boolean`: either `True` or `False`, also used as the type of truth values in the starling2 logic.
- `Integer`: arbitrary-precision integer ('bignum').

# Arrays

TBC

# Pointers

TBC

# Records 

TBC

# Refinement types

The syntax `{x : X | P}`, where `x` is an identifier, `X` is a type, and `P` is a predicate expression, denotes a _refinement type_.

The semantics of a refinement type is that the predicates of the types of all variables in scope at a particular triple become part of the invariant of the triple.

# Named types

- `In` (where `n` is 8, 16, 32, or 64): shorthand for `{x : Integer | -Pow(2, n-1) <= x and x < Pow(2, n-1)}`
- `Un` (where `n` is 8, 16, 32, or 64): shorthand for `{x : Integer | 0 <= x and x < Pow(2, n)`
