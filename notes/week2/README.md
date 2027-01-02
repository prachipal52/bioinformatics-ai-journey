Week2 folder contains the notes made during week 2

**One-line takeaways** 

**Day 1**

Needleman-Wunsch finds the optimal end-to-end alignment via dynamic programming, and comparing my manual +1/-1/-1 matrix (Score: 0) to EMBOSS Needle (Score: 6.0) showed how EDNAFULL, affine gap penalties, and free end gaps dramatically change the final alignment.

**Day 2**

Protein alignment relies on log-odds substitution matrices to reward biologically similar amino acid swaps over flat scoring, making BLOSUM62 the balanced real-data default (with BLOSUM80 for close sequences, BLOSUM45 for distant ones, and opposite numbering to PAM).
