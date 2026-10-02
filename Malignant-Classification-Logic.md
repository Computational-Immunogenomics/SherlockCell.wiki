The algorithm to identify malignant cells begins by identifying hotspot chromosome arms by sample from the chromosome-arm-level CNV matrix (cells x chr. arms). These hotspot arms are used to define malignant and normal reference cells, which are later used to calculate the malignancy scores.

## Hotspot chromosome arm calculation

Hotspot arms are defined as chromosome arms deviating by more than 3 median absolute deviations (MADs) from the reference (normal) group for gains and 2 MADs for losses.


<br>

<figure align="center">
<img width="1033" height="250" alt="heatmap_hotspots" src="https://github.com/user-attachments/assets/0a2cd2a8-5322-4955-ae4c-45a7eae44717" />
<br><br>
  <figcaption><sub><i>Left plot shows the CNV heatmap with signal smoothed by chromosome arms. On the right, a boxplot comparing CNV values by reference and query groups, where hotspot chromosome arms are highlighted in bold.</i></sub></figcaption><br>
</figure>

<br>

## Selection of malignant and normal reference cells
Taking only the hotspot chromosome arms, a set of "canonical" malignant and normal reference cells is defined. This is done by calculating a total CNV burden for each cell by taking the absolute value of the CNV values across the selected hotspot arms. Absolute values ensure that both copy-number gains and losses contribute positively. Reference cells are selected if they are above or below the 95th or 5th percentile respectively. For clarity, these cells are selected from the CNV matrix and are not related to the reference and query group from SwiftCNV. Using the selected canonical cells, malignant and normal reference signatures are created by averaging the CNV values across cells.

## CNV-based classification

To identify malignant cells, three independent scores are calculated to generate a CNV-based classification. 
1.  Weighted correlation​ score  
2.  Distance to centroids​
3.  KNN cosine distance

### Weighted correlation​ score
To calculate the weighted correlation score, the value of each chromosome arm in the malignant reference signature is used as the weight in the Pearson correlation. 

</figure>
<img width="572" height="68" alt="correlation_score" src="https://github.com/user-attachments/assets/1ca403ab-0cad-41d9-b887-57e8cb8388cd" />
<br><br>
    <figcaption><sub><i>Malignant reference signature used for weighted Pearson correlation. At the end every cell gets a correlation score.</i></sub></figcaption><br>
</figure>

### Distance to centroids​

For the normal and malignant reference cells, a centroid is calculated by averaging CNV values across the hotspot arms matrix. A distance is obtained by substracting the reference values to the query. However, if the distance of a cell in a chr arm exceeds the reference value, it is set to 0. A total distance value for each cell is obtained by adding up all the values from each chr arm. 


</figure>
 <img width="900" height="480" alt="distance_centroids" src="https://github.com/user-attachments/assets/cf024d51-5533-4a43-9304-5d9219ed5eea" />
 <br><br>
 <figcaption><sub><i>Distance to centroids calculation. Malginant and normal centroids (left). For each cell (lightblue), the clipped distaance to each centroid is calculated (right). </i></sub></figcaption><br>
</figure>

<br>

To get a scaled score between 0 and 1, a distance ratio is calculated for each cell by dividing the distance to the normal centroid by the total distance, as shown in the formula below:

$$\text{distance ratio} = \frac{\text{distance normal}}{\text{distance normal} + \text{distance malignant}}$$

### KNN cosine distance
To calculate the cosine distance score, a PCA is performed on the chromosome-arm-level matrix, and the average cosine distance to the k nearest malignant and normal reference cells is calculated.

</figure>
<img width="650" height="217" alt="heatmap_cos_distance" src="https://github.com/user-attachments/assets/0dc93339-653c-4530-9d53-369076044d57" />
</figure>

<br>

Similarly as before, a scaled score is obtained: 

$$\text{cosine distance} = \frac{\text{cos. distance normal}}{\text{cos. distance normal} + \text{cos. distance malignant}}$$


## Defining malignant cells

To generate a preliminary malignant cell classification, a threshold is determined for each score distribution using a cutoff-finder algorithm with a specified strictness value. Cells that have a high correlation score (above the threshold) and high distance ratio will be defined as high confidence malignant cells. A cell will be classified as malignant-like if it has high distance ratio and cosine distance scores but low correlation. Moreover, if the cell has high correlation but low values in the other 2 scores it will also be classified as malignant-like.

<br>
<img width="800" height="313" alt="scores_distrib" src="https://github.com/user-attachments/assets/aaebdc85-a15e-49ba-916b-7684ec6c48a0" />
<br>


### KNN refining of CNV-based classification

The preliminary classification is further refined using a k-nearest neighbors (KNN) algorithm. The rationale behind is that, due to transcriptional heterogeneity, tumor cells will form separate clusters from normal cells. By looking at the CNV classification of a cell's neighbors, the algorithm determines the KNN-based classification as malignant or normal.

<br>
<img width="1100" height="250" alt="malignant_classif_3UMAPS" src="https://github.com/user-attachments/assets/6c33c2cb-be88-4f2b-8e64-25c9a2f7fc36" />
<br>



