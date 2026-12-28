# Module 1 – Lecture Notes
## Introduction to Formal Language Theory and Regular Languages

### 1. Formal Language Theory
Formal Language Theory is a branch of computer science that studies languages using mathematical rules. It explains how strings are formed, which strings belong to a language, and how machines recognize strings.

Applications include programming-language syntax, compiler design, pattern matching and communication protocols.

### 2. Alphabet
An **alphabet** is a finite, non-empty set of symbols, usually represented by `Σ`.

Examples:
- `Σ = {0,1}` – binary alphabet.
- `Σ = {a,b}` – alphabet containing `a` and `b`.

An alphabet contains individual symbols, not complete strings.

### 3. Strings
A **string** is a finite sequence of symbols selected from an alphabet.

If `Σ = {a,b}`, examples include `a`, `b`, `ab`, `baa` and `aabb`.

**Empty string (`ε`):** A string containing no symbols. Its length is zero. It is different from the empty language.

**Length:** The number of symbols in a string, written `|w|`.
- If `w = 1011`, then `|w| = 4`.
- `|ε| = 0`.

### 4. Concatenation of Strings
Concatenation means joining strings in sequence.

If `x = 01` and `y = 110`, then `xy = 01110` and `yx = 11001`.

Properties:
1. Associative: `(xy)z = x(yz)`.
2. Identity: `xε = εx = x`.
3. Length: `|xy| = |x| + |y|`.
4. It is not generally commutative: `xy` may differ from `yx`.

**Example:** If `x = ab` and `y = baa`, then `xy = abbaa`, `yx = baaab`, and `|xy| = 5`.

### 5. Languages
A **language** over an alphabet `Σ` is any set of strings formed from symbols in `Σ`.

Examples over `{0,1}`:
- `{0,1,01,10}` – finite language.
- `{0,00,000,0000,...}` – infinite language.
- `{w | w contains an even number of 0s}` – language defined by a property.

Important notation:
- `Σ*`: all finite strings over `Σ`, including `ε`.
- `Σ+`: all non-empty finite strings over `Σ`.
- `∅`: empty language, containing no strings.
- `{ε}`: language containing exactly one string, the empty string.

**Remember:** `∅` and `{ε}` are different.

### 6. Deterministic Finite Automata (DFA)
A **DFA** is a finite-state machine that reads an input string one symbol at a time and follows exactly one transition for each state and input symbol.

A DFA is represented by the five-tuple:

`M = (Q, Σ, δ, q₀, F)`

- `Q`: finite set of states.
- `Σ`: input alphabet.
- `δ`: transition function, `δ: Q × Σ → Q`.
- `q₀`: initial state.
- `F`: set of final/accepting states.

**Characteristics**
- A finite number of states.
- Exactly one initial state.
- Exactly one next state for every state-symbol pair.
- A string is accepted if the machine finishes in a final state after reading the complete input.

**State-diagram notation**
- Circle: state.
- Incoming arrow from nowhere: initial state.
- Double circle: final state.
- Labelled directed arrow: transition.

#### Example: DFA accepting binary strings ending in `1`
Let `Σ = {0,1}`. Use:
- `q0`: input read so far does not end in `1` (initial).
- `q1`: input read so far ends in `1` (final).

| State | Input 0 | Input 1 |
|---|---|---|
| `q0` | `q0` | `q1` |
| `q1` | `q0` | `q1` |

Final state: `{q1}`.

`1` and `101` are accepted; `100` and `ε` are rejected.

**DFA construction approach**
1. Read the language condition.
2. Decide what information about the input must be remembered.
3. Create states representing that information.
4. Mark the initial state.
5. Define every state-symbol transition.
6. Mark accepting states.
7. Test accepted and rejected strings.

*Proof of correctness of DFA construction is not required by this syllabus.*

### 7. Nondeterministic Finite Automata (NFA)
An **NFA** is a finite-state machine in which a state and input symbol may lead to zero, one or multiple possible next states.

It is represented by `M = (Q, Σ, δ, q₀, F)`, with transition function:

`δ: Q × Σ → 2^Q`

Here, `2^Q` is the power set of `Q`, so a transition returns a set of possible states.

**Characteristics**
- A finite set of states and one initial state in the standard definition used here.
- A state-symbol pair may have zero, one or multiple next states.
- A string is accepted if at least one complete computation path ends in a final state after consuming the entire input.

### 8. DFA and NFA Comparison

| Feature | DFA | NFA |
|---|---|---|
| Next state | Exactly one | Zero, one or multiple |
| Transition result | One state | Set of states |
| Computation | One path | Multiple possible paths |
| Acceptance | Its path ends in a final state | At least one complete path ends in a final state |
| Expressive power | Regular languages | Regular languages |

### 9. Equivalence of DFA and NFA
DFA and NFA are equivalent in expressive power: both recognize exactly the regular languages.

- Every DFA can be viewed as an NFA.
- Every NFA has an equivalent DFA.
- The machines may have different numbers of states.

#### Subset construction (NFA to DFA)
The main idea is that each DFA state represents a **set of NFA states**.

Steps:
1. Begin with the set containing the NFA initial state.
2. For each input symbol, find all NFA states reachable from the current set.
3. Treat each new set as a DFA state.
4. Continue until no new sets are produced.
5. Mark each set containing an NFA final state as a DFA final state.

If epsilon transitions are included, epsilon-closure must also be considered.

### 10. Regular Grammar (RG)
A **Regular Grammar** is a grammar whose production rules follow a restricted linear form and generate a regular language.

A grammar is represented by `G = (V, T, P, S)`:
- `V`: variables/non-terminals.
- `T`: terminals.
- `P`: production rules.
- `S`: start symbol.

**Right-linear forms:** `A → aB`, `A → a`, and sometimes `A → ε`.

**Left-linear forms:** `A → Ba`, `A → a`, and sometimes `A → ε`.

A grammar should consistently follow the selected right-linear or left-linear form.

#### Example
Grammar:
- `S → aA`
- `A → bS | b`

Derivations:
- `S ⇒ aA ⇒ ab`
- `S ⇒ aA ⇒ abS ⇒ abaA ⇒ abab`

Terminals: `{a,b}`. Non-terminals: `{S,A}`.

### 11. Equivalence of Regular Grammars and DFA
Regular Grammars and finite automata describe the same class of languages: regular languages.

- Every regular grammar has an equivalent finite automaton.
- Every finite automaton has an equivalent regular grammar.

**Basic idea: right-linear grammar to automaton**
1. Create a state for each non-terminal.
2. Make the start non-terminal the initial state.
3. For `A → aB`, add a transition from state `A` to state `B` labelled `a`.
4. For `A → a`, add a transition on `a` to an accepting state.
5. For `A → ε`, make state `A` accepting.

**Basic idea: automaton to grammar**
1. Create one non-terminal for each state.
2. Use the initial state as the grammar start symbol.
3. For a transition from `A` to `B` on `a`, add `A → aB`.
4. For each accepting state `A`, add `A → ε`.

Follow the grammar convention specified by the instructor when handling epsilon productions and final states.

### 12. Quick Revision Table

| Concept | Key idea |
|---|---|
| Alphabet | Finite, non-empty set of symbols |
| String | Finite sequence of symbols |
| Empty string | `ε`, length zero |
| Concatenation | Joining strings |
| Language | Set of strings over an alphabet |
| DFA | Exactly one next state per state-symbol pair |
| NFA | Zero, one or multiple possible next states |
| DFA–NFA equivalence | Both recognize regular languages |
| Regular Grammar | Grammar with linear production rules |
| RG–DFA equivalence | Both describe regular languages |

### 13. Practice Problems
1. Let `Σ = {a,b}`. Write six strings over `Σ`.
2. Find the length of `abbaab`.
3. If `x = 010` and `y = 11`, find `xy` and `yx`.
4. Explain the difference between `∅` and `{ε}`.
5. Define a DFA using its five components.
6. Construct a DFA over `{0,1}` accepting strings ending in `1`.
7. Explain why an NFA may have multiple possible next states.
8. Compare DFA and NFA.
9. Convert a given NFA into an equivalent DFA using subset construction.
10. Define regular grammar and identify its components.
11. Generate strings using a given regular grammar.
12. Explain the equivalence of regular grammars and finite automata.
