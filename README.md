# Irodori-TTS-WebUI

Irodori-TTS 的独立本地 WebUI 与可分发整合包（非官方）。

## 下载

- [v1.0.0 整合包发布页](https://github.com/Anitrit/Irodori-TTS-WebUI/releases/tag/v1.0.0)
- [直接下载 IrodoriWebUI_Integrated.zip](https://github.com/Anitrit/Irodori-TTS-WebUI/releases/download/v1.0.0/IrodoriWebUI_Integrated.zip)
- SHA256: `f0956b2d4d10bb8154cf12d56f86ac159752a9cbd6de8bce888d09f76d19129a`

## 功能

- 中文界面的本地语音合成与声音克隆工作台
- 支持情绪、音色、停顿等标签模式
- 声音描述中英互译，支持中文输入转日语台词语句
- 支持 LoRA 与全量微调模型管理、基础模型下载
- 提供数据集导入、语音转写、LoRA 微调、全量微调训练与任务监控
- 安装脚本可自定义虚拟环境与缓存目录，避免占用 C 盘

## 安装与运行

1. 系统要求：Windows、Python 3.12、NVIDIA 显卡（建议至少 8GB 显存）、CUDA 12.x。
2. 下载并解压整合包。
3. 双击 `安装环境.bat`，按提示选择虚拟环境目录与缓存目录（可直接回车使用默认值）。选择结果会写入 `webui.env.bat`。
4. 双击 `启动WebUI.bat`，浏览器会打开 http://127.0.0.1:8788 。
5. 首次使用请到「模型」页下载基础模型（或扫描本机 Hugging Face 缓存）。

整合包不包含虚拟环境、基础模型、语音数据或参考音频；首次安装需要联网下载依赖和模型。

## 整合包内容

- `backend/`：WebUI 后端（FastAPI/SQLite，含推理、训练、ASR 与翻译接口）
- `frontend/`：WebUI 前端源码与构建产物
- `engine/Irodori-TTS/`：Irodori-TTS 推理引擎源码
- `安装环境.bat`、`启动WebUI.bat`：供用户运行的中文入口
- `setup-env.bat`、`start-webui.bat`：安装与启动脚本实现
- `README.md`、`requirements-webui.txt`

完整源码与构建产物均在整合压缩包内。

## 致谢与许可

- 推理引擎来自 [Aratako/Irodori-TTS](https://github.com/Aratako/Irodori-TTS)，遵循 MIT License，许可证见整合包内 `engine/Irodori-TTS/LICENSE`。
- 本项目为非官方 WebUI 封装与发行打包，与上游项目作者无关。
