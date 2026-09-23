SherlockCell is a Nextflow pipeline whose parameters are configured through a samplesheet and a general configuration file.

### Samplesheet file
The input parameters for SherlockCell are passed through a samplesheet TSV file containing these fields:

| dataset | adata_path | outdir | cell_origin | cell_type_key | sample_key | sample_type_key | embedding_key | exlude_from_reference
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| dataset_name | /&#8288;path/&#8288;to/&#8288;adata.h5ad | /&#8288;path/&#8288;to/&#8288;outdir |T_cells,&nbsp;Macrophages| cell_type | sample | sample_type | X_pca | Hepatocytes |

In the `cell_origin` field it is important to include Malignant cells if they are present in the annotation, so they are included as query for SwiftCNV. The `sample_type_key` is and adata.obs column where the type of sample has to be specified as 'tumor' or 'normal'.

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