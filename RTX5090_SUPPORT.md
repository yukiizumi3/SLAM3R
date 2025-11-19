# RTX 5090 (Blackwell) Support for SLAM3R

This branch adds full support for NVIDIA RTX 5090 GPUs (Blackwell architecture, sm_120).

## Changes Made

### 1. PyTorch API Compatibility Fix (`slam3r/pos_embed/curope/kernels.cu`)

**Issue**: PyTorch 2.9+ deprecated the `.type()` method.

**Fix**: Line 101
```cpp
// Before
AT_DISPATCH_FLOATING_TYPES_AND_HALF(tokens.type(), "rope_2d_cuda", ...

// After  
AT_DISPATCH_FLOATING_TYPES_AND_HALF(tokens.scalar_type(), "rope_2d_cuda", ...
```

### 2. RTX 5090 Architecture Support (`slam3r/pos_embed/curope/setup.py`)

**Issue**: RoPE CUDA kernels did not include sm_120 (RTX 5090) architecture.

**Fix**: Lines 11-18
```python
all_cuda_archs = [
    '-gencode', 'arch=compute_80,code=sm_80',   # A100
    '-gencode', 'arch=compute_86,code=sm_86',   # RTX 3090
    '-gencode', 'arch=compute_89,code=sm_89',   # RTX 4090
    '-gencode', 'arch=compute_90,code=sm_90',   # H100
    '-gencode', 'arch=compute_100,code=sm_100', # Future GPUs
    '-gencode', 'arch=compute_120,code=sm_120', # RTX 5090 ⭐
]
```

## Requirements

- **CUDA Toolkit**: 13.0 or higher
- **PyTorch**: 2.9.1+cu130 or higher
- **GPU Driver**: 580.x or higher
- **GPU**: NVIDIA RTX 5090 (sm_120)

## Installation

### 1. Install CUDA 13.0 Toolkit

```bash
# Add CUDA repository
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get install cuda-toolkit-13-0
```

### 2. Set Environment Variables

```bash
export CUDA_HOME=/usr/local/cuda-13.0
export PATH=/usr/local/cuda-13.0/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-13.0/lib64:$LD_LIBRARY_PATH
```

### 3. Create Conda Environment

```bash
conda create -n slam3r python=3.11 -y
conda activate slam3r
```

### 4. Install PyTorch 2.9.1+cu130

```bash
pip install torch==2.9.1 torchvision==0.24.1 torchaudio==2.9.1 \
    --index-url https://download.pytorch.org/whl/cu130
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
pip install -r requirements_optional.txt
```

### 6. Compile RoPE CUDA Kernels

```bash
cd slam3r/pos_embed/curope
python setup.py build_ext --inplace
```

## Verification

Test that RTX 5090 is properly supported:

```python
import torch
print(f"PyTorch: {torch.__version__}")
print(f"CUDA: {torch.version.cuda}")
print(f"GPU: {torch.cuda.get_device_name(0)}")
print(f"Architectures: {torch.cuda.get_arch_list()}")
print(f"sm_120 supported: {'sm_120' in torch.cuda.get_arch_list()}")

# Test RoPE CUDA kernel
from slam3r.pos_embed import curope
print("✅ RoPE CUDA kernel loaded successfully")
```

Expected output:
```
PyTorch: 2.9.1+cu130
CUDA: 13.0
GPU: NVIDIA GeForce RTX 5090
Architectures: [..., 'sm_120', 'compute_120']
sm_120 supported: True
✅ RoPE CUDA kernel loaded successfully
```

## Performance

Tested on RTX 5090 with a 1122-frame video:
- **Processing Speed**: ~6 FPS
- **GPU Utilization**: 100%
- **Memory Usage**: ~30GB
- **Point Cloud Quality**: Average confidence 53.39

## Troubleshooting

### Error: "no kernel image is available for execution on the device"

**Cause**: RoPE kernels not compiled with sm_120 support.

**Solution**: Verify `setup.py` includes sm_120 and recompile:
```bash
cd slam3r/pos_embed/curope
rm -rf build *.so
python setup.py build_ext --inplace
```

### Error: "CUDA version mismatch"

**Cause**: System CUDA toolkit version doesn't match PyTorch CUDA version.

**Solution**: 
- Install CUDA 13.0 toolkit
- Set `CUDA_HOME=/usr/local/cuda-13.0`

## Compatibility

| GPU | Architecture | Support |
|-----|-------------|---------|
| RTX 5090 | Blackwell (sm_120) | ✅ Full |
| RTX 4090 | Ada (sm_89) | ✅ Full |
| H100 | Hopper (sm_90) | ✅ Full |
| A100 | Ampere (sm_80) | ✅ Full |
| RTX 3090 | Ampere (sm_86) | ✅ Full |

## Contributing

If you encounter issues with RTX 5090 or have improvements, please:
1. Open an issue with your GPU model and driver version
2. Include error messages and `nvidia-smi` output
3. Submit a PR with fixes

## Acknowledgments

- Original SLAM3R: [PKU-VCL-3DV/SLAM3R](https://github.com/PKU-VCL-3DV/SLAM3R)
- RTX 5090 support added by the community
- Tested on AutoDL platform with Driver 580.76.05

## License

Same as original SLAM3R project (see LICENSE file).

---

**Status**: ✅ Production Ready (Tested 2025-11-19)
