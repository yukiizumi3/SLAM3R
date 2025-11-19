# SLAM3R 使用指南（命令行模式）

## ✅ 环境配置完成

所有依赖和模型已成功安装配置！

## 🚀 快速开始

### 1. 激活环境

```bash
conda activate slam3r
cd /root/autodl-tmp/slam3r
export HF_ENDPOINT=https://hf-mirror.com  # 使用国内镜像加速模型加载
```

### 2. 准备输入数据

SLAM3R 支持三种输入方式：

#### 方式 A：图像目录
```bash
# 将您的图像序列放在一个目录中
mkdir -p data/test/my_scene
# 复制您的图像到 data/test/my_scene/
```

#### 方式 B：视频文件
```bash
# 直接使用视频文件
# 支持常见格式：mp4, avi, mov 等
```

#### 方式 C：网络摄像头
```bash
# 使用 URL: http://username:password@ip:port
```

### 3. 运行重建

#### 基础重建（推荐参数）

```bash
python recon.py \
--test_name "my_test" \
--dataset "data/test/my_scene" \
--gpu_id -1 \
--keyframe_stride 3 \
--win_r 5 \
--num_scene_frame 10 \
--initial_winsize 5 \
--conf_thres_l2w 12 \
--conf_thres_i2p 1.5 \
--num_points_save 1000000 \
--update_buffer_intv 1 \
--buffer_size 100 \
--buffer_strategy "reservoir" \
--max_num_register 10
```

#### 在线重建模式

```bash
python recon.py \
--test_name "my_test_online" \
--dataset "data/test/my_scene" \
--online \
--retrieve_freq 10 \
--save_online
```

#### 使用视频文件

```bash
python recon.py \
--test_name "video_test" \
--dataset "path/to/your/video.mp4" \
--keyframe_stride 3 \
--conf_thres_l2w 12 \
--conf_thres_i2p 1.5
```

### 4. 输出结果

重建结果默认保存在 `results/` 目录：

```
results/
└── my_test/
    ├── final_reconstruction.ply    # 最终3D点云
    ├── preds/                      # 每帧预测结果（如果使用 --save_preds）
    └── logs/                       # 日志文件
```

## 📊 关键参数说明

| 参数 | 说明 | 推荐值 |
|------|------|--------|
| `--test_name` | 测试名称（必需） | - |
| `--dataset` | 输入数据路径（必需） | - |
| `--keyframe_stride` | 关键帧采样步长，-1为自适应 | 3-20 |
| `--conf_thres_i2p` | I2P模型置信度阈值 | 1.5 |
| `--conf_thres_l2w` | L2W模型置信度阈值 | 10-12 |
| `--num_points_save` | 保存的点数量 | 1000000 |
| `--online` | 在线重建模式 | - |
| `--save_preds` | 保存每帧预测 | - |

## 🎯 使用场景建议

### 室内场景（Replica风格）
```bash
--keyframe_stride 20
--conf_thres_i2p 1.5
--conf_thres_l2w 10
```

### 户外场景
```bash
--keyframe_stride 3
--conf_thres_i2p 1.5
--conf_thres_l2w 12
--keyframe_adapt_min 1
--keyframe_adapt_max 20
```

### 实时在线重建
```bash
--online
--retrieve_freq 10
--save_online
--buffer_size 100
```

## 📝 示例命令

### 示例 1：重建图像序列

```bash
# 假设您有一个图像目录：data/my_room/
python recon.py \
--test_name "room_reconstruction" \
--dataset "data/my_room" \
--keyframe_stride 5 \
--num_points_save 2000000 \
--save_preds
```

### 示例 2：视频重建

```bash
python recon.py \
--test_name "video_scene" \
--dataset "data/videos/scene.mp4" \
--keyframe_stride -1  # 自适应
--save_each_frame
```

## 🔧 高级选项

### 自适应关键帧选择
```bash
--keyframe_stride -1 \
--keyframe_adapt_min 1 \
--keyframe_adapt_max 20 \
--keyframe_adapt_stride 1
```

### 缓冲区策略
```bash
--buffer_size 100  # 限制缓冲区大小
--buffer_strategy "reservoir"  # 或 "fifo"
```

### 保存选项
```bash
--save_preds          # 保存所有预测
--save_for_eval       # 保存用于评估的数据
--save_each_frame     # 逐帧保存
--save_all_views      # 保存所有视角
```

## 🐛 故障排除

### 1. 内存不足
- 减少 `--num_points_save`
- 限制 `--buffer_size`
- 增大 `--keyframe_stride`

### 2. 重建质量差
- 调整 `--conf_thres_i2p` 和 `--conf_thres_l2w`
- 减小 `--keyframe_stride`
- 增加 `--num_scene_frame`

### 3. 处理速度慢
- 增大 `--keyframe_stride`
- 减小 `--num_scene_frame`
- 使用 `--online` 模式

## 📚 更多资源

- 项目 README: `/root/autodl-tmp/slam3r/README.md`
- 论文: https://arxiv.org/abs/2412.09401
- GitHub: https://github.com/PKU-VCL-3DV/SLAM3R

## 💡 提示

1. **首次运行**: 模型会自动下载，请确保网络连接正常
2. **GPU 内存**: RTX 5090 有充足的显存，可以处理大规模场景
3. **结果可视化**: 使用 MeshLab、CloudCompare 或 Open3D 打开 .ply 文件
4. **数据格式**: 支持 jpg、png 等常见图像格式

祝您使用愉快！🎉

