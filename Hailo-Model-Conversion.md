# Linux
1. Set up a python virtual environment
    ```bash
    python3 -m venv <env_name> 
    ```
2. Activate virtual environment 
    ```bash
    source <env_name>/bin/activate 
    ```
3. Install Hailo Dataflow Compiler and HailoRT-Python package
    ```bash
    pip install hailort-4.21.0-cp310-cp310-linux_x86_64.whl hailo_dataflow_compiler-3.31.0-py3-none-linux_x86_64.whl 
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/hailo_model_conversion_1.png" width="100%" />

4. Clone the Hailo Model Zoo
    ```bash
    git clone https://github.com/hailo-ai/hailo_model_zoo.git
    ```
5. Run the setup script
    ```bash
    cd hailo_model_zoo; pip install -e .
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/hailo_model_conversion_2.png" width="100%" />

6. Prepare calibration data
    ```bash
    python3 hailo_model_zoo/datasets/create_coco_tfrecord.py calib2017
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/hailo_model_conversion_3.png" width="100%" />

7. Parse the model  
   For Hailo-8L, use --hw-arch hailo8l
    ```bash
    hailomz parse --hw-arch hailo8 --ckpt ./<model_name>.onnx <filename>
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/hailo_model_conversion_4.png" width="100%" />

8. Compile the model
    ```bash
    hailomz compile <filename> --hw-arch hailo8 --har ./<model.name>.har --calib-path ~/.hailomz/data/models_files/coco/2023-08-03/coco_calib2017.tfrecord
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/hailo_model_conversion_5.png" width="100%" />