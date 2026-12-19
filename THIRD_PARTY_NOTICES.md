# 第三方组件声明

本软件（云声 · AI 语音直播中控台）为闭源商业软件。软件中集成的第三方组件
均遵循其各自的开源或免费许可，相关许可全文见 `licenses/` 目录。

## 一、界面框架

### Qt for Python（PySide6）6.8.2

- 项目：https://www.qt.io/qt-for-python
- 许可：GNU Lesser General Public License v3（LGPL-3.0）
- 说明：本软件以**动态链接**方式使用 Qt 库（`_internal/PySide6/Qt6*.dll`），
  未修改 Qt 源码。用户可自行替换 `_internal/PySide6/` 目录下同版本的 Qt 库。
- 许可全文：`licenses/LGPL-3.0.txt`、`licenses/GPL-3.0.txt`
- Qt 源码获取：https://download.qt.io/official_releases/QtForPython/

## 二、本地声音引擎

### CosyVoice2-0.5B

- 项目：https://github.com/FunAudioLLM/CosyVoice
- 模型：https://huggingface.co/FunAudioLLM/CosyVoice2-0.5B
- 许可：Apache License 2.0
- 说明：本软件内置该模型用于本地声音克隆。我们在推理流程中调整了
  flow 采样步数相关参数（`flow.py`），未修改模型权重。
- 许可全文：`licenses/Apache-2.0.txt`

### OpenAI Whisper

- 项目：https://github.com/openai/whisper
- 许可：MIT License
- 用途：参考音频的语音识别
- 许可全文：`licenses/MIT.txt`

### ZipVoice

- 项目：https://github.com/k2-fsa/ZipVoice
- 版本：ZipVoice-Distill
- 许可：Apache License 2.0
- 许可全文：`licenses/zipvoice-LICENSE.txt`

### Vocos

- 项目：https://github.com/charactr-platform/vocos
- 许可：MIT License
- 用途：ZipVoice 的 24kHz 声码器

## 三、弹幕场控组件

### OBA Live Tool

- 项目：https://github.com/qiutongxue/oba-live-tool
- 版本：v1.6.3
- 许可：MIT License
- 版权：Copyright (c) 2025 qiutongxue
- 说明：本项目基于 electron-vite-react（作者：草鞋没号）开发，保留原版权声明。
- 完整许可文本见 `licenses/oba-live-tool-LICENSE.txt`。

## 四、音频与其他基础库

| 组件 | 许可 | 用途 |
|---|---|---|
| PyTorch | BSD-3-Clause | 本地声音推理 |
| NumPy / SciPy | BSD-3-Clause | 数值计算 |
| sounddevice | MIT | 音频设备与播放 |
| soundfile | BSD-3-Clause | 音频文件读写 |
| requests | Apache-2.0 | HTTP 请求 |
| websocket-client | Apache-2.0 | 弹幕连接 |
| cryptography | Apache-2.0 / BSD | 授权验签 |
| FastAPI / Starlette / Uvicorn | MIT / BSD-3-Clause | 本地引擎服务 |
| transformers | Apache-2.0 | 模型加载 |
| onnxruntime | MIT | 模型推理 |
| librosa | ISC | 音频分析 |
| pypinyin | MIT | 拼音处理 |
| openai-whisper | MIT | 语音识别 |
| Certifi | MPL-2.0 | CA 证书 |
| tqdm | MPL-2.0 AND MIT | 进度显示 |

以上组件的完整许可文本随各自的发行包提供，位于
`voice_engine/runtime_site/*.dist-info/` 与 `_internal/*.dist-info/` 中。

## 五、随包分发的第三方安装程序

### VoiceMeeter（VB-Audio）

- 官方地址：https://vb-audio.com/Voicemeeter/banana.htm
- 许可：VB-Audio 捐赠制免费软件，允许原样随包分发
- 说明：本软件仅原样携带官方安装包，未做任何修改；安装与否由用户决定。

### OBA Live Tool 安装包

- 版本：v1.6.3（Windows x64）
- 许可：MIT，允许原样分发

## 六、字体与图标

本软件使用 Windows 系统自带字体（微软雅黑、Consolas），未打包分发任何字体文件。
界面图标为自行绘制。

## 七、非商业许可组件的处理说明

`encodec`（Meta，CC BY-NC 4.0，禁止商业使用）曾作为依赖被安装，但本软件
运行流程中**未调用**该组件。为避免合规风险，已从发行包中移除，不随软件分发。

## 八、免责声明

第三方组件均按其原始许可提供，不附带任何明示或暗示的担保。
各组件版权归其各自作者所有。
