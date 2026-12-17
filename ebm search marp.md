---
marp: false
paginate: false
theme: default
headingDivider: 1
style: |
  table {
    width: 100%;
    display: table;
  }
  .columns { display: flex; gap: 24px; }
  .column { flex: 1; min-width: 0; }
---

# Finding the Evidence
## Professor Ashraf Nabhan

# Bibliographic databases for medical journals

| Database | Provider  | Platform         |
|:---------|:----------|:-----------------|
| MEDLINE  | NLM       | PubMed           |
| MEDLINE  | Clarivate | Web of Science   |
| Embase  | Elsevier | embase.com   |
| CENTRAL  | Wiley     | Cochrane Library |


# DB, explained

-   consists of a 2D table

    -   rows: records

    -   columns: fields (each field = a specific type of data)

        -   Fields may contain either free or controlled data

# MEDLINE

| Field      | tag    | Category |
|:-----------|:-------|:---------|
| Abstract   | ` ab` | Free Text |
| MeSH terms | ` mh` | indexed subject headings |

# Embase

| Field      | tag    | Category |
|:-----------|:-------|:---------|
| Abstract   | ` ab` | Free Text |
| Index terms | ` de` | indexed subject headings |

# Other databases

- subject specific: e.g., CINAAL, ERIC
- regional: LILACS

# Developing a search strategy
## Concepts and terms

-   Concepts
    -   Population
    -   Intervention
    -   Study design: search filter for RCTs
-   Terms are synonyms for each concept
    -   ask a subject expert or browse the mesh database

# Population example

- concept is Hypertension
- possible search terms in free text fields: 
    - 'acute hypertension' OR 
    - 'arterial hypertension' OR 
    - 'high blood pressure' OR 
    - 'hypertensive disease' OR 
    - 'systemic hypertension' OR 
    - 'hypertension'

# Intervention example

- concept is losartan
- possible search terms in free text fields:
    - entrizen
    - lavestra
    - lorista
    - losartan

# Structure

-   Line by line format
    -   Each line = one term in one specific field
    -   Must search in both free and controlled fields
-   Boolean operators
    -   use OR to combine synonyms
    -   use AND to combine concepts


# Errors

-   An analysis of published SRs found that 91% of searches contained at least one search error.
-   Errors included
    -   spelling errors
    -   the omission of spelling variants and truncations
    -   the use of incorrect Boolean operators and line numbers
    -   inadequate translation of the search strategy for different databases
    -   misuse of controlled vocabulary and free-text terms
    -   redundancy in search terms

# Omitting field tags
## Why ignorants do it

- The assume it is the most sensitive option.
- Unfamiliarity with field syntax ([tiab], [mh], .ti,ab., /exp, :ti,ab,kw).
- Copying a strategy from one platform to another and losing the tags in translation.
- Belief that broader is always safer, without checking what "all fields" actually includes.

# How it misleads

1- Lack of Precision (noise)
2- Unpredictable Automatic Mapping
    - Recall losses (lowers sensitivity)
    - Loss of reproducibility
    - Uncontrolled bias

# The gold standard

-  Evidence-synthesis standards explicitly advise against searching "All Fields" and require the use of specific bibliographic fields.
    - Cochrane
    - JBI
    - PRISMA-S

# Peer review

-   DB name, stating the platform for each
-   Full search strategy for each DB, copy-paste exactly as run
-   Limits and restrictions (e.g., language, study design)
-   Boolean and proximity operators
-   Subject headings
-   Text word searching
-   Synonyms, related terms, variant spellings, truncation and wildcards

# An epidemic

-   In an era of perverse academic incentives, the publication of ***redundant***, ***flawed***, or ***misleading*** synthesis of evidence
    -   has reached epidemic proportions
    -   is a major threat to
        -   credible science
        -   quality healthcare

# Good luck
## Assignment

- Write a search for studies that would answer the following question
    - For adults with low back pain, does paracetamol compared with placebo, improve quality of life?
- Cheating or AI = Misconduct = Failure