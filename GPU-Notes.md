Stonesoup setup:

First add CUDA to the path:

```bash
export CUDA_ROOT=/opt/cuda/
export PATH=$PATH:/opt/cuda/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/cuda/lib
```

Having added CUDA to the path we can install the Python dependencies:

```bash
pip install scipy pycuda cffi
pip install https://github.com/lebedov/scikits.cuda/tree/cffi
```