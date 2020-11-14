# Conversion between numpy array and pandas dataframe of satellite image.
### satiopst.imageFrame.***imagetoframe***(imgarray)

Convert n-d image array to stucture data for ML algo.

Parameters
----------
>imgarray : image as numpy ndarray.

Returns
-------
>satellite image as stuctured data.
        In the table columns represent bands and rows represent pixels.


***


### satiopst.imageFrame.***frametoimage***(imgframe,imgmeta)

To convert stuctured image frame to nd image array.

Parameters
----------
>imgframe : Stuctured image data.\
>imgmeta : Metadata of the image.
            Needed for get image width, height and band information.

Returns
-------
>A nd numpy image array.