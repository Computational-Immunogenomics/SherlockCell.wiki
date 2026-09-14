### Samplesheet file
The input parameters for SherlockCell are passed throught a samplesheet TSV file containing these fields:

| dataset | adata_path | outdir | cell_origin | cell_type_key | sample_key | sample_type_key |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| <span style="white-space: nowrap;">datase_name</span> | <span style="white-space: nowrap;">/path/to/adata.h5ad</span> | <span style="white-space: nowrap;">/path/to/outdir</span> | <span style="white-space: nowrap;">T-cells, Macrophages</span> | cell_type | sample | sample_type |

Moreover, some parameters can be set as default in the config file. The parameters for SwiftCNV can also be set from here.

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