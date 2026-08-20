# Computational Biology - Database Practice & Notes

This repository is a working collection of hands-on exercises, guides, and reports built around the major public **bioinformatics and biomedical databases**. It exists as a learning and reference archive: each task walks through *how* to search a specific database, *what* the fields returned actually mean, and *why* one entry is the correct answer over another (e.g. reviewed vs. unreviewed UniProt entries, or MeSH-restricted PubMed queries).

If you are new to bioinformatics databases, this repo is meant to be read top-to-bottom as a mini-course: PubMed/MeSH for literature search → UniProt for protein data → NCBI for sequence/genomic data.

## What's inside

```
Computational_biology/
├── Databases/
│   ├── MeSH/          → PubMed literature search using MeSH terms
│   ├── NCBI/           → Guide to choosing the right NCBI resource
│   ├── PubMed/          → A full scientific report sourced from PubMed literature
│   ├── PDB/             → Orthologs/paralogs & comparative genomics concepts
│   └── Uniprot/        → Protein entry lookups and annotation walkthroughs
├── LICENSE
└── README.md
```

### Databases/MeSH — PubMed literature search with MeSH terms

**What MeSH is:** MeSH (Medical Subject Headings) is the National Library of Medicine's controlled vocabulary used to index articles in PubMed/MEDLINE. Searching with MeSH terms (instead of free text) captures every article indexed under a concept, regardless of the exact wording the authors used.

**Task_3.docx** walks through a real-world literature search scenario: *"A public health officer wants to find literature on COVID-19 vaccine safety in pregnant women."* It covers:
- Identifying the relevant MeSH terms (`COVID-19`, `COVID-19 Vaccines`, `Pregnancy`, `Drug-Related Side Effects and Adverse Reactions`, etc.)
- Building an advanced Boolean search string combining MeSH terms with `AND`/`OR`, e.g.
  `("COVID-19 Vaccines"[Mesh]) AND "Pregnancy"[Mesh]`
- Comparing result counts across increasingly specific queries to show how each added term narrows the result set
- Using **subheadings** (e.g. `/adverse effects`, `/administration and dosage`) to filter articles about a *specific aspect* of a topic rather than the topic as a whole

**How to use this yourself:**
1. Go to [PubMed](https://pubmed.ncbi.nlm.nih.gov/) and open the search bar.
2. Use the [MeSH Database](https://www.ncbi.nlm.nih.gov/mesh) to look up the correct controlled-vocabulary term for your topic (don't guess — search it first, since MeSH terms are often not the everyday word).
3. Combine terms with field tags: `"Term"[Mesh]`, `"Term/subheading"[Mesh]`, and Boolean operators `AND`, `OR`, `NOT`.
4. Use `[Majr]` to restrict to articles where the term is a *major topic*, and `[Majr:NoExp]` to prevent automatic inclusion of narrower/child terms ("explosion").
5. Read the result count as a sanity check — a sudden drop from thousands to a handful of papers usually means you've over-restricted the query.

### Databases/NCBI — Choosing the right NCBI resource

**NCBI_Resource_Selection_Guide.docx** is a purpose-first reference guide to the NCBI ecosystem, since NCBI hosts dozens of overlapping-sounding databases and the hard part is knowing which one to open. It organizes resources by the question you're trying to answer, for example:

| You want to... | Go to... |
|---|---|
| Retrieve or deposit raw DNA sequence | **GenBank** |
| Search nucleotide sequences across GenBank, RefSeq, TPA, and PDB at once | **Nucleotide Database** |
| Find a manually curated, non-redundant reference sequence for a gene/protein/genome | **RefSeq** |
| Search literature | **PubMed** |
| Look up gene-level information (location, function, aliases) | **Gene** |
| Browse a genome assembly | **Assembly / Genome** |

**How to use this yourself:** when starting any NCBI search, first ask "what kind of object am I looking for — a sequence, a gene record, an assembly, a paper, a variant?" — then use the guide's table to jump directly to the matching resource instead of trial-and-error searching through NCBI's homepage.

### Databases/Uniprot - Protein entry lookups

[UniProt](https://www.uniprot.org/) is the primary reference for protein sequence and functional annotation. **Reviewed (Swiss-Prot)** entries are manually curated and expert-verified; **unreviewed (TrEMBL)** entries are computationally annotated and not yet checked — always prefer a reviewed entry when one exists.

- **Task_4.docx** — Practice distinguishing reviewed vs. unreviewed entries. Given a long list of candidate accession numbers for **Haemoglobin (Human)** and **GPR40 (Mouse)**, it sorts out which accessions correspond to the correct, curated entries.
- **Task_5.docx / Task_5_Hemoglobin.docx** — Full structured protein data-sheets, extracted directly from UniProt entries, covering:
  - **Identity** — accession, entry name, review status, recommended name, gene, organism
  - **Function** — biological role, enzymatic activity, cofactor requirements
  - **Location** — subcellular localization, signal peptide, membrane association
  - **Sequence** — length, completeness, isoforms, notable features
  - **Structure** — PDB availability, experimental vs. predicted structures, resolved regions
  - **Domains** — domain composition, protein family, conserved regions
  - **Variants** — known disease-associated variants and their functional impact

  Worked examples include **Haemoglobin subunit alpha** (accession `P69905`, entry `HBA_HUMAN`) and the **Progesterone Receptor** (accession `P06401`, entry `PRGR_HUMAN`).

**How to use this yourself:**
1. Search [uniprot.org](https://www.uniprot.org/) by protein or gene name.
2. Filter results by organism, then filter by **reviewed = true** to land on the authoritative Swiss-Prot entry.
3. Open the entry and read through the same sections used above (Function, Subcellular Location, Sequence, Structure, Family & Domains, Variants) — this is the standard way to characterize any protein of interest before further analysis (e.g. before docking, structure prediction, or variant interpretation).

### Databases/PubMed — Full scientific report

**Insulin_Scientific_Report.docx** is a complete literature-review-style report on **insulin**, written using sources found via PubMed. It covers:
- Discovery history (Banting, Best, Macleod, Collip — 1921–1922)
- Molecular structure and biosynthesis (proinsulin processing, β-cell packaging)
- Mechanism of glucose sensing and insulin secretion
- Insulin receptor signalling cascade
- Clinical use of insulin and engineered analogues in diabetes management

This doubles as a template for how to structure a literature-based scientific report: Abstract → Introduction → Structure/Mechanism → Clinical Significance → References, all traceable back to PubMed-indexed sources.

### Databases/PDB — orthologs, paralogs, and comparative genomics concepts

**Task_6.docx** covers the distinction between **orthologs** and **paralogs**, using PubMed and the NCBI Books section as sources:
- **Orthologs** — genes in different species that diverged after a *speciation* event (they descend from the same ancestral gene, split when the species split).
- **Paralogs** — genes that diverged after a *gene duplication* event within the same lineage.
- **Homologs** — the umbrella term covering both; any genes sharing common ancestry.

The task walks through the classic example: an ancestral gene duplicates into `Gene 1a` and `Gene 1b`, then the ancestral species splits into two species. `Gene 1a` in species one and `Gene 1a` in species two are orthologs of each other; `Gene 1a` and `Gene 1b` (whether in the same or different species) are paralogs.

**How to use this yourself:** this distinction matters whenever you're inferring gene function by similarity — orthologs are far more likely to retain the same function across species (useful for model-organism studies), while paralogs often diverge in function after duplication. NCBI's [BLAST evolution workshop materials](https://www.nlm.nih.gov/ncbi/workshops/2023-08_BLAST_evol/ortho_para.html) and the [NCBI Books](https://www.ncbi.nlm.nih.gov/books/) section are good starting points for background reading before running a BLAST comparison across species.

Future exercises using the [RCSB Protein Data Bank](https://www.rcsb.org/) itself (structure retrieval, PDB file interpretation, visualizing structures in PyMOL/ChimeraX) may also land in this folder.

## Quick-reference: which database do I need?

| Need | Database | Link |
|---|---|---|
| Find published literature on a topic | PubMed (+ MeSH for precision) | https://pubmed.ncbi.nlm.nih.gov/ |
| Look up a controlled-vocabulary search term | MeSH | https://www.ncbi.nlm.nih.gov/mesh |
| Get a protein's sequence, function, domains, variants | UniProt | https://www.uniprot.org/ |
| Get a gene record, nucleotide sequence, genome assembly | NCBI (see the resource guide) | https://www.ncbi.nlm.nih.gov/ |
| Get a 3D protein structure | PDB | https://www.rcsb.org/ |

## Notes

- All `.docx` files are self-contained task write-ups — open them directly in Word/LibreOffice/Google Docs.
- `.DS_Store` and Microsoft Office lock files (`~$*`) are excluded via `.gitignore` and should never be committed.
- This repo will keep growing as more database tasks (PDB, additional UniProt entries, further NCBI/PubMed exercises) are added.
