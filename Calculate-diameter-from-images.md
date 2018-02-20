# MATLAB Code
```matlab
[ avg_d, var_d, avg_y, var_y ] = ProcessBatch( filename_p, start_i, n_i )
```

`avg_d`: average diameter of drops in pixel

`var_d`: variance of diameters of drops in pixel

`avg_d`: average vertical position of drops in pixel

`var_d`: variance of vertical position of drops in pixel


`filename_p`: image prefix, e.g., 'dest\to\folder\image'

`start_i`: start image number, e.g., 0

`n_i`: number of images, e.g., 25

In the example above, the images from 'dest\to\folder\image0.jpeg' to 'dest\to\folder\image24.jpeg' will be processed.