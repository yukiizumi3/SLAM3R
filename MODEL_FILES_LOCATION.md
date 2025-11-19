# SLAM3R 模型文件位置说明

## 📂 模型存储位置

### 主缓存目录
```
/root/.cache/huggingface/hub/
```

### 具体模型位置

#### 1. Image-to-Points 模型 (i2p)
```
路径: /root/.cache/huggingface/hub/models--siyan824--slam3r_i2p/
大小: 3.97 GB

关键文件:
├── snapshots/cc168f3855052a207a579cc6f421b110cd75db7e/
│   ├── config.json                    # 模型配置文件
│   └── model.safetensors (2.0 GB)    # 模型权重文件
```

#### 2. Local-to-World 模型 (l2w)
```
路径: /root/.cache/huggingface/hub/models--siyan824--slam3r_l2w/
大小: 1.72 GB

关键文件:
├── snapshots/4abb40ec5fb423d0beb0a2bc0804dfa603123cff/
│   ├── config.json                    # 模型配置文件
│   └── model.safetensors (879.8 MB)  # 模型权重文件
```

## 📊 存储信息

| 模型 | 大小 | 权重格式 | 参数量 |
|------|------|----------|--------|
| Image-to-Points | 3.97 GB | safetensors | 532,934,913 |
| Local-to-World | 1.72 GB | safetensors | 230,624,000 |
| **总计** | **5.69 GB** | - | **763,558,913** |

## 🔧 使用场景

### 查看模型文件
```bash
# 列出所有 SLAM3R 模型
ls -lh /root/.cache/huggingface/hub/ | grep slam3r

# 查看 i2p 模型详情
ls -lh /root/.cache/huggingface/hub/models--siyan824--slam3r_i2p/snapshots/*/

# 查看 l2w 模型详情
ls -lh /root/.cache/huggingface/hub/models--siyan824--slam3r_l2w/snapshots/*/
```

### 手动加载模型
```python
from slam3r.models import Image2PointsModel, Local2WorldModel

# 会自动从缓存加载，无需重新下载
i2p_model = Image2PointsModel.from_pretrained('siyan824/slam3r_i2p')
l2w_model = Local2WorldModel.from_pretrained('siyan824/slam3r_l2w')
```

### 清理缓存（如需重新下载）
```bash
# 删除特定模型
rm -rf /root/.cache/huggingface/hub/models--siyan824--slam3r_i2p
rm -rf /root/.cache/huggingface/hub/models--siyan824--slam3r_l2w

# 或清理整个 HuggingFace 缓存（慎用）
rm -rf /root/.cache/huggingface/hub/*
```

### 备份模型
```bash
# 创建备份目录
mkdir -p /root/autodl-tmp/slam3r/model_backup

# 备份模型
cp -r /root/.cache/huggingface/hub/models--siyan824--slam3r_i2p \
      /root/autodl-tmp/slam3r/model_backup/

cp -r /root/.cache/huggingface/hub/models--siyan824--slam3r_l2w \
      /root/autodl-tmp/slam3r/model_backup/
```

## 💡 说明

1. **SafeTensors 格式**: 更安全、更快速的权重存储格式
2. **自动缓存**: HuggingFace Hub 会自动管理模型缓存
3. **离线使用**: 模型下载后可离线使用（设置 `export HF_ENDPOINT=https://hf-mirror.com`）
4. **版本管理**: snapshots 目录中的哈希值是模型的版本标识

## 🌐 模型来源

- HuggingFace Hub: https://huggingface.co/siyan824
- i2p 模型: https://huggingface.co/siyan824/slam3r_i2p
- l2w 模型: https://huggingface.co/siyan824/slam3r_l2w

## 📝 环境变量

可以通过以下环境变量自定义缓存位置：

```bash
# 设置 HuggingFace 缓存目录
export HF_HOME=/your/custom/path

# 或者设置 Hub 缓存
export HUGGINGFACE_HUB_CACHE=/your/custom/path

# 使用国内镜像加速
export HF_ENDPOINT=https://hf-mirror.com
```

---

**提示**: 模型文件较大，请确保有足够的磁盘空间（至少 6GB）。
