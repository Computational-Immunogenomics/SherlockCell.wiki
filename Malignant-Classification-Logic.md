The algorithm to identify malignant cells begins by identifying hotspot chromosome arms by sample from the chromosome-arm-level CNV matrix (cells x chr. arms). These hotspot arms are used to define malignant and normal reference cells, which are later used to calculate the malignancy scores.

## Hotspot chromosome arm calculation

Hotspot arms are defined as chromosome arms deviating by more than 3 median absolute deviations (MADs) from the reference (normal) group for gains and 2 MADs for losses.


<br>

<figure align="center">
<img width="1433" height="343" alt="heatmap_hotspots" src="https://github.com/user-attachments/assets/0a2cd2a8-5322-4955-ae4c-45a7eae44717" />
  <figcaption><sub><i>Left plot shows the CNV heatmap with signal smoothed by chromosome arms. On the right, a boxplot comparing CNV values by reference and query groups, where hotspot chromosome arms are highlighted in bold.</i></sub></figcaption><br>
</figure>

<br>

## Selection of malignant and normal reference cells
Taking only the hotspot chromosome arms, a set of "canonical" malignant and normal cells is defined. This is done by calculating a total CNV burden for each cell by taking the absolute value of the CNV values across the selected hotspot arms. Absolute values ensure that both copy-number gains and losses contribute positively. 

## CNV-based classification

To identify malignant cells, three independent scores are calculated to generate a CNV-based classification. 
1.  Weighted correlation​ score  
2.  Distance to centroids​
3.  KNN cosine distance

### Weighted correlation​ score






