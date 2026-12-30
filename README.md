# Sequence Annotation Pipeline

A 6-step workflow for gene or protein sequence annotation.

## Workflow
1. **Sequence retrieval**: paste FASTA or load a `.fasta`/`.txt` file.
2. **Quality analysis**: detects DNA vs protein, computes length, GC%, ambiguous residue %, longest ORF.
3. **Filtering**: minimum length and maximum ambiguous % thresholds.
4. **Homology search**: opens NCBI BLAST (`blastx` for DNA / `blastp` for protein) against Swiss-Prot, or use the included Biopython script to run BLAST and save `hits.csv`.
5. **Functional annotation**: filters hits by max E-value, min identity %, min coverage %; classifies functional category and confidence.
6. **Biological interpretation**: generates a summary report with limitations.

## Usage
Open `sequence_annotation_pipeline.html` in any browser. No installation needed.

## Biopython script (steps 1–4)
Included inside the HTML (`Copy script` button) — uses `Bio.Entrez`, `Bio.SeqIO`, and `Bio.Blast` to fetch a sequence and run `qblast` against Swiss-Prot, saving results to `hits.csv`.

## Note
Front-end HTML/JS was built with AI assistance (Google AI Studio / Claude) and validated on the preproinsulin example; the workflow logic and Biopython script were reviewed and tested manually.
