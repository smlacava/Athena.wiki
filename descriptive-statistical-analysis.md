# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>



The **descriptive statistical analysis** allows you to compute some descriptive statistical values and to compare the two analyzed groups.

Currently, you can compute:

 - The **mean**

 - The **median**

 - The **variance**

 - The **maximum value**
 
 - The **minimum value**

 - the **kurtosis**

 - The **skewness**

In particular, they are evaluated on the distribution related to a chosen measure, selecting the frequency band and the location which have to be analyzed.

Whenever you need, you can click on the logo button to open this page of the wiki on a web browser.

The following paragraphs will give some explaination about the computed values, but if you are already comfortable with them, you can _RUN_ your analysis or return to the [previous interface](https://github.com/smlacava/Athena/wiki/statistical-analysis) and choose another analysis to execute.

<br><br><br><br>

## The mean, the maximum and the minimum
Also known as _expected value_, the **mean** is the central tendency of a distribution. Here, it is essentially computed as the average of the values related to the data vector, obtained from the data matrix realted to a measure, selecting the frequency band and the location.

The **maximum value** is the higher value of the elements of this vector, while the **minimum value** is the lower one.

Taking as example a vector of five elements:

[1, 4, 7, 8, 9]

The sum of its 5 elements is 29, so its mean is 29 / 5 = 5.8, while the maximum value is 9 and the minimum value is 1.

<br><br><br><br>

## The median
The median is a value separating the lower half from the higher one of the data vector, in this case. 

Taking as example a vector with an _odd_ number of _ordered_ elements:

[1, 4, 7, 8, 9]

The median value is the "middle" value, so 7 in this case.

If the vector has instead _even_ elements, the median is composed as the mean of the two "middle" elements (for example, the median value of the vector [1, 4, 7, 8, 9, 9] is 7.5).

The basic advantage of the median compared to the mean is that it is not skewed so much by outliers ("atypical" values), and so it may give a better idea of a "typical" value. 

<br><br><br><br>

## The variance

The variance is the expectation of the squared deviation of a random variable from its mean value, so it gives an idea of how much the elements are spread out from their mean value.

It can be obtained by summing the square of each difference between the elements of the vector and the mean of the whole vector, then dividing the resulting value by the number of elements of the vector itself.

Taking as example the vector [1, 4, 7, 8, 9] with its previously computed mean value equal to 5.8, the variance can be computed by obtaining the vector of values resulting by the subtraction of the mean from each elements ([-4.8,-1.8, 1.2, 2.2, 3.2]), squaring them ([23.04, 3.24, 1.44, 4.84, 10.24]), summing them (42.8) and finally dividing this value for the number of elements (42.8/5), obtaining 8.56.

<br><br><br><br>

## The kurtosis

<br><br><br><br>

## The skewness