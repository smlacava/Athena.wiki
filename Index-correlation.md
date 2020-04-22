# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>



The **measures correlation** allows you to verify the level of dependence between a measure with an external file (typically an index, but it can also be an external measure) and how likely this value is statistically significant.


<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/index_correlation/index_correlation.png" width="1000" title="hover text">
</p>

After the main directory, you have to select the group which you want to study and what kind of spatial analysis you want to analyze between:
 - **Areas**, to study one of the macroareas (frontal area, temporal area, central area, parietal area or occipital area)
 - **Total**, to study the single locations
 - **Asymmetry**, to study the differences on the measure between the right and the left neural hemisphere
 - **Global**, to study the overall measure value

Before to start the analysis, you also have to select the **conservativeness** level:
 - the _minimum_ let you to use an alpha value equal to 0.05 (so, a comparison can be significant if the relative p-value is less than this value)
 - the _maximum_ reduce this value, by considering it as equal to 0.05 divided by the number of different comparisons, for example if will be compared _n_ frequency bands and _m_ locations, you will have a p-value equals to:

<p align="center">
  <img src="https://render.githubusercontent.com/render/math?math=\Large\frac{0.05}{n*m}">
</p>

Now you can choose the whished measure and the external file, and you can _RUN_ your analysis.

Note that the external file has to be a matrix with the studied subjects'names on the first column, and the index value (or the external measure value) on the second column:

| 508 |  2  |
|:---:|:---:|
| **509** |  **4**  |
| **510** |  **5**  |
| **513** |  **12** |
| **516** |  **3**  |
| **521** |  **9**  |


_Athena_ will returns 2 figures which include the p-value and the Spearman's coefficient ρ (rho), respectively.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/index_correlation/pvalue.png" width="1000" title="hover text">
</p>

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/index_correlation/rho.png" width="1000" title="hover text">
</p>

Furthermore, the toolbox will also show a figure for each analyzed parameter, which represents the scattered plot between the two measures and the representation of the relationship between them.

Each figure will present the p-value and the rho value, and the result of the significance check (_significant_ if the analysis has a statistical significant result, _not significant_ otherwise).

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/measures_correlation/plot.png" width="1000" title="hover text">
</p>

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/measures_correlation/named_plot.png" width="1000" title="hover text">
</p>

You can also
Now you can continue your correlation analysis, or return to [the previous interface](https://github.com/smlacava/Athena/wiki/Statistical-analysis) to discover other statistical analysis.