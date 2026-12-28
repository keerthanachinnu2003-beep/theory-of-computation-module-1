# Module 1 – Quiz Answer Key

## Section A – Multiple Choice

| Question | Answer | Explanation |
|---:|:---:|---|
| 1 | A | An alphabet is a finite, non-empty set of symbols. |
| 2 | B | The empty string has length zero. |
| 3 | B | `xy` is `10` followed by `01`, giving `1001`. |
| 4 | B | `Σ*` includes all finite strings, including `ε`. |
| 5 | C | Concatenation is associative but generally not commutative. |
| 6 | A | A DFA has exactly one transition for each state-symbol pair. |
| 7 | A | The DFA transition function maps a state and symbol to one state. |
| 8 | B | An NFA transition returns a set of zero or more states. |
| 9 | B | One accepting complete computation path is sufficient. |
| 10 | C | DFA and NFA recognize exactly the regular languages. |
| 11 | A | `A → aB` is right-linear. |
| 12 | B | Regular grammars generate regular languages. |
| 13 | B | Accepting states are drawn with double circles. |
| 14 | B | Each DFA state in subset construction represents a set of NFA states. |
| 15 | A | Regular grammars and finite automata have equivalent expressive power. |

## Section B – True or False

| Question | Answer | Explanation |
|---:|---|---|
| 16 | True | The empty string contains zero symbols. |
| 17 | False | `Σ+` contains non-empty strings only. |
| 18 | True | Concatenation is not generally commutative. |
| 19 | False | A DFA must have exactly one next state for each state-symbol pair. |
| 20 | True | Every NFA has an equivalent DFA. |
| 21 | True | Both represent regular languages. |
| 22 | False | `∅` contains no strings; `{ε}` contains one string. |
| 23 | True | Acceptance is determined after the complete input has been processed. |

## Section C – Suggested Answers

**24. Formal language:** A set of strings formed from a specified alphabet.

**25. Alphabet and string:** An alphabet is a finite, non-empty set of symbols. A string is a finite sequence of symbols selected from that alphabet.

**26. DFA:** `M = (Q, Σ, δ, q₀, F)`, where `Q` is the set of states, `Σ` is the input alphabet, `δ` is the transition function, `q₀` is the initial state and `F` is the set of final states.

**27. Two differences:** A DFA has exactly one next state for each state-symbol pair, while an NFA may have zero, one or multiple next states. A DFA follows one computation path, while an NFA may have multiple possible paths.

**28. Regular grammar:** A grammar whose productions consistently follow a right-linear or left-linear form and which generates a regular language.

**29. Subset construction:** Each state of the equivalent DFA represents a set of NFA states. Transitions are calculated by finding all NFA states reachable from the current set on an input symbol.

**30. RG and finite automata:** Every regular grammar has an equivalent finite automaton, and every finite automaton has an equivalent regular grammar. Both describe regular languages.
