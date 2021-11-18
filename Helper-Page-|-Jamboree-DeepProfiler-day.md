## Github repos
[DeepProfiler repository](https://github.com/cytomining/DeepProfiler)
[Cytominer-eval](https://github.com/cytomining/cytominer-eval)
[Pycytominer](https://github.com/cytomining/pycytominer)

## Feedback
- [DeepProfiler Wiki](https://docs.google.com/document/d/1BQ2imZwqLPsbpOKNzW8qP-4MLNCWma_rVSzE1y8PnIk/edit?usp=sharing) is WIP. Please comment your feedback directly in the document! 
- [Error log](https://docs.google.com/document/d/1d8VmzqOpY-USZ-RLOf2weWt15qjADqGYL-bPp73a6rE/edit?usp=sharing)

## Downloading example data
Download this [example data](https://drive.google.com/file/d/1Sn0HLr4bLSnliXCZnIg6HoQ_Sh7A4VPt/view?usp=sharing)! (Ignore Virus error)

Unzip file and move to to a convenient location. This is your project folder! 

Example [self-trained model](https://github.com/broadinstitute/neural-profiling/blob/5ec76941364dd9c13b0d0b487c3908943029a844/checkpoint_0030.hdf5): Move this to `/project/outputs/profile_folder/checkpoints/`

## Docker
[Docker image for today](https://hub.docker.com/r/michaelbornholdt/deep_profiler/tags)

Pull with 
`docker pull michaelbornholdt/deep_profiler:jamboree`

Run with
`docker run -it --rm -v ~/project_folder:/project_folder michaelbornholdt/deep_profiler:jamboree`

## Aggregation

[Aggregation function](https://github.com/cytomining/pycytominer/blob/update_agg_TF2/pycytominer/cyto_utils/DeepProfiler_processing.py)

Run Aggregation with code example found in the [Wiki](https://docs.google.com/document/d/1BQ2imZwqLPsbpOKNzW8qP-4MLNCWma_rVSzE1y8PnIk/edit?usp=sharing)
