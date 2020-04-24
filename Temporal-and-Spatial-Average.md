# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>



The **Temporal and Spatial average** step allows you to obtain your data temporally averaged and, from them, the globality, the asymmetry and the averaged measure on the frontal, temporal, central, occipital and parietal macroareas.

Furthermore, the data will be grouped into two different matrixes which will represents the two studied groups.

<br><br><br><br>

# <span style="color:black">The interface</span>

In this interface only two insertions are required:
<ul>
<li> The data directory </li>
<li> The subjects' matrix </li>
</ul>

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/Average/Average.png" width="1000" title="hover text">
</p>

In this case, the data directory is the subfolder relative to your measure, so if you want to repeat this step for more than one measures you can switch the directory by changing the name of the last subfolder or by searching it through the button near the directory's text box.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/Average/button.png" width="1000" title="hover text">
</p>

However, you can always return in this page by clicking on the logo button, which will open this wiki on a web browser.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/Average/help.png" width="1000" title="hover text">
</p>

# <span style="color:black">The subjects' matrix</span>

The subjects matrix is a simple matrix in _.mat_ format, which is composed by:
<ul>
<li> the name of each subject, which is equal to the name of the file related to this one (with or without the extension of the file)</li>
<li> the identifier of the belonging group on the last column, so a 0 (for example, healthy controls) if it belongs to the first group and a 1 if it belongs to the second group (for example, patients)
</ul>

Between the first and the last column, you can put whatever you want, such as information about each subject, and the toolbox will ignore it.

So, a subjects' matrix will be required to have a format such as:

| 508 | ... | 0 |
| --- | --- | ---|
| **509** | **...** | **0** |
| **511** | **...** | **0** |
| **512** | **...** | **1** |
| **513** | **...** | **0** |
| **516** | **...** | **1** |
| **521** | **...** | **1** |

The matrix can be either a cell matrix or a string matrix.

So, you can insert the name of the subjects' matrix through the text box, or by searching it through the search button.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/Average/search_sub.png" width="1000" title="hover text">
</p>

##

If you have not a subjects matrix, the toolbox will help you to generate it by pressing the _SUB_ button.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/Average/table.png" width="1000" title="hover text">
</p>

It will be opened another interface where you can see the subjects' list: here you only need to select the subjects belonging to the second group and, by clicking on the _SAVE_ button, a subjects' matrix will be saved on the main data directory, allowing to use it in studying other measures also.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/Average/sub_button.png" width="1000" title="hover text">
</p>

Now, you can _Exit_ from this interface and return to the main _Temporal and Spatial average_ interface and compute the average: the _Subjects_' matrix will be automatically recognized and used in the following computation.

Furthermore, if a _Subjects.mat_ data file is in your main data directory, it will be automatically found and its link will be setted in the relative text box (you can however change it if you want to use an external matrix).

# <span style="color:black">The next step</span>

When you finished to compute the averages and the groupings, you can go further and compute your [analysis](https://github.com/smlacava/Athena/wiki/Analysis), [extract another measure](https://github.com/smlacava/Athena/wiki/Measure-Extraction) or go to [the first Athena's interface](https://github.com/smlacava/Athena/wiki/Athena) to follow other modalities.

Note that you can return to the _Measure Extraction_ step also by clicking on the white _Measure Extraction_ button located at the bottom of the interface.
***

***
