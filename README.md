# TP53 Tumor Suppressor Mutation Analysis

An exploratory bioinformatics project analyzing **4,073 reported *TP53* genetic variants** retrieved from the **NCBI ClinVar** database using Python in Google Colab.

![TP53 Mutation Summary](tp53_mutation_summary.png)

## Key Insights
- **Dominant Mutation Type:** Missense variants accounted for **1,529** (~37.5%) of reported variants, followed by frameshift (669), intronic (648), and synonymous (517) variants.
- **Clinical Significance:** **1,242** variants (~30.5%) were classified as Pathogenic/Likely Pathogenic, **1,172** (~28.8%) as Benign/Likely Benign, and **992** (~24.4%) as Variants of Uncertain Significance (VUS).

## Tools Used
- **Data Source:** NCBI ClinVar (`TP53`)
- **Analysis & Visualization:** Python, `pandas`, `matplotlib`, `seaborn`
- **Environment:** Google Colab
## Note on Data Cleaning
- The raw tab-delimited ClinVar file triggered a column-shift issue when loaded in `pandas` (the `Name` column was read as the row index). Resolved this by passing `index_col=False` to `pd.read_csv()` before filtering and grouping the variants.
