# Windows 
1. Install Hailo Driver or Click up-ai/prepare.bat to auto install 
2. Open cmd
3. Run Benchmark to test
    ```bash
    "c:\Program Files\HailoRT\bin\hailortcli.exe" benchmark <model_path> -t 60
    ```
    !!! Replace <model_path> with the path to your model file.


  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/hailo_benchmark_1.png" width="100%" />

# Linux 
1. Run prepare.sh to install Hailo driver
2. Run the HailoRT benchmark command
    ```bash
    hailortcli benchmark <model_name>
    ```
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/linux_hailo_benchmark_1.png" width="100%" />