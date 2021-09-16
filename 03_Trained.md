Finally, I train my own models to be able to classify single-cell images into their respective perturbations. This so-called Weakly Supervised Representation Learning leads the pre-trained model to become more sensitive to cell inputs and partially displays better metric scores.

# Content


# Results

## Speeds of different infrastructure
Check EC2 instance types for their [technical details](https://aws.amazon.com/ec2/instance-types/)
[Technical details](https://www.techpowerup.com/gpu-specs/a100-sxm4-40-gb.c3506) of the Nvidia A100-SXM4-40GB (CHTC server)

### Inference / Profiling

Inference times are compared by their inference speed of a site in seconds. Profiling the subsection of the LINCS dataset is around 90,000 sites or around 26 plates (or 1/5 of the entire LINCS dataset). A quick way to predict how long the inference step will take is to multiply the seconds taken to infer a site and multiply with 90,000. 

Changing the batch size in the config file will slightly affect the time estimates below.

**CPU**:
With 4 cores, the profiling runs at ~100 seconds per site. This would result in a very, very long inference time

**P2 GPU**:
The cheapest GPU on AWS has an Nvidia Tesla K80 which infers a site in ~10s. Still very slow. 

**P3 GPU**:
The next EC2 generation (NVIDIA Tesla V100) can infer a site in ~2.5 seconds. This allows inferring the LINCS subsection within a handful of days. 

**CHTC**:
On the CTHC server (NVIDA Ampere 100) the speed goes down to ~0.2 seconds per site. The overall time drops to 5 hours.


### Training
Epoch speeds obviously depend on the size of the dataset (the number of crops) and on the batch size. Training with augmentations increases the training time by a factor of ~1.4. 

The time estimates below were taken from training experiments where I had around 1.5 million cells in the sample folder. 

**P3 GPU**:
On the T 100 servers, an epoch takes ~ 6 hours. 

**CHTC**:
On the CTHC server (NVIDA Ampere 100) an epoch training takes around 2 hours. This means that a common training cycle with 20 Epochs can be done in two days. Below is an example of the training output.

```
13230/13230 [==============================] - 7301s 551ms/step - batch: 6614.5000 - size: 256.0000 - loss: 5.1071 - acc: 0.0776 - top_5: 0.2157 - val_loss: 6.4854 - val_acc: 0.0455 - val_top_5: 0.1378 - lr: 0.0010
```