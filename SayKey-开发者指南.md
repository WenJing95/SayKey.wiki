# SayKey 开发者指南

本指南将帮助您在本地机器上为开发目的设置 SayKey。

## 依赖

- Python 3.10
- Node.js（最新的 LTS 版本）
- Git

## 设置开发环境

### 1. 克隆仓库

```bash
git clone https://github.com/WenJing95/SayKey.git
cd SayKey
```

### 2. 创建后端开发环境

```bash
cd ./backend
cd CT-Transformer-punctuation
pip install -e .
pip install -r requirements.txt
```

启动后端服务器：

```bash
python main.py --sense-voice=./sherpa-onnx/model.int8.onnx --tokens=./sherpa-onnx/tokens.txt
```

启动服务器后，你将看这样的输出：
```
SayKey is running. Hold ctrl+q to start recording, release to recognize.
Important: Ensure the cursor is in the desired input location before using voice typing.
INFO:     Uvicorn running on http://localhost:58652 (Press CTRL+C to quit)
```

根据提示，你可以按住 `ctrl+q` 开始录音，松开 `ctrl+q` 进行识别

#### 命令行参数

必需参数：

- `--tokens`：语音识别模型所需的 tokens.txt 文件路径。
- `--sense-voice`：SenseVoice 的 model.onnx 文件路径。

可选参数：

- `--num-threads`：线程数（默认：4）。
- `--microphone-index`：要使用的麦克风索引。如果未指定，则使用默认系统麦克风。
- `--hotkey`：开始录音的热键组合（默认：ctrl+q）。
- `--api-port`：API 服务器的端口号（默认：58652）。
- `--punc-model-dir`：标点模型文件的目录路径（默认：./punc-onnx）。
- `--host`：API 服务器绑定的主机地址（默认：localhost）。

#### API 端点

提供了几个用于交互和配置的 API 。所有端点都可以通过 HTTP 请求访问，服务器运行在指定的 `--api-port`（默认为 58652）上。

##### 1. 保活端点

- URL: `GET /ping`
- 描述：检查后端服务器是否正在运行。
- 响应：

  ```json
  {
    "status": "alive"
  }
  ```

- 示例：

  ```bash
  curl http://localhost:58652/ping
  ```

##### 2. 列出音频设备

- URL: `GET /list_audio_devices`
- 描述：检索可用音频输入设备的列表。
- 响应示例：

  ```json
  {
    "devices": [
      {
        "index": 0,
        "name": "Microphone (Realtek High Definition Audio)",
        "is_current": true
      },
      {
        "index": 1,
        "name": "Stereo Mix (Realtek High Definition Audio)",
        "is_current": false
      }
    ]
  }
  ```

- 示例：

  ```bash
  curl http://localhost:58652/list_audio_devices
  ```

##### 3. 设置音频设备

- URL: `POST /set_audio_device`
- 描述：通过指定索引设置麦克风设备。
- 请求体：

  ```json
  {
    "index": 1
  }
  ```

- 成功响应示例：

  ```json
  {
    "status": "success",
    "message": "success",
    "device": {
      "index": 1,
      "name": "Microphone (Realtek High Definition Audio)"
    }
  }
  ```

- 失败响应示例：

  ```json
  {
    "status": "error",
    "message": "Invalid device index",
    "device": {
      "index": 0,
      "name": "Default System Device"
    }
  }
  ```

- 示例：

  ```bash
  curl -X POST http://localhost:58652/set_audio_device \
       -H "Content-Type: application/json" \
       -d '{"index": 1}'
  ```

##### 4. 设置热键

- URL: `POST /set_hotkey`
- 描述：配置用于开始和停止音频录制的热键组合。
- 请求体：

  ```json
  {
    "hotkey": "ctrl+q"
  }
  ```

- 成功响应示例：

  ```json
  {
    "status": "success",
    "message": "success",
    "hotkey": "ctrl+q"
  }
  ```

- 失败响应示例：

  ```json
  {
    "status": "error",
    "message": "Invalid hotkey combination",
    "hotkey": "ctrl+shift+a"
  }
  ```

- 示例：

  ```bash
  curl -X POST http://localhost:58652/set_hotkey \
       -H "Content-Type: application/json" \
       -d '{"hotkey": "ctrl+q"}'
  ```

##### 5. 获取热键

- URL: `GET /get_hotkey`
- 描述：检索当前配置的热键组合。
- 响应示例：

  ```json
  {
    "hotkey": "ctrl+q"
  }
  ```

- 示例：

  ```bash
  curl http://localhost:58652/get_hotkey
  ```

### 打包后端服务器为可执行文件(需要windows环境)：

```bash
./build_onefile.bat
```

### 3. 配置前端开发环境

```bash
cd ./frontend
npm install
```

构建并启动前端：

```bash
npm run build
npm start
```

打包前端程序为可执行文件：

```bash
npm run build
npm run electron:build
```

### 4. 发布
将`backend\dist`内的所有文件和`frontend\release\win-unpacked`内的所有文件放在同一目录，运行`Saykey.exe`即可启动