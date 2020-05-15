# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="400" title="hover text">
</p>

_Athena_ bandpass filters data using two-way least-squares FIR (Finite Impulse Response) filtering, which order is computed as 3 times the ratio between the sampling frequency and the minimum cut frequency of the frequency band in which the signal has to be filtered, rounded to the nearest integer towards zero.

[This filter is based on a standard MATLAB filter.](https://www.mathworks.com/help/signal/ref/filtfilt.html)