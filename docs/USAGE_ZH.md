# MeaGuard-CT 使用说明

本文档对应仓库当前可执行的工程基线。README 中标记为 Paper roadmap
的功能尚未包含在当前命令行流程中。

## 1. 输入文件

建议在仓库根目录准备：

```text
input/
├── source_16bit.tif
├── generative_candidate.png
└── measurement_guide_16bit.tif   # 可选
```

- `source_16bit.tif`：原始二维、单通道、整数类型工业 CT 图像，是原生
  尺寸和几何坐标的依据。
- `generative_candidate.png`：外部生成模型给出的完整视野增强候选。
- `measurement_guide_16bit.tif`：可选的盲去噪测量 guide，宽高必须与
  原图完全一致，程序不会对它进行缩放。

生成候选可以与原图尺寸不同，程序会在所有几何处理之前校正到原图
尺寸；但候选与原图宽高比的相对误差默认不得超过 1%。候选不得裁剪、
补边、旋转、改变视角或缺失中央块。

## 2. 本地 Python 安装

推荐 Python 3.11：

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-cpu.txt
```

Windows PowerShell：

```powershell
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements-cpu.txt
```

## 3. 使用已有 guide

这是速度最快、论文回归实验最稳定的路径：

```bash
python app/run_pipeline.py \
  --source input/source_16bit.tif \
  --generated input/generative_candidate.png \
  --guide input/measurement_guide_16bit.tif \
  --outdir output
```

若 `output/` 中已有本流程生成的结果，可显式增加：

```text
--overwrite
```

该参数只删除流程管理的阶段目录和最终结果文件，不删除输出目录中的
其他无关文件。

## 4. 自动训练当前图像的盲去噪 guide

不传 `--guide` 时，程序会针对当前原图训练自监督 guide：

```bash
python app/run_pipeline.py \
  --source input/source_16bit.tif \
  --generated input/generative_candidate.png \
  --outdir output \
  --blind-iterations 600 \
  --blind-device auto \
  --seed 29
```

`auto` 的设备顺序为 CUDA、Apple MPS、CPU。不同计算后端不保证神经
网络训练结果逐位一致；精确回归建议固定设备并保存预计算 guide。

## 5. Docker CPU

使用预计算 guide：

```bash
docker compose build enhance
docker compose run --rm enhance
```

自动训练 guide：

```bash
docker compose --profile train-guide run --rm enhance-auto-guide
```

运行测试：

```bash
docker compose build tests
docker compose run --rm tests
```

## 6. Docker CUDA

CUDA 容器需要 Linux、NVIDIA 驱动、NVIDIA Container Toolkit，并且宿主机
能够通过 Docker 访问 GPU：

```bash
docker build -f Dockerfile.cuda -t meaguard-ct:cuda .

docker run --rm --gpus all \
  -v "${PWD}/input:/data/input:ro" \
  -v "${PWD}/output:/data/output" \
  meaguard-ct:cuda \
  --source /data/input/source_16bit.tif \
  --generated /data/input/generative_candidate.png \
  --outdir /data/output \
  --geometry-config /workspace/config/reference_geometry.json \
  --blind-iterations 600 \
  --blind-device cuda \
  --seed 29 \
  --overwrite
```

macOS Docker Desktop 不能使用 NVIDIA CUDA 镜像。Apple Silicon 的 MPS
应通过本地 Python 环境运行。

## 7. 几何配置

默认配置为：

```text
config/reference_geometry.json
```

ROI 坐标格式：

```text
[y0, y1, x0, x1]
```

上下端点搜索范围格式：

```text
[start, stop]
```

处理新的稳定工位或构图时：

1. 复制默认 JSON 为新的工位配置；
2. 设置配置的参考宽度和高度；
3. 左右 body ROI 应落在层纹平直且可测量的主体区域；
4. top/bottom range 应覆盖真实端点，但不要吸附到设备外框；
5. `central_lock_roi` 必须覆盖完整中央块；
6. 在多张代表性图像上运行；
7. 检查结构 overlay 和 writable mask；
8. 人工确认层纹数量、对应关系、端点和保护区；
9. 审核完成后再固定为该工位的配置。

调用自定义配置：

```bash
python app/run_pipeline.py \
  --source input/source_16bit.tif \
  --generated input/generative_candidate.png \
  --guide input/measurement_guide_16bit.tif \
  --geometry-config config/my_station_geometry.json \
  --outdir output
```

仓库还包含两个已观察构图的起始示例：

- `config/open_layout_2200x1600.example.json`；
- `config/framed_layout_2200x1600.example.json`。

它们不是对所有数据均有效的通用配置，使用前仍需逐工位审核。

## 8. 主要参数

| 参数 | 默认值 | 作用 |
|---|---:|---|
| `--source` | 必填 | 原始 CT |
| `--generated` | 必填 | 外部生成候选 |
| `--guide` | 空 | 已有的原生尺寸 guide |
| `--outdir` | 必填 | 结果目录 |
| `--geometry-config` | 默认配置 | 工位/构图几何配置 |
| `--blind-iterations` | `600` | 逐图 guide 训练迭代数 |
| `--blind-device` | `auto` | `auto/cpu/cuda/mps` |
| `--seed` | `29` | guide 训练随机种子 |
| `--max-generated-aspect-ratio-error` | `0.01` | 生成候选宽高比误差上限 |
| `--overwrite` | 关闭 | 替换本流程管理的旧结果 |

不要仅为了让错误构图能够运行而放宽宽高比阈值或增大最大形变量。

## 9. 输出与审计

```text
output/
├── 01_source_sized_generation/
├── 02_blind_guide/
├── 03_structure_guidance/
├── FINAL_enhanced_<W>x<H>.png
├── FINAL_enhanced_<W>x<H>_16bit.tif
└── RUN_MANIFEST.json
```

重点检查：

- `AUDIT_measured_structure_overlay.png`：层纹和端点是否测对；
- `AUDIT_native_warp_write_mask.png`：允许改动区域是否覆盖正确；
- `native_structure_warp_metrics.json`：全部候选与准入结果；
- `RUN_MANIFEST.json`：输入哈希、尺寸锁定、guide 来源、候选选择和最终
  输出哈希。

`selected strength = 0` 是允许的保护性结果，表示没有对生成候选进行
结构 warp，并不表示输出回到了原始 CT。

## 10. 输出使用边界

- PNG 用于查看和对比。
- TIFF 是归一化 uint16 的 measurement-assist 载体。
- 如果外部生成候选来自 8-bit 图像，写入 uint16 容器不会恢复探测器
  动态范围或产生新的物理灰度信息。
- 当前流程完成只表示通过已配置的软件检查，不表示获得物理计量认证。
- 新工位、新材料或不同结构必须重新验证配置。
- 不要将运行 manifest 中可能包含的业务文件名和绝对路径直接发布。

## 11. 常见问题

### 生成候选宽高比不通过

重新生成具有完整原始视野和构图的候选。不要用提高阈值来掩盖裁剪、
旋转或透视差异。

### guide 尺寸不一致

不要缩放 guide，应由同一张原生原图重新生成。

### 自动 guide 无合格候选

检查 target/body ROI、端点范围、原图归一化以及生成候选构图。该阶段
在无合格候选时停止属于预期保护行为。

### 结构阶段选择强度 0

表示所有非零 warp 都未通过当前守护条件；这是正常的 no-warp 回退，
不是运行失败。

### CUDA 不可用

检查驱动、NVIDIA Container Toolkit、`--gpus all` 和
`torch.cuda.is_available()`。
