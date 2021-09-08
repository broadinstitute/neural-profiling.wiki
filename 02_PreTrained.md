In the second chapter, I use [DeepProfiler](https://github.com/cytomining/DeepProfiler), the cell images, and the masked cell locations to infer the features of each cell by running the images through a pre-trained net on DeepProfiler. After using similar postprocessing as for the CellProfiler (CP), I can compare the CP baseline to the pre-trained nets via the evaluation metrics.

# Content
- Images & location files



# Images & location files
The CellPainting assay outputs 5 channels for each site. This can be thought of as the equivalent of RGB images which are 3 channels taken of the same subject. One of the many capabilities of the CellPainting software is to segment and mask cells such that the locations of each cell are saved in so-called location files. 

Both images and location files can be downloaded from the S3 `jump-cellpainting` bucket. 
All images are compressed to PNG format and acessible under [this link](s3://jump-cellpainting/projects/2015_10_05_DrugRepurposing_AravindSubramanian_GolubLab_Broad/2016_04_01_a549_48hr_batch1_compressed/images/) while the locatino csv files can be found [here](s3://jump-cellpainting/projects/2015_10_05_DrugRepurposing_AravindSubramanian_GolubLab_Broad/workspace/locations/). Note that these location files can be extracted again from the original SQlite files, if needed.

You will need to download these files into the correct spaces of your DeepProfiler project (`project/inputs/images` and `project/inputs/locations`). Refer to the DeepProfiler [wiki](https://github.com/cytomining/DeepProfiler/wiki/2.-Project-structure) and demo for details.
