SherlockCell is a Nextflow pipeline whose parameters are controlled from a samplesheet file a general config file.

### Samplesheet file
The input parameters for SherlockCell are passed through a samplesheet TSV file containing these fields:

| dataset | adata_path | outdir | cell_origin | cell_type_key | sample_key | sample_type_key | embedding_key | exlude_from_reference
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| <span style="white-space: nowrap;">datase_name</span> | <span style="white-space: nowrap;">/path/to/adata.h5ad</span> | <span style="white-space: nowrap;">/path/to/outdir</span> | <span style="white-space: nowrap;">T-cells, Macrophages</span> | cell_type | sample | sample_type | X_pca | Hepatocytes |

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
        sex_chr = true
        cutoff = 0.1
    }
}

```