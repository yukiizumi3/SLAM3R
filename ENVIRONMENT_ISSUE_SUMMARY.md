# SLAM3R 环境问题总结

## 📊 系统环境信息

### GPU 信息
- **显卡型号**: NVIDIA GeForce RTX 5090
- **计算能力**: sm_120 (Compute Capability 12.0)
- **GPU 架构**: Blackwell (NVIDIA 最新一代架构)
- **显存**: 未知（RTX 5090 通常为 32GB）
- **CUDA 驱动版本**: 12.4

### 软件环境
- **操作系统**: Linux 5.15.0-78-generic
- **Python**: 3.11.14
- **Conda 环境**: slam3r
- **系统 CUDA**: 12.4 (位于 /root/autodl-tmp/cuda-12.4/)

### PyTorch 环境
- **PyTorch 版本**: 2.5.0+cu121
- **TorchVision**: 0.20.1+cu121
- **TorchAudio**: 2.5.1+cu121
- **PyTorch CUDA 版本**: 12.1 (编译时)
- **支持的计算能力**: sm_50, sm_60, sm_70, sm_75, sm_80, sm_86, sm_90

### 其他关键库
- **xformers**: 0.0.28.post2
- **open3d**: 0.19.0
- **gradio**: 5.49.1
- **HuggingFace Hub**: 使用国内镜像 (hf-mirror.com)

## ⚠️ 核心问题

### 问题描述
```
RuntimeError: CUDA error: no kernel image is available for execution on the device
```

### 问题原因
**计算能力不匹配**：
- RTX 5090 的计算能力是 **sm_120** (Blackwell 架构)
- PyTorch 2.5.0 编译时最高支持到 **sm_90** (Hopper 架构)
- PyTorch 的 CUDA 内核没有为 sm_120 编译，无法在 RTX 5090 上直接运行

### 具体表现
1. ✅ CUDA 可以被检测到 (`torch.cuda.is_available() = True`)
2. ✅ GPU 设备可以被识别 (`torch.cuda.get_device_name(0) = 'NVIDIA GeForce RTX 5090'`)
3. ⚠️ PyTorch 发出警告：
   ```
   NVIDIA GeForce RTX 5090 with CUDA capability sm_120 is not compatible 
   with the current PyTorch installation.
   ```
4. ❌ 运行 CUDA 内核时崩溃：`no kernel image is available for execution`

### 兼容性矩阵

| 组件 | 版本/型号 | 计算能力 | 状态 |
|------|----------|---------|------|
| GPU | RTX 5090 | sm_120 | ✅ 最新 |
| 系统 CUDA | 12.4 | - | ✅ 最新 |
| PyTorch | 2.5.0+cu121 | sm_50~sm_90 | ⚠️ 不支持 sm_120 |
| xformers | 0.0.28.post2 | - | ⚠️ 依赖 PyTorch |

## 💡 解决方案

### 方案 1：使用 PTX JIT 编译（推荐）
通过环境变量强制运行时编译：

```bash
export CUDA_FORCE_PTX_JIT=1
export TORCH_CUDA_ARCH_LIST="9.0"
```

**优点**：
- 无需重新安装
- 首次运行会编译缓存，后续运行更快
- 兼容性最好

**缺点**：
- 首次运行较慢（需要 JIT 编译）
- 可能存在性能损失（未针对 sm_120 优化）

### 方案 2：降级到支持的 GPU 或等待 PyTorch 更新
- 使用旧款 GPU (如 RTX 4090, sm_89)
- 等待 PyTorch 发布支持 sm_120 的版本

**当前状态**：
- PyTorch 2.5.x 系列不支持 sm_120
- 需要等待 PyTorch 2.6+ 或更新版本

### 方案 3：从源码编译 PyTorch
自定义编译支持 sm_120 的 PyTorch

**缺点**：
- 编译时间长（数小时）
- 复杂度高
- 可能遇到其他兼容性问题

## 📋 测试场景

### 已测试成功
1. ✅ 模型加载（CPU/GPU）
2. ✅ 模型参数查询
3. ✅ 视频文件识别和打开
4. ✅ 在线模式启动

### 测试失败
1. ❌ GPU 推理（CUDA 内核执行失败）

### 未测试
1. ⏸️ CPU 推理（理论上可行，但速度极慢）
2. ⏸️ PTX JIT 模式下的 GPU 推理

## 🎯 建议操作

### 立即可尝试
1. **PTX JIT 模式**：最简单快速的解决方案
   ```bash
   export CUDA_FORCE_PTX_JIT=1
   ```

2. **降低模型复杂度**：减少内存和计算需求
   ```bash
   --keyframe_stride 10  # 增加采样间隔
   --num_points_save 500000  # 减少保存点数
   ```

### 长期方案
1. 等待 PyTorch 官方支持 RTX 50 系列
2. 监控 PyTorch nightly 版本更新
3. 考虑使用 Docker 容器部署最新 PyTorch

## 📝 相关链接

- PyTorch CUDA 兼容性: https://pytorch.org/get-started/locally/
- NVIDIA Compute Capability: https://developer.nvidia.com/cuda-gpus
- PyTorch Issue Tracker: https://github.com/pytorch/pytorch/issues
- xformers CUDA 支持: https://github.com/facebookresearch/xformers

---

**更新时间**: 2025-11-19
**环境**: AutoDL 平台
**项目**: SLAM3R (CVPR 2025)
