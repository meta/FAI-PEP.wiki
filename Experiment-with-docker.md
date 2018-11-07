Even if you don't have any prior experience with FAI-PEP, you can try it out with all the necessary steps with container. We have set up scripts to perform the benchmark end to end, from setting up environment, installing prerequisites, to building frameworks and performing the benchmarks.

Below you will see how the end-to-end experience looks like for both *tflite* and *caffe2*.

### TFLite

```
git clone git@github.com:facebook/FAI-PEP.git
docker pull ubuntu:16.04
pid=$(docker run -t -d ubuntu:16.04)
docker cp FAI-PEP/specifications/docker/docker_tflite.sh `echo ${pid}`:/tmp/docker_tflite.sh
docker exec `echo ${pid}` /tmp/docker_tflite.sh
```

### Caffe2
```
git clone git@github.com:facebook/FAI-PEP.git
docker pull ubuntu:16.04
pid=$(docker run -t -d -v <local imagenet directory>:/tmp/imagenet ubuntu:16.04)
docker cp FAI-PEP/specifications/docker/docker_pytorch.sh `echo ${pid}`:/tmp/docker_pytorch.sh
docker exec `echo ${pid}` /tmp/docker_pytorch.sh /tmp/imagenet
```