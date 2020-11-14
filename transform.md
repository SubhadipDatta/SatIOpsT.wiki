## satiopst.transform.***reprojectR***(imgpath,save_disk=False,out_proj=None,out_nodata=None,resample_method=Resampling.nearest)
Reproject raster from one coordinate system to another.

Parameters
----------
>imgpath : Path to satellite image.\
>save_disk : save image to disk, optional
        If true, it save reprojected image in the image directory. The default is False.\
>out_proj : EPGS code in the format of 'EPGS:4326', to the coordinate system you want to reproject, optional,
        visit https://epsg.io/ to get EPSG code. The default is None.\
>out_nodata : nodata value for output image, optional
        It fill the outer values. The default is None.\
>resample_method : Resampling method same as rasterio.warp.Resampling, optional,
        Resampling.nearest, Resampling.bilinear, Resampling.cubic visit https://rasterio.readthedocs.io/en/latest/api/rasterio.warp.html for more info. The default is Resampling.nearest.

Returns
-------
>Image as ndArray.
        Nd numpy array ./
>Image metadata
        Metadata of the reprojected image.