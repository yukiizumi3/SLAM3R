# CUDA 13.0 Toolkit 安装方式对比

## 📦 两种安装方式

### 方式 1: deb (local) - 本地包
```
下载: cuda-repo-ubuntu2204-13-0-local_13.0.0-xxx_amd64.deb
大小: 3.5-4.0 GB
```

**特点**:
✅ 包含所有组件（一次下载）
✅ 安装时不需要网络
✅ 安装速度快
✅ 适合网络不稳定环境
❌ 占用更多磁盘空间（下载+安装）
❌ 下载时间长

**磁盘占用**:
- 下载包: ~4GB
- 安装后: ~6-8GB
- 临时占用: ~10-12GB（安装完可删除 deb）

### 方式 2: deb (network) - 网络安装 ⭐ 推荐
```
下载: cuda-repo-ubuntu2204-13-0_13.0.0-xxx_amd64.deb
大小: 2-5 MB
```

**特点**:
✅ 初始下载极小（几MB）
✅ 可选择性安装组件
✅ 节省磁盘空间
✅ 自动获取最新更新
❌ 需要稳定网络
❌ 安装时间稍长（在线下载）

**磁盘占用**:
- 下载包: ~5MB
- 安装后: ~6-8GB
- 临时占用: ~6-8GB

## 🎯 您的情况分析

### 当前环境
- 系统盘可用: 14GB
- 网络状况: AutoDL 平台（通常稳定）
- 目标: 安装 CUDA 13.0 toolkit

### 推荐: deb (network) ⭐

**原因**:
1. **磁盘空间有限**: local 包需要 ~12GB 临时空间
2. **只需要 toolkit**: 不需要安装驱动（已有）
3. **网络稳定**: AutoDL 平台网络可靠
4. **灵活性**: 可以选择不安装某些组件

## 📋 安装步骤（network 方式）

### 1. 下载并安装仓库包
```bash
cd /tmp
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-ubuntu2204.pin
sudo mv cuda-ubuntu2204.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/13.0.0/local_installers/cuda-repo-ubuntu2204-13-0_13.0.0-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu2204-13-0_13.0.0-1_amd64.deb
sudo apt-get update
```

### 2. 安装 CUDA toolkit（不含驱动）
```bash
sudo apt-get install cuda-toolkit-13-0
# 只安装 toolkit，不安装驱动
```

### 3. 设置环境变量
```bash
echo 'export PATH=/usr/local/cuda-13.0/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda-13.0/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

## ⚠️ 重要提示

### CUDA 13.0 可用性问题

我刚才查看发现 **CUDA 13.0 可能尚未正式发布**！

让我确认一下您的驱动版本:
```bash
nvidia-smi
# Driver Version: 580.76.05
# CUDA Version: 13.0
```

**驱动版本 580.x** 是非常新的版本（2025年）

**可能的情况**:
1. CUDA 13.0 在测试/预览阶段
2. AutoDL 提供了最新驱动
3. 官方 toolkit 可能还未发布

## 🔍 建议先确认

在安装前，让我帮您确认 CUDA 13.0 toolkit 是否可用。

如果不可用，**最佳替代方案**:
```bash
# 降级到 PyTorch cu124
pip install torch==2.9.1+cu124
# 这样可以使用现有的 CUDA 12.4 toolkit
```

**或者**:
```bash
# 安装 CUDA 12.8 toolkit（如果可用）
# 使用 PyTorch cu128
```

---

**下一步**: 让我先检查 CUDA 13.0 是否真的可以下载
