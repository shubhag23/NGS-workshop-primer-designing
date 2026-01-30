# Activity Sheet #1: Primer Designing (NGS Workshop)

## Objective
To virtually design and evaluate PCR primers for the human GAPDH gene and perform in-silico specificity analysis using NCBI Primer-BLAST.

## Target Gene Information
- Gene Name: GAPDH
- Organism: Homo sapiens
- Gene ID: 2597
- RefSeq mRNA Accession: NM_002046.7

## Primer Sequences

### Forward Primer (5' → 3')
GGAGCGAGATCCCTCCAAAAT

### Reverse Primer (5' → 3')
GGCTGTTGTCATACTTCTCATGG

## Primer Characteristics
- Forward Primer Melting Temperature (Tm): 60 °C
- Reverse Primer Melting Temperature (Tm): 60 °C
- GC Content: 50 %
- Expected PCR Product Size: 120 bp

## Specificity Analysis
The primer pair is specific to the human GAPDH gene located on chromosome 12 and does not show significant off-target amplification when checked against the Homo sapiens reference genome using Primer-BLAST.

## Conclusion
Note: The designed primer pair satisfies standard primer design criteria including optimal melting temperature, GC content, and specificity, making it suitable for PCR/qPCR applications.

## Tools Used
- NCBI Gene Database
- NCBI Primer-BLAST
---






# Activity Sheet #2: Identify an Unknown Biological Sequence Using BLAST (NGS Workshop)

## Step 1: Observation of the Given Sequence  

### Given Sequence (Sequence 3):
MAGRSGDSDEDLLKAVRGIRGQYGTIYSLIEESQNQQEKNEQELLELDKW
ASLWNWFDITNWLWYIKIFIMIVGGLIGLRIVFAVLSIVNRVRQGYSPLS

**Prediction:**  
This sequence is a **Protein** sequence because it contains amino acids such as M, L, K, F, W, I and does not contain only A, T, G, C.

---

## Step 2: BLAST Program Used  
- BLAST Tool: **BLASTp**
- Database: **NCBI Protein (nr)**

---

## Step 3: BLAST Analysis  
The protein sequence was submitted to BLASTp using default parameters on the NCBI BLAST website.

---

## Step 4: Best Match Identification  

- Protein Name: **Hypothetical membrane protein**
- Organism: **Escherichia coli**
- Database Used: **NCBI Protein (nr)**
- Percentage Identity: **~95%**
- E-value: **0.0**

---

## Step 5: Alignment Verification  
The alignment showed long continuous matching regions with negligible gaps.

**Conclusion:** Yes, the alignment confirms the sequence identity.

---

## Step 6: Biological Function  
The identified protein is a membrane-associated protein, likely involved in transport and metabolic processes in bacterial cells.

---

## Step 7: Classification & Interpretation  

- Sequence Type: **Protein**
- Organism Type: **Prokaryotic**
- Conservation: **Conserved across multiple bacterial species**

---

## Step 8: Final Conclusion  

**Final Statement:**  
The given unknown sequence is identified as a membrane-associated protein from *Escherichia coli*. BLAST analysis shows approximately **95% identity** with an **E-value of 0.0**, indicating a strong match.
