```diff
diff --git a/closed/NVIDIA/code/ssd-mobilenet/tensorrt/preprocess_data.py b/closed/NVIDIA/code/ssd-mobilenet/tensorrt/preprocess_data.py
index f30e2d6c..2ca860b6 100644
--- a/closed/NVIDIA/code/ssd-mobilenet/tensorrt/preprocess_data.py
+++ b/closed/NVIDIA/code/ssd-mobilenet/tensorrt/preprocess_data.py
@@ -118,7 +118,7 @@ def main():
     overwrite = args.overwrite
     cal_only = args.cal_only
     val_only = args.val_only
-    default_formats = ["int8_linear", "int8_chw4"]
+    default_formats = ["int8_linear", "int8_chw4", "fp32"]
 
     # Now, actually preprocess the input images
     logging.info("Loading and preprocessing images. This might take a while...")
diff --git a/closed/NVIDIA/configs/ssd-mobilenet/SingleStream/config.json b/closed/NVIDIA/configs/ssd-mobilenet/SingleStream/config.json
index ec191cf0..e85fb096 100644
--- a/closed/NVIDIA/configs/ssd-mobilenet/SingleStream/config.json
+++ b/closed/NVIDIA/configs/ssd-mobilenet/SingleStream/config.json
@@ -133,8 +133,8 @@
             "maxq": {}
         },
         "gpu_single_stream_expected_latency_ns": 800000,
-        "input_format": "chw4",
-        "tensor_path": "${PREPROCESSED_DATA_DIR}/coco/val2017/SSDMobileNet/int8_chw4",
+        "input_format": "linear",
+        "tensor_path": "${PREPROCESSED_DATA_DIR}/coco/val2017/SSDMobileNet/fp32",
         "use_direct_host_access": false
     },
     "benchmark": "ssd-mobilenet",
@@ -142,9 +142,9 @@
         "gpu_batch_size": 1,
         "gpu_copy_streams": 1,
         "gpu_inference_streams": 1,
-        "input_dtype": "int8",
+        "input_dtype": "float32",
         "map_path": "data_maps/coco/val_map.txt",
-        "precision": "int8",
+        "precision": "float32",
         "use_graphs": true
     },
     "scenario": "SingleStream"

```
```
$ make preprocess_data // preprocess for fp32
```