Sherlock cells outputs many files for each step of the classification:

### scf_classif
The pipeline will output a CSV file with a cell_name column and a predict column where 1 for Malignant and 0 Normal cells.

* dataset_scf.csv

### swiftCNV
The output for SwiftCNV is described in detail on its [documentation](https://github.com/Computational-Immunogenomics/SwiftCNV). Briefly:

* `cnv_scores.npz`: compressed matrix (cells x genes) containing the CNV values.
* `cell_order.tsv.gz`: file containing cell barcodes, reference status and sample_id if provided.
* `gene_order.tsv.gz`: file containing gene metadata.
* `swiftcnv.log`: file containing the log of each SwiftCNV step.
* `dataset_query_cell_props.png`: boxplot showing the proportion of cells per cell type that are included in the query group.
* `cell_annotations_dataset.tsv` : file with specifying the reference and query group for SwiftCNV.

### malignant_classif
This folder contains the results of the malignant classification and the reports.

* `dataset_classif.h5ad` : anndata object with the results of the classification
* `boxplots_cnv_chrArms.pdf` : boxplots showing the distribution of the CNV values per chromosome arm for the reference and query groups of each sample.
* `CNV_heatmap.png` : heatmap showing the mean CNV values of each chromosome arm per sample.
* `CNV_heatmaps_samples.pdf` : report showing the CNV heatmap with side annotations for cell types and classification steps for each sample.
* `reannot_metrics_plots.pdf` : report showing the classification metrics in the UMAP embeddings as well as scores distributions for each sample.



