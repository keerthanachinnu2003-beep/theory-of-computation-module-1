# Module 1 – Practice Quiz
## Theory of Computation

**Instructions:** Answer all questions. Each question carries one mark. Attempt the quiz before opening the answer key.

### Section A – Multiple Choice Questions

1. Which best defines an alphabet?
   - A. A finite, non-empty set of symbols
   - B. A collection of complete sentences
   - C. An infinite sequence of strings
   - D. A set containing only accepted strings

2. What is the length of `ε`?
   - A. 1
   - B. 0
   - C. 2
   - D. Undefined

3. If `x = 10` and `y = 01`, what is `xy`?
   - A. `0110`
   - B. `1001`
   - C. `1010`
   - D. `0101`

4. Which notation represents all finite strings over an alphabet, including `ε`?
   - A. `Σ+`
   - B. `Σ*`
   - C. `∅`
   - D. `{ε}`

5. Which statement about concatenation is correct?
   - A. It is always commutative.
   - B. It is not associative.
   - C. It is associative but not generally commutative.
   - D. It removes repeated symbols.

6. In a DFA, for every state and input symbol, there must be:
   - A. Exactly one next state
   - B. At least two next states
   - C. No next state
   - D. Any number of next states

7. The transition function of a DFA is:
   - A. `δ: Q × Σ → Q`
   - B. `δ: Q → Σ`
   - C. `δ: Σ → 2^Q`
   - D. `δ: Q × Q → Σ`

8. In an NFA, a state-symbol pair may lead to:
   - A. Exactly one state only
   - B. Zero, one or multiple states
   - C. Only a final state
   - D. Only the initial state

9. When is an input accepted by an NFA?
   - A. When every possible path ends in a final state
   - B. When at least one complete path ends in a final state
   - C. When every alphabet symbol appears
   - D. When the machine returns to its initial state

10. DFA and NFA are equivalent because:
    - A. They always have the same number of states.
    - B. They use identical transition tables.
    - C. They recognize the same class of languages.
    - D. Both require multiple initial states.

11. Which is a right-linear production?
    - A. `A → aB`
    - B. `A → BaC`
    - C. `A → BCa`
    - D. `A → aBb`

12. A regular grammar generates:
    - A. Only finite languages
    - B. Regular languages
    - C. Only context-sensitive languages
    - D. Only the empty language

13. Accepting states are commonly represented by:
    - A. Squares
    - B. Double circles
    - C. Dashed lines
    - D. Unlabelled arrows

14. In subset construction, a DFA state represents:
    - A. One input symbol
    - B. A set of NFA states
    - C. A production rule
    - D. A string length

15. Which statement is correct?
    - A. Every regular grammar has an equivalent finite automaton.
    - B. A regular grammar cannot generate strings.
    - C. DFA recognizes more languages than NFA.
    - D. NFA recognizes only finite languages.

### Section B – True or False

16. The empty string contains no symbols.
17. `Σ+` includes the empty string.
18. In general, `xy` and `yx` may be different.
19. A DFA may have two next states for the same state and input symbol.
20. Every language recognized by an NFA can be recognized by some DFA.
21. A regular grammar and a finite automaton can describe the same regular language.
22. The empty language and `{ε}` are identical.
23. A DFA determines acceptance from the state reached after the complete input is read.

### Section C – Short Answer

24. Define a formal language.
25. Differentiate between an alphabet and a string.
26. Define a DFA using its five-tuple representation.
27. State two differences between DFA and NFA.
28. What is a regular grammar?
29. Explain the basic idea behind subset construction.
30. State the relationship between regular grammars and finite automata.
