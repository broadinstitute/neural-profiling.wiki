# WIP PAGE
This page documents how to make a docker image for DeepProfiler to be able to run on all OS and instances.

# CHTC resources
https://chtc.cs.wisc.edu/helloworld.shtml
https://htcondor.readthedocs.io/en/latest/users-manual/quick-start-guide.html
https://www.youtube.com/watch?v=p2X6s_7e51k&list=PLO7gMRGDPNumCuo3pCdRk23GDLNKFVjHn&index=3&ab_channel=CenterforHighThroughputComputing


Add to submit file for access to server:
```accounting_group = COBA
requirements = (Machine == "coba2000.chtc.wisc.edu")
```

Connect to server
`ssh mbornholdt@submit1.chtc.wisc.edu`
`uwmadison.vpn.wisc.edu`


Introduction pages:
https://hub.docker.com/r/tensorflow/tensorflow/
https://www.tensorflow.org/install/docker
https://hub.docker.com/r/tensorflow/tensorflow/tags?page=1&ordering=last_updated&name=1.15

https://github.com/tensorflow/tensorflow/blob/master/tensorflow/tools/dockerfiles/dockerfiles/gpu.Dockerfile

```docker run -it --rm -v ~/dp:/dp michaelbornholdt/deep_profiler:v1```


Other helpful sites: 
https://github.com/CellProfiler/distribution/blob/master/docker/Dockerfile
https://github.com/tensorflow/tensorflow/blob/master/tensorflow/tools/dockerfiles/dockerfiles/gpu.Dockerfile
https://github.com/NVIDIA/nvidia-docker

Location of files on the CHTC: `/local_group_storage/broad_data/michael`

```
python3 deepprofiler --root=/local_group_storage/broad_data/michael/training --config=config_train.json --metadata=learning_index.csv --exp=t1 --sample=single-cell-sample train
```

`
tf-docker /local_group_storage/broad_data/michael/DeepProfiler > ls /tmp/.keras/models/
efficientnet-b0_weights_tf_dim_ordering_tf_kernels_autoaugment_notop.h5
`