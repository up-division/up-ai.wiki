# Windows 
1. Create a Python Virtual Environment
    ```bash
    python -m venv benchmark
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/openvino_benchmark_1.png" width="100%" />

2. Activate the virtual environment
    ```bash
    benchmark\Scripts\activate
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/openvino_benchmark_2.png" width="100%" />

3. Install openvino
    ```bash
    pip install openvino
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/openvino_benchmark_3.png" width="100%" />

4. List available devices
    ```bash
    benchmark_app -h
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/openvino_benchmark_4.png" width="100%" />
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/openvino_benchmark_5.png" width="100%" />

5. Run Benchmark to test
    ```bash
    benchmark_app -m <model_path> -d <you wanted run device>
    ```
Replace <model_path> with the path to your model file and <desired_device> with the device you want to run the benchmark on (e.g., CPU, GPU, NPU).
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/openvino_benchmark_6.png" width="100%" />

# Linux 
1. Run prepare.sh to set up a python virtual environment
2. Activate virtual environment
    ```bash
    source inst/linux/env/obj_ov/bin/activate
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/linux_openvino_benchmark_1.png" width="100%" />

3. List available devices
    ```bash
    benchmark_app -h
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/linux_openvino_benchmark_2.png" width="100%" />

4. Run the OpenVINO benchmark command
    ```bash
    benchmark_app -m <model_name> -d <device>
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/linux_openvino_benchmark_3.png" width="100%" />