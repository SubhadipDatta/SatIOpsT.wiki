# Convolution and Morphological Filters
## satiopst.filters.***mfilter***(imgarray,size=3, stat="mean")
Mean, Median and Mode filter

Parameters
----------
>imgarray : Image as ndArray. 
        Satellite image as n-Dim numpy array.\
>size : Filter size.
        All are square filter just add int value of one size like 3.\
>stat : TYPE, optional,
        "mean", "median", "mode". The default is "mean".

Returns
-------
>Filtered image according to the statiatics and kernel.


***

## satiopst.filters.***edgedetection***(imgarray,mode="sobel",size=3)
Edge detection functions

Parameters
----------
>imgarray : Image as ndArray.
        Satellite image as n-Dim numpy array.\
>mode : type of filter ,
        "sobel", "sobelH", "sobelV", "laplace", "prewitt", "prewittH","prewittV". The default is "sobel".\
>size : Size of kernel for laplace, optional.
        kernel size only for laplace edge detection. The default is 3.

Returns
-------
>Edge detection on satellite image.