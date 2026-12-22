在 Ubuntu + RTX 5070 Ti 上，用 **Docker Compose** 搭一套 **Frigate**（Web 管理后台 + 多路拉流 + 警戒区画框）+ **Mosquitto**（消息总线）+ **Ollama**（视觉大模型二次复核），就能完整替代迈思盒子的 Web 平台，且没有通道授权限制。

以下是完整的落地步骤，按顺序执行即可。

---

## 第一步：准备 Ubuntu 基础环境与显卡解码补丁

确保宿主机已安装 Ubuntu Server 22.04/24.04、NVIDIA 驱动、Docker 及 `nvidia-container-toolkit`。

### 1. 验证容器能否调用 5070 Ti

```bash
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

> **验证标准**：终端正常打印出 RTX 5070 Ti 及 16GB 显存信息，说明 GPU 穿透成功。

### 2. 解除消费级显卡的硬解码路数限制（64 路必做）

NVIDIA 消费级显卡默认限制同时硬解码（NVDEC）会话数，上 64 路前需在宿主机打开源补丁：

```bash
git clone [https://github.com/keylase/nvidia-patch.git](https://github.com/keylase/nvidia-patch.git)
cd nvidia-patch && sudo bash patch.sh
```

> **验证标准**：脚本输出 `Patched successfully!` 且无报错。

> [!NOTE]
> `keylase/nvidia-patch` 对不同驱动版本有适配周期，执行前建议先核对仓库说明是否支持当前驱动版本；同时 RTX 5070 Ti（Blackwell 架构）若遇容器 CUDA/TensorRT 报错，可将测试镜像与 Frigate 镜像更新至支持 CUDA 12.8+ 的较新版本。

---

## 第二步：一键拉起核心服务（Web 后台 + MQTT + 视觉大模型）

### 1. 创建项目目录与基础配置文件

```bash
mkdir -p /opt/ai-monitor/{frigate/config,frigate/storage,mosquitto/config,ollama}
cat << 'EOF' > /opt/ai-monitor/mosquitto/config/mosquitto.conf
listener 1883
allow_anonymous true
EOF
```

### 2. 创建 `/opt/ai-monitor/docker-compose.yml`

```yaml
services:
  mosquitto:
    image: eclipse-mosquitto:2
    container_name: mosquitto
    restart: unless-stopped
    ports:
      - "1883:1883"
    volumes:
      - ./mosquitto/config:/mosquitto/config

  frigate:
    image: ghcr.io/blakeblackshear/frigate:stable-tensorrt
    container_name: frigate
    privileged: true
    restart: unless-stopped
    shm_size: "2gb" # 64路建议给到 2GB~4GB 共享内存
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - ./frigate/config:/config
      - ./frigate/storage:/media/frigate
    ports:
      - "5000:5000"   # Web 管理后台端口
      - "8554:8554"   # RTSP 转发端口
    environment:
      - YOLO_MODELS=yolov7-320 # 首次启动自动构建 TensorRT 引擎

  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    volumes:
      - ./ollama:/root/.ollama
    ports:
      - "11434:11434"
```

### 3. 启动服务

```bash
cd /opt/ai-monitor && docker compose up -d
```

> **验证标准**：执行 `docker compose ps` 确认三个容器均为 `Up` 状态；浏览器打开 `http://<服务器IP>:5000`，能正常进入 Frigate 的 Web 后台（右上角设置可切换为简体中文）。

---

## 第三步：接入摄像头与画警戒区域

### 1. 编辑 `/opt/ai-monitor/frigate/config/config.yml`

先配 2 路测试，跑通后再批量复制：

```yaml
mqtt:
  enabled: true
  host: mosquitto

# 启用 5070 Ti TensorRT 推理
detectors:
  tensorrt:
    type: tensorrt
    device: 0

# 启用 NVIDIA 硬件解码，大幅降低 CPU 占用
# 若前端摄像头为 H.265 码流，请改为 preset-nvidia-h265 或按摄像头单独指定
ffmpeg:
  hwaccel_args: preset-nvidia-h264

cameras:
  # 示例1：通道/仓库（查人员闯入）—— 用子码流检测，省算力
  warehouse_01:
    ffmpeg:
      inputs:
        - path: rtsp://admin:密码@192.168.1.103:554/Streaming/Channels/102
          roles:
            - detect
        - path: rtsp://admin:密码@192.168.1.103:554/Streaming/Channels/101
          roles:
            - record
    detect:
      width: 1280
      height: 720
      fps: 5 # 监控分析 5fps 足够，没必要 25fps
    objects:
      track:
        - person
    snapshots:
      enabled: true

  # 示例2：重点工位（查玩手机）—— 直接用高清流抓拍
  workstation_01:
    ffmpeg:
      inputs:
        - path: rtsp://admin:密码@192.168.1.101:554/Streaming/Channels/101
          roles:
            - detect
            - record
    detect:
      width: 1920
      height: 1080
      fps: 2
    objects:
      track:
        - person
    snapshots:
      enabled: true
```

### 2. 在 Web 界面画警戒区域（ROI）

1. 修改完配置后重启 Frigate：
   ```bash
   docker compose restart frigate
   ```
2. 进入浏览器 `http://<服务器IP>:5000` -> **设置** -> **配置编辑器 / 区域与遮罩（Masks & Zones）**，直接用鼠标在画面上点选多边形，画完点击保存即可，不需要手写坐标。

> **验证标准**：在 Web 首页能看到实时画面，有人走过时画面上出现 `person` 识别框，且左侧“事件/抓拍”列表里开始生成带图记录。

---

## 第四步：落地“玩手机”与“烟火报警”

Frigate 默认模型已直接解决人员闯入和抓拍/录像留存，剩下两个专项需求这样接：

### 1. 拉取本地视觉大模型（专攻“玩手机”防误报）

```bash
docker exec -it ollama ollama pull qwen2.5vl:7b
```

* **实现逻辑**：工位摄像头检测到 `person` 停留超过设定秒数时，Frigate 会往 MQTT 发一条事件消息；写一个轻量的 Python 脚本订阅该 MQTT 主题，自动拉取 Frigate 的高清抓拍图发给 `http://localhost:11434/api/generate`（提示词：“判断图中工人是否正在手持或低头看手机，只回答是或否”）。确认后再推送到企业微信或触发 IP 音柱喊话，准确率远高于纯 YOLO 模型。
* **验证标准**：执行 `docker exec -it ollama ollama list`，能看到 `qwen2.5vl:7b` 已就绪。

> [!TIP]
> 64 路场景下 16GB 显存会比较紧凑（`qwen2.5vl:7b` 常驻约 6～8GB），建议 Python 联动脚本使用**队列串行处理**事件并控制并发，避免多路同时触发导致显存溢出（OOM）。

### 2. 烟雾与火灾报警（两种方案）

* **方案 A（推荐，最省事）**：复用上面的 Ollama 视觉大模型，对重点防火区域的摄像头每 5–10 秒定时抽帧问一次“画面中是否有明火或异常浓烟”，几乎零误报（能分清电焊火花、蒸汽和真着火）。
* **方案 B（纯 YOLO 实时检测）**：下载开源的烟火 YOLO 权重（ONNX/TensorRT 格式），在 Frigate 或独立 Python 进程里加载，适合需要毫秒级响应的场景。
