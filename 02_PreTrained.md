In the second chapter, I use [DeepProfiler](https://github.com/cytomining/DeepProfiler), the cell images, and the masked cell locations to infer the features of each cell by running the images through a pre-trained net on DeepProfiler. After using similar postprocessing as for the CellProfiler (CP), I can compare the CP baseline to the pre-trained nets via the evaluation metrics.

# Content
- Images & location files



# Images & location files
The CellPainting assay outputs 5 channels for each site. This can be thought of as the equivalent of RGB images which are 3 channels taken of the same subject. One of the many capabilities of the CellPainting software is to segment and mask cells such that the locations of each cell are saved in so-called location files. 

Both images and location files can be downloaded from the S3 `jump-cellpainting` bucket. 
All images are compressed to PNG format and acessible under [this link](s3://jump-cellpainting/projects/2015_10_05_DrugRepurposing_AravindSubramanian_GolubLab_Broad/2016_04_01_a549_48hr_batch1_compressed/images/) while the locatino csv files can be found [here](s3://jump-cellpainting/projects/2015_10_05_DrugRepurposing_AravindSubramanian_GolubLab_Broad/workspace/locations/). Note that these location files can be extracted again from the original SQlite files, if needed.

You will need to download these files into the correct spaces of your DeepProfiler project (`project/inputs/images` and `project/inputs/locations`). Refer to the DeepProfiler [wiki](https://github.com/cytomining/DeepProfiler/wiki/2.-Project-structure) and demo for details.

## Nomenclature 

**Images**
Images are currently held in a shallow structure `/Plate/image.png` but this may change in the future since we try to have fewer files per folder. An example image name is `r01c01f01p01-ch1sk1fk1fl1.png` with the following information stored in the name: 
r**XX**c**YY**f**ZZ**p01-ch**C**sk1fk1fl1.png, where: 
- XX is the row number with A = 01, B = 02 etc.
- YY is the number of the column: c02 = columns 2 
- ZZ is the site number: f09 = image of the 9th site
- C is the CP channel number with 1 = AGP, 2 = ER, 3 = RNA, 4 = DNA and 5 = Mito

Below is an example image of the RNA channel showing the Nucleoli and cytoplasmic RNA.

![](https://github.com/broadinstitute/neural-profiling/blob/main/pre-trained/data-prep/01_location_extraction/r01c01f01p01-ch3sk1fk1fl1.png =250x250)

![](https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png =250x250)



The location files have an easier nomenclature with RowColumn-Site-Nuclei.csv as in `A01-1-Nuclei.csv` for example. Such a location file will simply hold two columns (X value and Y value) with a list of the positions of all cells in that particular site. These files can be conveniently read by pandas `pd.read_csv("location_file")`. Here are the first rows of such a file.
```
Nuclei_Location_Center_X,Nuclei_Location_Center_Y
1224.92495189224,29.781911481718996
302.20882352941203,40.9143382352941
1902.96504782929,46.1699779249448
1247.293622142,54.040914560770204
```


