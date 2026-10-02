SherlockCell is a Nextflow pipeline whose parameters are configured through a samplesheet and a general configuration file.

### Samplesheet file
The input parameters for SherlockCell are passed through a samplesheet TSV file containing these fields:

| dataset | adata_path | outdir | cell_origin | cell_type_key | sample_key | sample_type_key | embedding_key | exlude_from_reference | counts_in_X  
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| dataset_name | /&#8288;path/&#8288;to/&#8288;adata.h5ad | /&#8288;path/&#8288;to/&#8288;outdir |T_cells,&nbsp;Macrophages| cell_type | sample | sample_type | X_pca | Hepatocytes | true |

* `dataset` specifies the prefix that will be added to output filenames.
* `adata_path` is the path to the h5ad object.
* `outdir` is the directory where the '**reannots_results**' folder containing the results will be created.
* `cell_origin` serve to indicate the tumor cell type of origin. It is important to include Malignant cells in case they are present in the annotation, so they are included as query for SwiftCNV. 
* `cell_type_key` is an adata.obs column containing the cell type annotation.
* `sample_key` is an adata.obs column defining sample names.
* `sample_type_key` is an adata.obs column where the type of sample has to be specified as '**tumor**' or '**normal**'.
* `embedding_key` is an adata.obsm key where an embedding based on transcriptomic features has to be specified.
* `exlude_from_reference` specifies the cell types that should be excluded from the SwiftCNV reference group.
* `counts_in_X` accepts true/false values and serves to specify whether raw counts are stored in the main X matrix or in a layer called '**counts**'.

### Config file
Some parameters can also be set as default in the config file. Moreover, the parameters for SwiftCNV can be defined from here as well.

```
params {
    samplesheet = "/path/to/samplesheet.tsv"

    sample_key    = "sample"   
    cell_type_key = "cell_type"
    sample_type_key = "sample_type"

    swiftCNV {
        gene_annots  = "/path/to/gencode.v44.annotation.gtf.gz"
        HMM = false
        plot_cnv = true
        sex_chr = false
        cutoff = 0.1
    }
}

```