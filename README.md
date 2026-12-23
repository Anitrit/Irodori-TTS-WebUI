# Irodori-TTS-WebUI

Irodori-TTS 的独立本地 WebUI 与可分发整合包（非官方）。

## 下载

- [v1.0.1 整合包发布页](https://github.com/Anitrit/Irodori-TTS-WebUI/releases/tag/v1.0.1)
- [直接下载 IrodoriWebUI_Integrated.zip](https://github.com/Anitrit/Irodori-TTS-WebUI/releases/download/v1.0.1/IrodoriWebUI_Integrated.zip)
- 大小：2,266,995 字节
- SHA256：`5bffc5e4eb74ab1e39a8b981d8bff438e81d39fa24adf7aff2b07a245e074197`
- 上一版本 [v1.0.0](https://github.com/Anitrit/Irodori-TTS-WebUI/releases/tag/v1.0.0)（继续保留）

## v1.0.1 更新内容

- 新增「一键卸载虚拟环境」「一键卸载整合包」脚本与 `uninstall-env.bat` / `uninstall-package.bat` 入口；一键卸载整合包在检测到训练产生的语音 / 模型文件时，会先分类展示数量与示例路径并单独询问，只有输入 `Y` 才继续；否则取消且不删除任何文件。
- 生成页「声音从哪来 → 用文字描述」的 voice caption 文本框下方新增中英互译框：英文输入显示中文；中文输入生成英文并写回 voice caption。
- 「开始训练」弹窗新增「训练输出目录（训练完成后文件位置）」：支持带中文和空格的绝对路径，留空恢复默认；任务卡片与完成结果展示输出目录和实际最终文件路径。
- 整合包仍不包含虚拟环境、基础模型、语音数据或参考音频；首次安装需要联网下载依赖和模型。

以下为整合包内 `README.md` 的完整说明。

---

独立的本地 Irodori-TTS WebUI，包含完整的 Irodori-TTS 引擎源码与前端构建产物，不依赖原桌面应用。整合包不附带任何角色音色、参考音频或训练数据，所有音色、模型与参考音频由使用者自行创建或导入（基础模型需另行下载）。支持语音描述中英互译、自定义训练输出目录，并提供一键卸载虚拟环境与一键卸载整合包脚本。

## 目录结构

```
IrodoriWebUI_package/
├─ 安装环境.bat            首次使用：选择安装位置/缓存位置并安装依赖
├─ 启动WebUI.bat           启动 WebUI（默认 http://127.0.0.1:8788）
├─ setup-env.bat / start-webui.bat   实际安装/启动入口（纯英文内容，兼容中文路径）
├─ 一键卸载虚拟环境.bat     卸载虚拟环境与下载缓存（保留用户数据）
├─ 一键卸载整合包.bat       卸载整个整合包（含本地 data，必须先通过确认）
├─ uninstall-env.bat / uninstall-package.bat   实际卸载入口（纯英文内容，兼容中文路径）
├─ webui.env.bat           安装器生成：保存本机选择的环境与缓存目录（不随包附带）
├─ requirements-webui.txt  依赖清单
├─ backend/                后端（FastAPI）
├─ frontend/               前端（React 构建产物 + 源码）
├─ engine/Irodori-TTS/     Irodori-TTS 引擎源码（train/infer/预处理/转换工具）
├─ .venv / IrodoriWebUI-cache   安装后生成（不随包附带；也可通过安装器放到其他位置）
└─ data/                   运行后自动生成：数据库、生成音频、项目、日志、导出文件
```

## 快速开始（给别人用的步骤）

1. 安装 **64 位 Python 3.12**（安装时勾选 `Add python.exe to PATH`）和 **Git for Windows**（下载 `dacvae`、`silentcipher` 依赖需要）。
2. 准备 NVIDIA 显卡与 **CUDA 12.x 驱动**（RTX 20 系列及以上，生成建议 ≥8GB 显存；全量微调建议 ≥16GB）。
3. 双击 **`安装环境.bat`**，安装器会询问两个位置（可直接回车使用默认值）：
   - **Runtime environment directory**：Python 虚拟环境安装位置。默认是包内 `.venv`；**可以输入其他盘的路径**，例如 `D:\IrodoriWebUI-venv` 或 `E:\AI\Irodori-venv`，安装的 PyTorch 和依赖包都会放在这里（pip 解压临时文件仍会短暂使用系统临时目录）。
   - **Download cache directory**：pip 下载缓存与 Hugging Face 模型缓存位置。默认是 `<上面环境目录的父目录>\IrodoriWebUI-cache`；也可以输入其他盘路径。安装时会把 `PIP_CACHE_DIR` 和 `HF_HOME` 都指向这里（分别在其下的 `pip-cache` 与 `hf-cache`），避免几个 GB 的下载缓存落在 C 盘用户目录。
   - 选择会保存到包根目录的 `webui.env.bat`，之后双击启动脚本会自动使用。想重新选择位置：删除 `webui.env.bat` 再运行 `安装环境.bat`，或者直接编辑该文件里的 `WEBUI_VENV` / `WEBUI_CACHE`（路径不要带引号）。
   - 等待安装完成（PyTorch 2.10 + CUDA 12.8 及全部依赖，首次约几 GB，需要一段时间）。
4. 双击 **`启动WebUI.bat`**，浏览器打开 `http://127.0.0.1:8788`。启动器会读取 `webui.env.bat`，自动使用自定义位置的 Python 环境；如果环境还没装好，会先调用安装器。端口冲突可在启动前设置环境变量 `WEBUI_PORT`。
5. 首次使用还没有基础模型（约 4.7GB，未随包附带）：
   - 进入 **模型** 页面 → 从 Hugging Face 下载 → 仓库 `Aratako/Irodori-TTS-v5-Small`；
   - 如果访问 Hugging Face 困难，先在 **设置** 里填入镜像地址（如 `https://hf-mirror.com`），再下载；
   - 也可以把别人机器上的 `models/hf-cache` 整个文件夹拷过来（保留 `hub/...` 结构），或直接使用自己的 Hugging Face 缓存目录路径（设置 → HF 缓存目录）。安装时选择的缓存位置会作为新安装的默认 HF 缓存目录。
   - 首次生成时引擎会自动加载/下载 codec 与 silentcipher 水印模型，请保持网络可访问 Hugging Face（或镜像）或者提前准备好缓存。

## 功能

- **生成**：选择基础模型 / LoRA / 全量模型，参考音频或文字描述；语气/声音/停顿标签选择器（`[...]` 描述标签与 `<whisper>` `<emphasis>` `<soft>` `<fast>` `<slow>` `<stress>` `<forceful>` 范围标签）；句子级或批量生成、多候选、历史音频回放与下载。生成页内置 **中文 → 日语翻译** 面板，输入中文生成日语台词后可一键填入文本框。“声音从哪来” → “用文字描述”模式下的 **声音描述 (voice caption)** 文本框下方还内置**中英互译框**：输入英文会显示中文；输入中文会生成英文并自动写回 voice caption（与设置页翻译框使用同一 `CaptionTranslateBox` 组件，常用词可离线翻译，联网时可用在线翻译）。
- **模型**：扫描本地模型、导入 LoRA/全量/基础模型、从 Hugging Face 下载基础模型、导出分发用 zip 模型包（LoRA / 全量 / 基础）、从 zip 导入。
- **训练**：新建项目、导入文件夹/单个音频/`dataset.jsonl`、内置 SenseVoice ASR 识别与手工校对、构建 manifest、LoRA 与全量微调流程、实时日志/进度、完成自动登记模型。点「开始训练」时可在弹窗中填写**训练输出目录（训练完成后文件位置）**：必须是绝对路径，支持中文与空格，留空则使用默认目录；任务卡片会显示输出目录与最终输出路径。全量微调在本机显存不足（<14GB）时会给出提示并拦截，建议用 LoRA 或搬到云 GPU。
- **参考音频**：上传/导入/删除、试听；首句可用参考文本。
- **设置**：浅色/深色主题、引擎目录、HF 缓存目录、HF 镜像、Python 环境、GPU/精度、默认参数；
  - 默认声音描述与默认整句风格默认为空；
  - 两个输入框下方各有一个**中文翻译框**，可用于英文描述 ↔ 中文互译：如输入 `happy` 会生成「开心」，在翻译框输入中文会生成对应英文并自动写回上方输入框（需要联网时可使用在线翻译，常用词可离线翻译）。
- **主题配色**：浅色为太阳黄渐变白底 + 粉色主色；深色为黑底 + 蓝白色光芒点缀 + 蓝色主色。
- **数据位置**：一切保存在包内 `data/`（SQLite 数据库、音频、项目、导出、日志），除首次下载模型/ASR 模型与在线翻译外，可本地离线使用。如果整包放在 C 盘且生成数据很多，建议把整合包解压/移动到其他盘再使用。

## 模型文件说明

- 本包**不包含**基础模型（约 4.7GB）、codec、水印模型与任何音色文件；基础模型来自 `Aratako/Irodori-TTS-v5-Small`（另行下载）。
- 自己的 LoRA/全量模型可以通过 **模型 → 导出模型包** 得到 zip，发给别人用 **模型 → 导入模型包** 即可（不依赖原训练机器）。

## 训练说明

- 数据格式支持两种：`dataset.jsonl`（每行 `audio` 相对路径、`text`、可选 `style_captions`、`voice_captions`、`emotion`、`orig_text` 等）或直接导入 wav 文件夹后手动/ASR 标注。
- 训练在本地子进程执行，使用包内 `engine/Irodori-TTS`；LoRA 约 30M 可训练参数，全量约 8.1 亿参数。
- 训练输出目录：点「开始训练」时在弹窗中填写 **训练输出目录（训练完成后文件位置）** 即可自定义；必须是绝对路径，支持中文与空格，输入框会显示默认位置，留空（或点「恢复默认」）则使用 `data\projects\<项目 ID>\runs\<任务 ID>`。目录会在创建任务时立即建立，任务卡片的「输出目录」与「最终输出」会显示实际位置。
- 训练结束时：LoRA 适配器位于 `<输出目录>\lora\checkpoint_final\`；全量微调的最终模型是 `<输出目录>\duration\checkpoint_final.pt`，第一阶段的 `<输出目录>\rf\checkpoint_final.pt` 也会保留。`manifest.jsonl`、`spec.json`、`train.log`、`progress.jsonl`、`latents\` 等中间产物同样写入该输出目录，不会写到默认目录。WebUI 会自动把最终模型登记到模型列表。
- 自定义输出目录可以放在整合包之外，这种目录不会被“一键卸载整合包”删除；放在整合包内（含默认的 `data\projects\...\runs`）的输出会随整包卸载，并触发卸载前的训练文件 Y/N 确认。
- 全量微调每个 checkpoint 约 11GB，注意磁盘空间。

## 卸载说明

整合包提供两个中文名的一键卸载脚本；同目录的 `uninstall-env.bat` / `uninstall-package.bat` 是等价的纯 ASCII 英文入口，二者都兼容中文与带空格的路径。**正常双击时都会先显示将删除的完整路径并要求输入确认，不会静默删除。**

### 一键卸载虚拟环境（`一键卸载虚拟环境.bat`）

- 读取包内 `webui.env.bat` 的 `WEBUI_VENV` / `WEBUI_CACHE`（没有配置时回退到环境变量，缓存默认取 `<虚拟环境父目录>\IrodoriWebUI-cache`），逐项打印「删除 / 跳过 / 保留」的完整路径，再要求输入 `YES` 确认（其他任意输入取消）。
- 默认删除虚拟环境与下载缓存（`pip-cache`、`hf-cache`）；**用户数据 `data\` 不会被改动**。若只想删除虚拟环境、保留下载缓存，可在运行前设置环境变量 `WEBUI_KEEP_CACHE=1`。
- 遇到空路径、磁盘根目录、系统目录、项目源码目录，或目标不像 Python 虚拟环境（缺少 `pyvenv.cfg` / `Scripts\python.exe` 且不是 `.venv` 或链接）时会拒绝执行。
- 若 `.venv` 是 junction / 符号链接（例如本整合包默认的 `.venv -> 源码目录\.venv`），只移除链接本身，**不会跟随删除链接指向的真实虚拟环境**。
- 卸载虚拟环境后仍可运行 `安装环境.bat` 重新安装；`data\` 内的项目、模型登记、生成音频与训练记录都会保留。

### 一键卸载整合包（`一键卸载整合包.bat`）

- 脚本先做路径安全检查和完整性检查，然后**先扫描包内是否已有训练产生的语音 / 模型文件**：`data\projects\<项目>\runs\` 下的 checkpoint / manifest / 日志、`data\models` 与 `data\exports` 的模型、`data\generations` 的生成音频、`data\references` 等参考/训练音频，以及 `data\` 下散落的 `.safetensors` / `.pt` / `.ckpt` / `.onnx` 等模型文件（也会检查 `engine\Irodori-TTS\runs` / `outputs`）。
- 检测到上述文件时会显示**分类、数量、大小与示例路径**，并单独询问是否同意在卸载时一并删除：**只有输入 `Y` 才会继续**；输入 `N` 或直接回车会取消卸载，**整合包和所有文件都不会被删除**。没有任何此类文件时跳过这一步。
- 之后还有第二次确认：必须输入大写的 `DELETE` 才真正卸载；其他任意输入都会取消且不删除任何内容。
- 确认后，临时目录中的独立 helper 会等当前窗口退出再删除整个整合包目录（含本地 `data\` 下的数据库、生成音频、项目、日志、模型、训练产物与导出等）。包内的 `.venv` 等 junction / 符号链接只移除链接本身，不会删除链接指向的目标；位于整合包外的自定义虚拟环境 / 缓存也不会被删除，建议先运行“一键卸载虚拟环境”。
- 如果训练输出目录设置到了整合包**外面**，它不在删除范围内，会原样保留。
- 自动化 / 测试开关：设置 `WEBUI_NO_PROMPT=1` 会跳过交互确认（视为已同意删除训练文件并直接卸载），**仅供自动化测试，正常手动卸载请勿设置**。测试时建议先把整合包复制到临时目录，并配合 `WEBUI_UNINSTALL_TEST_ROOT=<测试目录>`（只允许删除该目录内的路径）与 `WEBUI_UNINSTALL_LOG=<日志文件>`。

## 技术信息

- WebUI 默认端口：8788；后端进程内部推理端口：8799（自动管理）。
- 后端 API 文档：启动后访问 `http://127.0.0.1:8788/docs`。
- 引擎源码：`Irodori-TTS`（MIT License，见 `engine/Irodori-TTS/LICENSE`），本包在其上提供独立 WebUI、项目/训练/ASR 与导出导入管理。
- 不依赖原桌面应用或固定安装路径；引擎目录、Python 环境与模型目录均可在设置页更改。
- 整合包解压后的位置决定 `data/` 和默认引擎源码所在盘；安装器额外允许把庞大的 Python 依赖与下载缓存单独安装到其他盘，并通过 `webui.env.bat` 保存选择。
- 训练输出目录默认在 `data\projects\<项目>\runs\<任务>`，也可在训练弹窗中指定任意绝对路径；只有位于整合包目录内的输出才会随“一键卸载整合包”删除。
