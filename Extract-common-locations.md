<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>



The **Common locations extraction** utility allows you to extract the only common locations from all the signals inside a directory, sorting them in the same order too.

The signals will be saved in a subdirectory named _Common Locations_, in .mat format, inside a struct named _data_ which will have the fields used for the analysis in this toolbox.

Note that the the files need to have the same format, and you can use the [signals extraction](https://github.com/smlacava/Athena/wiki/Signals-extraction) utility in order to achieve that.

When you finish the extraction, you can return to the [Utility interface](https://github.com/smlacava/Athena/wiki/Utility).

<br><br>

## A little tip
To increase your productivity when extracting signal time windows in [**display mode**](https://github.com/smlacava/Athena/wiki/Display-mode), you can extract only the desired channels from a single signal, and extract all channels from the others, avoiding having to select them all individually.

Finally, you can use the Common locations interface to extract common channels from all signals.
