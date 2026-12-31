# Bandit: Level 11 → 21

## Level 11 → 12
- Goal: Find the password but uppercase and lower case have been rotated by 13 positions.
- Commands used: `cat`, `tr`.
- Approach: use `cat` read the file, `|` send the result for `tr` to change the word.
- What I learned: ROT13 is a simple substitution cipher that shifts each letter by 13 positions, so applying it twice returns the original text. `tr` translates characters from one set to another, so `tr 'A-Za-z' 'N-ZA-Mn-za-m'` decodes it. This is encoding, not real encryption, because anyone can reverse it without a key.

## Level 12 → 13 
- Goal: 
- Commands used:
- Approach: 
- What I learned:
