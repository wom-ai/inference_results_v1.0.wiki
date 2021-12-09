# Use [import_pb_to_tensorboard.py](https://github.com/stereoboy/tensorrt_tutorials/wiki/import_pb_to_tensorboard.py)
## References
* https://aciddust.github.io/blog/post/Tensorflow-pb%ED%8C%8C%EC%9D%BC-TensorBoard%EC%97%90-%EC%98%AC%EB%A6%AC%EA%B8%B0/
## Manual
* install `tensorflow==1.13.1`
```sh
$ python3 -m pip install tensorflow==1.13.1
```
* Run `import_pb_to_tensorboard.py`
```sh
$ python3 ./import_pb_to_tensorboard.py \
--model_dir ./ssd_mobilenet_v1_coco_2018_01_28/frozen_inference_graph.pb \
--log_dir ./ssd_mobilenet_v1_coco_2018_01_28/tensorboard/
2021-12-07 17:07:23.090698: I tensorflow/core/platform/cpu_feature_guard.cc:141] Your CPU supports instructions that this TensorFlow binary was not compiled to use: AVX2 FMA
2021-12-07 17:07:23.112154: I tensorflow/core/platform/profile_utils/cpu_utils.cc:94] CPU Frequency: 3699850000 Hz
2021-12-07 17:07:23.112597: I tensorflow/compiler/xla/service/service.cc:150] XLA service 0x3110f70 executing computations on platform Host. Devices:
2021-12-07 17:07:23.112614: I tensorflow/compiler/xla/service/service.cc:158]   StreamExecutor device (0): <undefined>, <undefined>
WARNING:tensorflow:From ./import_pb_to_tensorboard.py:52: FastGFile.__init__ (from tensorflow.python.platform.gfile) is deprecated and will be removed in a future version.
Instructions for updating:
Use tf.gfile.GFile.
Model Imported. Visualize by running: tensorboard --logdir=./ssd_mobilenet_v1_coco_2018_01_28/tensorboard/
```
* Run `tensorboard`
```sh
$ tensorboard --logdir ./ssd_mobilenet_v1_coco_2018_01_28/tensorboard/
TensorBoard 1.13.1 at http://rofox-home-desktop:6006 (Press CTRL+C to quit)
```

* Open `chrome-browser` with `http://rofox-home-desktop:6006`

## 