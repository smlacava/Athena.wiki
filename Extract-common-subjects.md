<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>



The **Common subjects extraction** utility allows you to extract the only common subjects from two different directories.

In order to be considered as belonging to the same subject, the name of the different file has to be equal until one of the non-valid symbols:
- **-**
- **_**
- **.**

The signals will be saved in a subdirectory named _Common Subjects_ of each related directory, in .mat format, inside a struct named _data_ which will have the fields used for the analysis in this toolbox.

Furthermore, from the signals will be saved the only common locations.

Note that the the files need to have the same format, and you can use the [signals extraction](https://github.com/smlacava/Athena/wiki/Signals-extraction) utility in order to achieve that.

When you finish the extraction, you can return to the [Utility interface](https://github.com/smlacava/Athena/wiki/Utility).