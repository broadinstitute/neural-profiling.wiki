# Neural Profiling
Welcome to the neural-profiling wiki! This wiki will give you an introduction to the repository and the project as a whole.
For any questions, don't hesitate to contact [@michaelbornholdt](https://github.com/michaelbornholdt) (<mbornhol@broadinstitute.org>). 

This project resulted in a [Master thesis](https://github.com/broadinstitute/neural-profiling/blob/main/Final_Masterthesis_Bornholdt.pdf). I advise to look at the Methods and Conclusion section for details and an overview of the experiments presented in this repository. 

## Project Context
This project was completed during a research internship in the [Carpenter-Singh lab](https://carpenter-singh-lab.broadinstitute.org/people) during the summer of 2021. My supervisors at the Broad institute are [Juan Caicedo](https://people.broadinstitute.org/people/view/123474817) and [Shantanu Singh](https://people.broadinstitute.org/people/view/123470129) and my supervisor from Germany is [Prof. Daniel Rückert](https://www.professoren.tum.de/en/rueckert-daniel). 
The following people were also involved in my project and helped me at various points. Thank you to [Gregory Way](https://github.com/gwaygenomics), [Nikita Moshkov](https://github.com/Arkkienkeli) and [Niranj Chandrasekaran](https://github.com/niranjchandrasekaran)

### Project one-liner

“I will design a protocol for robustly and scalably quantifying cellular states from images using deep neural networks; the JUMP consortium will use this protocol to profile  >2B cells to generate a dataset that will be made public in 2022”

### JUMP-Cell Painting Consortium
[The JUMP-Cell Painting Consortium](https://jump-cellpainting.broadinstitute.org) _is creating a new data-driven approach to drug discovery based on cellular imaging, image analysis, and high dimensional data analytics_. This project contributes to the consortium's goal by developing and exploring the pipeline of deep neural-net-driven feature space extraction. 

### LINCS database 
The Library of Integrated Network-Based Cellular Signatures, short the [LINCS database](https://github.com/broadinstitute/lincs-cell-painting) aims to create publicly available resources to characterize how cells respond to perturbation. Around 100 million A549 (lung cancer) cells are perturbed with 1,571 different compounds across 6 doses in 5 technical replicates. The classical profiling steps employed in the LINCS project shares many similarities with my project.

## Project and Wiki structure

### 01_Baseline
The aim of this [first chapter](https://github.com/broadinstitute/neural-profiling/wiki/01_Baseline) is to decide on useful evaluation metrics and thus create a baseline of how well the class pipeline performs. Classical feature extraction is done by employing [CellProfiler](https://github.com/CellProfiler/CellProfiler) and following the postprocessing steps found in the LINCS repository.

### 02_Pre-trained
In the [second chapter](https://github.com/broadinstitute/neural-profiling/wiki/02_PreTrained), I use [DeepProfiler](https://github.com/cytomining/DeepProfiler), the cell images, and the masked cell locations to infer the features of each cell by running the images through a pre-trained net on DeepProfiler. After using similar postprocessing as for the CellProfiler (CP), I can compare the CP baseline to the pre-trained nets via the evaluation metrics.

### 03_Trained
[Finally](https://github.com/broadinstitute/neural-profiling/wiki/03_Trained), I train my own models to be able to classify single-cell images into their respective perturbations. This so-called Weakly Supervised Representation Learning leads the pre-trained model to become more sensitive to cell inputs and partially displays better metric scores.

## Additional Wiki pages

### Project-specific
- [[EC2, DGX and S3]]
- [[DeepProfiler]]
- [[LINCS dataset]]
- [[CHTC-Docker]]
### Personal
- [[Personal Resource List]]
- [Helper Page | Jamboree DeepProfiler day](https://github.com/broadinstitute/neural-profiling/wiki/Helper-Page-%7C-Jamboree-DeepProfiler-day)
