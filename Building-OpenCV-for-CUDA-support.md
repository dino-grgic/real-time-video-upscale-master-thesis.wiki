Pip version of [OpenCV](https://pypi.org/project/opencv-python/) is not build for GPU (CUDA) support. If you want your OpenCV programs to work with CUDA support you must build OpenCV yourself.

System requirements
* NVIDIA GPU with [CUDA support](https://en.wikipedia.org/wiki/CUDA)
* CUDA Toolkit [installed](https://developer.nvidia.com/cuda-downloads)
* cuDNN acording to CUDA [installed](https://developer.nvidia.com/rdp/cudnn-download)
* [opencv](https://github.com/opencv/opencv) and [opencv-contrib](https://github.com/opencv/opencv_contrib) source from GitHub
* CMake [installed](https://cmake.org/download/)
* Visual Studio Build Tools 2019 [installed](https://my.visualstudio.com/Downloads?q=visual%20studio%202019&wt.mc_id=o~msft~vscom~older-downloads)

1. In `OpenCVDetectPython.cmake` change the last lines if you want to build OpenCV for Python 3.x
```make
if(PYTHON_DEFAULT_EXECUTABLE)
    set(PYTHON_DEFAULT_AVAILABLE "TRUE")
elseif(PYTHON2_EXECUTABLE AND PYTHON2INTERP_FOUND)
    # Use Python 2 as default Python interpreter
    set(PYTHON_DEFAULT_AVAILABLE "TRUE")
    set(PYTHON_DEFAULT_EXECUTABLE "${PYTHON2_EXECUTABLE}")
elseif(PYTHON3_EXECUTABLE AND PYTHON3INTERP_FOUND)
    # Use Python 3 as fallback Python interpreter (if there is no Python 2)
    set(PYTHON_DEFAULT_AVAILABLE "TRUE")
    set(PYTHON_DEFAULT_EXECUTABLE "${PYTHON3_EXECUTABLE}")
endif()
```

```make
if(PYTHON_DEFAULT_EXECUTABLE)
    set(PYTHON_DEFAULT_AVAILABLE "TRUE")
elseif(PYTHON3INTERP_FOUND) 
 # Use Python 3 as default Python interpreter
    set(PYTHON_DEFAULT_AVAILABLE "TRUE")
    set(PYTHON_DEFAULT_EXECUTABLE "${PYTHON3_EXECUTABLE}")
elseif(PYTHON2INTERP_FOUND) 
    # Use Python 2 as fallback Python interpreter (if there is no Python 3)
    set(PYTHON_DEFAULT_AVAILABLE "TRUE")
    set(PYTHON_DEFAULT_EXECUTABLE "${PYTHON2_EXECUTABLE}")
endif()
```
2. Open CMake to build opencv-x.x.x
3. When using CMake configure the build with following variables
```
WITH_CUDA — true
OPENCV_DNN_CUDA — true
ENABLE_FAST_MATH — true
OPENCV_EXTRA_MODULES_PATH — Provide path of “modules” directory from the “opencv-contrib-x.x.x”
```
4. Click configure
5. Change values to following variables
```
CUDA_FAST_MATH — true
CUDA_ARCH_BIN — acording to your GPU (https://en.wikipedia.org/wiki/CUDA#GPUs_supported)
```
6. Click configure
7. Click generate
8. Build project with targets `ALL_BUILD` and `INSTALL`. You can use either Visual Studio **2019** or only the build tool
9. Check that you built cv2 correctly using following Python code
```python
import cv2
cv2.__version__
cv2.cuda.getCudaEnabledDeviceCount()
```
