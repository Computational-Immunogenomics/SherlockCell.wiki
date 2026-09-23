# SherlockCell: Nextflow pipeline for malignant cell identification from tumor scRNA-seq data

<br>


<p align="center">
  <img width="650" height="232" alt="pipeline_sherlockimage" src="https://github.com/user-attachments/assets/22afc4e7-466b-4144-8141-34b21c0f3995" />
</p>

<br>


SherlockCell is a nextflow pipeline for identifying malignant cells based on their copy number variation (CNV) profiles and tumor heterogeneity features. It is built on [SwiftCNV](https://github.com/Computational-Immunogenomics/SwiftCNV), a fast and scalable Python implementation of the original InferCNV algorithm extended with additional features. 

The pipeline comprises 3 different modules:

1. An automatic malignant cell classification using the [SCF classifier](https://github.com/Patchouli-M/SequencingCancerFinder) to define reference and query cells for SwitfCNV.  
2. CNV detection with SwiftCNV.
3. Malignant classification step.

The first module combines the results from a malignant cell classifier, the original cell labels and the sample type to create the reference and query annotations needed for CNV inference, which is performed using SwiftCNV. During the final malignant classification step three different malignancy scores are calculated from the CNV matrix to generate an initial classification, which is later refined based on transcriptional features using a KNN algorithm. For a more detailed explanation of the logic behind the classification read [[Malignant Classification Logic]].
