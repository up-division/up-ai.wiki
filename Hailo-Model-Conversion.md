# Linux
1. Set up a python virtual environment
    ```bash
    python3 -m venv hailo_env 
    ```
2. Activate virtual environment 
    ```bash
    source hailo_env/bin/activate 
    ```
3. Install Hailo Dataflow Compiler and HailoRT-Python package
    ```bash
    pip install hailort-4.21.0-cp310-cp310-linux_x86_64.whl hailo_dataflow_compiler-3.31.0-py3-none-linux_x86_64.whl 
    ```
4. Clone the Hailo Model Zoo
    ```bash
    git clone https://github.com/hailo-ai/hailo_model_zoo.git
    ```
5. Run the setup script
    ```bash
    cd hailo_model_zoo; pip install -e .
    ```
6. Prepare calibration data
    ```bash
    python3 hailo_model_zoo/datasets/create_coco_tfrecord.py calib2017
    ```
7. Parse the model
    ```bash
    hailomz parse --hw-arch hailo8 --ckpt ./<model_name>.onnx <filename>
    ```
8. Compile the model
    ```bash
    hailomz compile  <filename> --hw-arch hailo8 --har ./<model.name>.har
    ```