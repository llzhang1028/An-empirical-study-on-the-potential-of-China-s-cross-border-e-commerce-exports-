Replication Package (files extracted directly from the submitted manuscript)

This ZIP is generated from the manuscript tables to help you assemble a journal-compliant data/materials archive quickly.

Included
- metadata/codebook.xlsx
  - Indicator list and stated sources (from the manuscript’s CBECI construction table)
  - Variable list with descriptive statistics (from the manuscript’s descriptive table)
- results/tables_from_manuscript/
  - CSV exports of each manuscript table (PCA diagnostics, unit-root/CD tests, VIF, model estimates, etc.)
  - tables_from_manuscript.xlsx (same content as one workbook)
- data/derived_from_manuscript/
  - cbeci_index_by_country_year.csv (CBECI series reported in the manuscript table)
- manuscript/
  - The submitted manuscript (track-changes) and the point-by-point response file

Not included (required to meet the journal’s data/materials policy)
- The cleaned regression dataset used for estimation (panel with all variables used in models)
- The raw/source data files (or stable links + extraction dates/versions)
- The code/scripts that construct the dataset, CBECI (PCA), and reproduce tables/figures

Why not included
These items are not contained in the manuscript document and cannot be recreated faithfully without the authors’ original data/code. Generating them without your real inputs would risk producing incorrect datasets and non-reproducible results.

How to finish this package for submission
Add your real:
- data/analysis_panel.(dta|csv)
- code/00_build_panel.do (or .R/.py)
- code/01_run_models.do (or .R/.py)
- docs/README.md with run instructions
Then re-zip and upload, or deposit to Zenodo/OSF/Figshare and share the DOI.

