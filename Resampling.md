<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>



In the resampling interface, you can resample all your signals to a common sampling frequency.

When you set (or change) the directory which contains a set of signals, contained in files having a format supported by the toolbox, the sampling frequency used for recording the first signal will be showed (if this field is not empty).

Note that if a file does not show any sampling frequency field, it will be automatically considered as the new sampling frequency value (so, with this interface you could also assign a known sampling frquency to signals without this value saved in the related file).

The resulting signals will be saved in .mat format, in a subdirectory named _'Resampled'_.

When you finish to resample your signals, you can return to the [Utility](https://github.com/smlacava/Athena/wiki/Utility) interface to select another functionality.