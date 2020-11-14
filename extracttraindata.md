### satiopst.extracttraindata.***extractbypolygon***(imgpath,shppath,mode="r",class_col=None)

Extract values from satellite image acoording to the given shapefile containing class information for classification.

Parameters
----------
>imgpath : Path to satellite image.\
>shppath : Path to ESRI shapefile.\
>mode : mode of the operation no need to change, optional
        Don't change. The default is "r".\
>class_col : Name of the column containing class values for classification.
        Need for arrange the table of output. The default is None.

Returns
-------
>A table containing pixel values and corosponding class value.
        Need for train ML algo.