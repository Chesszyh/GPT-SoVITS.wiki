# Main WebUI (主 WebUI)

相关源文件

-   [README.md](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/README.md?plain=1)
-   [api.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py)
-   [config.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py)
-   [docs/cn/README.md](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/docs/cn/README.md?plain=1)
-   [docs/ja/README.md](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/docs/ja/README.md?plain=1)
-   [docs/ko/README.md](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/docs/ko/README.md?plain=1)
-   [docs/tr/README.md](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/docs/tr/README.md?plain=1)
-   [install.ps1](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/install.ps1)
-   [install.sh](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/install.sh)
-   [requirements.txt](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/requirements.txt)
-   [webui.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py)

## 目的与范围 (Purpose and Scope)

Main WebUI (`webui.py`) 是 GPT-SoVITS 的中央编排界面，提供对 Data preparation (数据准备)、Model training (模型训练) 和系统管理的统一访问。它作为一个 Process manager (进程管理器)，生成并控制各种 Sub-tools (子工具) 和训练进程。该界面专为准备 Dataset (数据集) 和训练自定义语音模型而设计。

有关训练后的交互式 TTS 生成 (Inference WebUI)，请参阅 [Inference WebUI](zh-3.2-inference-webui)。有关对已训练模型的程序化访问，请参阅 [REST API](zh-3.3-rest-api)。专门针对数据集标注，请参阅 [音频标注与管理](zh-5.4-audio-annotation-tools)。

---

## 架构概览 (Architecture Overview)

Main WebUI 实现为一个 Gradio application (Gradio 应用)，管理多个基于子进程的工具和训练流水线。它为不同的工作流阶段提供基于标签页的组织，并维护全局进程状态以进行资源协调。

### 系统组织 (System Organization)

```mermaid
flowchart TD
    GradioApp["Gradio Applicationgr.Blocks"]
    ProcessMgr["Process ManagerGlobal Variables:p_label, p_uvr5, p_asrp_train_GPT, p_train_SoVITS"]
    ConfigMgr["Configuration Managerversion, exp_nameGPU settings"]
    UVR5Tab["0a: UVR5 WebUIchange_uvr5()"]
    SlicerTab["0b: Audio Sliceropen_slice()"]
    ASRTab["0c: ASR Toolopen_asr()"]
    LabelTab["0d: Annotation Toolchange_label()"]
    DenoiseTab["0bb: Denoise Toolopen_denoise()"]
    DatasetFormat["1A: Dataset Formatting1Aa: open1a() - BERT1Ab: open1b() - SSL1Ac: open1c() - Semantic1Aabc: open1abc() - Combined"]
    Training["1B: Model Training1Ba: open1Ba() - SoVITS1Bb: open1Bb() - GPT"]
    VersionSelect["Version Selectionswitch_version()"]
    UVR5Proc["tools/uvr5/webui.pyPopen"]
    SubfixProc["tools/subfix_webui.pyPopen"]
    InferProc["inference_webui.pyPopen"]
    TrainProcs["s1_train.pys2_train.pyPopen"]
    DataProcs["1-get-text.py2-get-hubert-wav32k.py3-get-semantic.pyPopen"]

    GradioApp --> ProcessMgr
    GradioApp --> ConfigMgr
    GradioApp --> UVR5Tab
    GradioApp --> SlicerTab
    GradioApp --> ASRTab
    GradioApp --> LabelTab
    GradioApp --> DatasetFormat
    GradioApp --> Training
    ConfigMgr --> VersionSelect
    UVR5Tab --> UVR5Proc
    LabelTab --> SubfixProc
    DatasetFormat --> DataProcs
    Training --> TrainProcs
    Training --> InferProc
    ProcessMgr --> UVR5Proc
    ProcessMgr --> SubfixProc
    ProcessMgr --> InferProc
    ProcessMgr --> TrainProcs
    ProcessMgr --> DataProcs
```
**来源：** [webui.py1-100](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1-L100) [webui.py1305-1475](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1305-L1475)

---

## 进程管理系统 (Process Management System)

Main WebUI 维护全局进程引用，并为所有生成的子进程提供生命周期管理。这可以防止资源冲突并允许进行适当的清理。

### 进程状态管理 (Process State Management)

```mermaid
flowchart TD
    p_label["p_labelAnnotation WebUI"]
    p_uvr5["p_uvr5UVR5 WebUI"]
    p_asr["p_asrASR Process"]
    p_denoise["p_denoiseDenoise Process"]
    p_tts_inference["p_tts_inferenceInference WebUI"]
    p_train_SoVITS["p_train_SoVITSSoVITS Training"]
    p_train_GPT["p_train_GPTGPT Training"]
    ps_slice["ps_slice[]Slicer Processes"]
    ps1a["ps1a[]Text Processing"]
    ps1b["ps1b[]SSL Extraction"]
    ps1c["ps1c[]Semantic Extraction"]
    ps1abc["ps1abc[]Combined Pipeline"]
    OpenFuncs["open_xxx()Spawn subprocess.PopenUpdate UI state"]
    CloseFuncs["close_xxx()kill_process(pid)Set to None"]
    StatusCheck["Check if Nonebefore spawning"]

    OpenFuncs --> p_label
    OpenFuncs --> p_uvr5
    OpenFuncs --> p_train_SoVITS
    CloseFuncs --> p_label
    CloseFuncs --> p_uvr5
    StatusCheck --> OpenFuncs
```
**关键进程管理函数：**

| 函数 | 目的 | 进程变量 | 行号 |
| --- | --- | --- | --- |
| `change_label()` | 切换标注 WebUI | `p_label` | [webui.py270-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L270-L295) |
| `change_uvr5()` | 切换 UVR5 分离 UI | `p_uvr5` | [webui.py301-325](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L301-L325) |
| `change_tts_inference()` | 切换推理 WebUI | `p_tts_inference` | [webui.py331-363](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L331-L363) |
| `open_asr()` / `close_asr()` | 控制 ASR 进程 | `p_asr` | [webui.py371-426](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L371-L426) |
| `open_denoise()` / `close_denoise()` | 控制去噪进程 | `p_denoise` | [webui.py432-482](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L432-L482) |
| `open_slice()` / `close_slice()` | 控制音频切分 | `ps_slice` | [webui.py682-773](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L682-L773) |
| `open1Ba()` / `close1Ba()` | 控制 SoVITS 训练 | `p_train_SoVITS` | [webui.py489-583](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L489-L583) |
| `open1Bb()` / `close1Bb()` | 控制 GPT 训练 | `p_train_GPT` | [webui.py590-675](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L590-L675) |

### 进程生命周期模式 (Process Lifecycle Pattern)

所有进程管理都遵循一致的模式：

> **[Mermaid stateDiagram]**
> *(图表结构无法解析)*

**终止进程实现 (Kill Process Implementation):**

```mermaid
flowchart TD
    KillFunc["kill_process(pid, name)"]
    PlatformCheck["Platform?"]
    WindowsKill["taskkill /t /f /pid"]
    UnixKill["kill_proc_tree(pid)psutil.ProcessSIGTERM childrenSIGTERM parent"]

    KillFunc --> PlatformCheck
    PlatformCheck --> WindowsKill
    PlatformCheck --> UnixKill
```
**来源：** [webui.py204-265](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L204-L265) [webui.py211-241](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L211-L241)

---

## 数据准备工具 (标签页 0) (Data Preparation Tools (Tab 0))

标签页 0 提供了四个预处理工具，用于为训练准备原始音频和文本。每个工具都作为一个独立的子进程运行。

### 工具架构 (Tool Architecture)

```mermaid
flowchart TD
    UVR5Input["Input: Mixed audio"]
    UVR5Cmd["tools/uvr5/webui.pyPort: webui_port_uvr5"]
    UVR5Output["Output: Isolated vocals"]
    SliceInput["Input: Long audio file/dir"]
    SliceParams["Parameters:threshold, min_lengthmin_interval, hop_sizemax_sil_kept, max, alpha"]
    SliceCmd["tools/slice_audio.pyn_parts parallel processes"]
    SliceOutput["Output: Segmented clips"]
    ASRInput["Input: Audio directory"]
    ASRModel["ASR Model Selection:FunASR (Chinese/Cantonese)Faster Whisper (Multi-lang)"]
    ASRCmd["tools/asr/[model_path]Dynamic based on selection"]
    ASROutput["Output: .list filewav|speaker|lang|text"]
    LabelInput["Input: .list file path"]
    LabelCmd["tools/subfix_webui.py--load_listPort: webui_port_subfix"]
    LabelOutput["Output: Corrected .list"]

    UVR5Input --> UVR5Cmd
    UVR5Cmd --> UVR5Output
    SliceInput --> SliceParams
    SliceParams --> SliceCmd
    SliceCmd --> SliceOutput
    ASRInput --> ASRModel
    ASRModel --> ASRCmd
    ASRCmd --> ASROutput
    LabelInput --> LabelCmd
    LabelCmd --> LabelOutput
    UVR5Output --> SliceInput
    SliceOutput --> ASRInput
    ASROutput --> LabelInput
```
### ASR 模型选择逻辑 (ASR Model Selection Logic)

ASR 工具根据用户的选择动态选择合适的模型：

```mermaid
flowchart TD
    ASRSelect["asr_model dropdown"]
    ASRDict["asr_dict configurationfrom tools/asr/config.py"]
    ModelPath["Model path:asr_dict[model]['path']"]
    LangChoices["Language choices:asr_dict[model]['lang']"]
    SizeChoices["Size choices:asr_dict[model]['size']"]
    PrecisionChoices["Precision choices:asr_dict[model]['precision']"]
    ExecuteCmd["Execute:python tools/asr/[path]-i input -o output-s size -l lang -p precision"]

    ASRSelect --> ASRDict
    ASRDict --> ModelPath
    ASRDict --> LangChoices
    ASRDict --> SizeChoices
    ASRDict --> PrecisionChoices
    ModelPath --> ExecuteCmd
```
**动态 UI 更新：**

-   `change_lang_choices()`: 当模型改变时更新可用语言
-   `change_size_choices()`: 更新可用模型大小
-   `change_precision_choices()`: 根据 GPU 显存和 `is_half` 自动选择精度

**来源：** [webui.py1315-1475](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1315-L1475) [webui.py371-414](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L371-L414) [webui.py1434-1454](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1434-L1454)

---

## 训练流水线 (标签页 1) (Training Pipeline (Tab 1))

标签页 1 编排了从 Dataset formatting (数据集格式化) 到模型训练的完整训练工作流。它由两个主要部分组成：数据集准备 (1A) 和模型训练 (1B)。

### 数据集格式化流水线 (1A) (Dataset Formatting Pipeline (1A))

数据集格式化阶段由三个顺序执行的 Feature extraction (特征提取) 步骤组成，这些步骤可以单独运行或作为组合流水线运行。

```mermaid
flowchart TD
    ExpName["exp_nameExperiment identifier"]
    InpText["inp_text.list file path"]
    InpWavDir["inp_wav_dirAudio directory"]
    Step1aCmd["GPT_SoVITS/prepare_datasets/1-get-text.py"]
    Step1aEnv["Environment:inp_text, inp_wav_diropt_dir=logs/exp_namebert_pretrained_dirGPU assignment"]
    Step1aOut["Output:2-name2text.txt3-bert/ directory"]
    Step1aGPU["Multi-GPU parallel:Split by gpu_numbers1aMerge outputs"]
    Step1bCmd["GPT_SoVITS/prepare_datasets/2-get-hubert-wav32k.py"]
    Step1bEnv["Environment:cnhubert_base_dirsv_path (if v2Pro)GPU assignment"]
    Step1bOut["Output:4-cnhubert/ directory5-wav32k/ directory7-sv/ (if v2Pro)"]
    Step1bSV["v2Pro Additional:2-get-sv.pySpeaker embeddings"]
    Step1cCmd["GPT_SoVITS/prepare_datasets/3-get-semantic.py"]
    Step1cEnv["Environment:pretrained_s2G_paths2config_pathGPU assignment"]
    Step1cOut["Output:6-name2semantic.tsv"]
    Step1cGPU["Multi-GPU parallel:Merge semantic outputs"]
    ABCSeq["Sequential execution:1a → 1b → 1c"]
    ABCCheck["File existence checks:Skip if already exists"]
    ABCProgress["Progress tracking:'1A-Doing''1A-Done, 1B-Doing''All Done'"]

    ExpName --> Step1aEnv
    InpText --> Step1aEnv
    InpWavDir --> Step1aEnv
    Step1aEnv --> Step1aGPU
    Step1aGPU --> Step1aCmd
    Step1aCmd --> Step1aOut
    Step1aOut --> Step1bEnv
    Step1bEnv --> Step1bCmd
    Step1bCmd --> Step1bOut
    Step1bOut --> Step1bSV
    Step1bOut --> Step1cEnv
    Step1cEnv --> Step1cGPU
    Step1cGPU --> Step1cCmd
    Step1cCmd --> Step1cOut
    Step1aCmd --> ABCSeq
    Step1bCmd --> ABCSeq
    Step1cCmd --> ABCSeq
    ABCSeq --> ABCCheck
    ABCCheck --> ABCProgress
```
**进程管理模式：**

每个特征提取步骤 (`open1a`, `open1b`, `open1c`) 遵循以下模式：

1.  检查进程列表是否为空 (`ps1a == []` 等)
2.  构建包含路径和 GPU 分配的配置字典
3.  解析 GPU 字符串 (例如 "0-1-2") 以创建并行进程
4.  为每个进程设置环境变量
5.  为每个 GPU 生成 `subprocess.Popen`
6.  等待所有进程完成
7.  如果是跨 GPU 拆分的，则合并输出文件
8.  清空进程列表

**组合流水线 (`open1abc`):**

组合流水线函数顺序执行所有三个步骤，并具有智能跳过功能：

-   在运行 1a 之前检查 `2-name2text.txt` 是否存在
-   在运行 1c 之前检查 `6-name2semantic.tsv` 是否存在
-   始终运行 1b (SSL Extraction)
-   处理 v2Pro 额外的 SV 提取
-   通过 UI 提供进度更新

**来源：** [webui.py780-862](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L780-L862) [webui.py870-953](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L870-L953) [webui.py960-1039](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L960-L1039) [webui.py1046-1261](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1046-L1261)

### 模型训练流水线 (1B) (Model Training Pipeline (1B))

在数据集格式化之后，使用提取的特征训练模型。

```mermaid
flowchart TD
    ConfigCommon["Common Parameters:exp_namebatch_size, total_epochsave_every_epochif_save_latestif_save_every_weightsgpu_numbers"]
    VersionConfig["Version-specific:v1/v2: standardv3/v4: LoRA trainingv2Pro: with SV model"]
    SoVITSConfig["Configuration:s2.json / s2v2Pro.jsonUpdate: batch_size, epochspretrained_s2G, pretrained_s2Dtext_low_lr_rategrad_ckpt, lora_rank"]
    SoVITSScript["Training Script:v1/v2/v2Pro: s2_train.pyv3/v4: s2_train_v3_lora.py"]
    SoVITSOut["Output Directory:logs/exp_name/logs_s2_[version]Checkpoints saved to:SoVITS_weights_[version]/"]
    GPTConfig["Configuration:s1longer.yaml (v1)s1longer-v2.yaml (v2+)Update: batch_size, epochspretrained_s1if_dpo"]
    GPTScript["Training Script:s1_train.pyAll versions"]
    GPTOut["Output Directory:logs/exp_name/logs_s1_[version]Checkpoints saved to:GPT_weights_[version]/"]
    UpdateDropdowns["change_choices()Refresh model dropdownsin Inference UI"]
    SpawnInfer["Optional:Spawn inference_webui.pywith trained models"]

    ConfigCommon --> SoVITSConfig
    ConfigCommon --> GPTConfig
    VersionConfig --> SoVITSConfig
    VersionConfig --> GPTConfig
    SoVITSConfig --> SoVITSScript
    SoVITSScript --> SoVITSOut
    GPTConfig --> GPTScript
    GPTScript --> GPTOut
    SoVITSOut --> UpdateDropdowns
    GPTOut --> UpdateDropdowns
    UpdateDropdowns --> SpawnInfer
```
**训练配置构建：**

两个训练函数 (`open1Ba` 用于 SoVITS，`open1Bb` 用于 GPT) 都遵循此模式：

1.  检查训练进程是否为 None
2.  加载基础配置 (SoVITS 为 JSON，GPT 为 YAML)
3.  使用用户参数更新配置
4.  针对 Half-precision (半精度) 进行调整 (`is_half == False` 时 batch size 减半)
5.  设置版本特定的路径和参数
6.  将临时配置写入 `TEMP/tmp_s1.yaml` 或 `TEMP/tmp_s2.json`
7.  使用 Python 可执行文件和配置路径构建命令
8.  生成训练进程并等待完成
9.  刷新模型权重下拉菜单
10. 清空进程变量

**各版本的训练差异：**

| 版本 | SoVITS 脚本 | 配置 | 训练类型 | 备注 |
| --- | --- | --- | --- | --- |
| v1/v2 | `s2_train.py` | `s2.json` | 标准 | 全模型训练 |
| v2Pro/ProPlus | `s2_train.py` | `s2v2Pro.json` | 标准 + SV | 集成说话人验证 (Speaker Verification) |
| v3 | `s2_train_v3_lora.py` | `s2.json` | LoRA | 高效 8GB 显存训练 |
| v4 | `s2_train_v3_lora.py` | `s2.json` | LoRA | 与 v3 相同 |

**来源：** [webui.py489-583](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L489-L583) [webui.py590-675](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L590-L675)

---

## 模型版本管理 (Model Version Management)

Main WebUI 提供统一的版本选择，用于配置所有相关的路径和参数。

### 版本切换机制 (Version Switching Mechanism)

```mermaid
flowchart TD
    VersionRadio["version_checkboxRadio button:v1, v2, v4v2Pro, v2ProPlus"]
    SwitchFunc["switch_version(version_)Update global 'version'Set os.environ['version']"]
    PretrainedPaths["Pretrained Paths:pretrained_sovits_name[version]pretrained_gpt_name[version]"]
    BatchDefaults["Batch Size Defaults:v1/v2: mem // 2v3/v4: mem // 8"]
    EpochDefaults["Epoch Defaults:v1/v2: 8 epochs, save every 4v3/v4: 2 epochs, save every 1"]
    UIVisibility["UI Element Visibility:grad_ckpt: hidden for v3/v4lora_rank: visible for v3/v4"]
    DataPrep["Dataset Preparation:config file selections2.json vs s2v2Pro.json"]
    Training["Training Scripts:s2_train.py vss2_train_v3_lora.py"]
    Inference["Inference UI:Model version detectionVocoder selection"]
    set_default["set_default()Called on version switchRecalculates resource defaults"]

    VersionRadio --> SwitchFunc
    SwitchFunc --> PretrainedPaths
    SwitchFunc --> BatchDefaults
    SwitchFunc --> EpochDefaults
    SwitchFunc --> UIVisibility
    PretrainedPaths --> DataPrep
    PretrainedPaths --> Training
    SwitchFunc --> set_default
    set --> default_BatchDefaults
    set --> default_EpochDefaults
```
**版本特定的资源分配：**

`set_default()` 函数根据版本和 GPU 显存调整训练参数：

```
# 基于显存的 batch size 计算if version not in v3v4set:  # v1, v2, v2Pro, v2ProPlus    default_batch_size = minmem // 2    default_sovits_epoch = 8    default_sovits_save_every_epoch = 4else:  # v3, v4    default_batch_size = minmem // 8  # LoRA 使用更少显存    default_sovits_epoch = 2    default_sovits_save_every_epoch = 1
```
**版本检测与验证：**

启动时，WebUI 检查 Pretrained model (预训练模型) 是否存在：

```mermaid
flowchart TD
    CheckFunc["check_pretrained_is_exist(version)"]
    ModelList["Required Models:s2G, s2D (SoVITS)s1 (GPT)chinese-roberta-wwm-ext-largechinese-hubert-base"]
    PathDict["pretrained_sovits_name[version]pretrained_gpt_name[version]"]
    Validation["All exist?"]
    Warning["gr.Warning:Missing model for version"]
    Ready["Version ready"]

    CheckFunc --> ModelList
    ModelList --> PathDict
    PathDict --> Validation
    Validation --> Warning
    Validation --> Ready
```
**来源：** [webui.py104-139](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L104-L139) [webui.py1264-1290](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1264-L1290) [webui.py167-189](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L167-L189)

---

## 配置与资源管理 (Configuration and Resource Management)

Main WebUI 与 `config.py` 集成以获取系统范围的设置并管理 GPU 资源。

### 配置集成 (Configuration Integration)

```mermaid
flowchart TD
    GPUConfig["GPU_INDEX, GPU_INFOSIS_GPU, infer_deviceis_half, memset"]
    PathConfig["exp_rootpython_execpretrained paths"]
    PortConfig["webui_port_mainwebui_port_uvr5webui_port_infer_ttswebui_port_subfix"]
    WeightConfig["SoVITS_weight_rootGPT_weight_rootget_weights_names()change_choices()"]
    EnvVars["os.environ settings:'version''language''TEMP'Model paths for spawned processes"]
    SitePath["site-packages users.pth:Add GPT_SoVITS pathsto Python import system"]
    GPUSelect["GPU Selection:fix_gpu_number()fix_gpu_numbers()Validate against set_gpu_numbers"]
    MultiGPU["Multi-GPU Training:Parse 'gpu_numbers' stringSplit: '0-1-2' → [0, 1, 2]Spawn parallel processes"]
    ModelDropdowns["Model Dropdowns:SoVITS_namesGPT_names"]

    GPUConfig --> GPUSelect
    GPUConfig --> MultiGPU
    PathConfig --> EnvVars
    PortConfig --> EnvVars
    WeightConfig --> ModelDropdowns
```
**GPU 分配策略：**

WebUI 使用两种 GPU 选择机制：

1.  **单 GPU 选择：** 适用于需要一个 GPU 的进程 (推理、去噪)

    -   `fix_gpu_number(input)`: 验证并限制在可用 GPU 范围内
    -   如果无效，则回退到 `default_gpu_numbers`
2.  **多 GPU 选择：** 适用于并行数据处理和训练

    -   格式："0-1-2" 表示 GPU 0、1 和 2
    -   每个 GPU 获得其自己的进程
    -   为每个进程设置 `_CUDA_VISIBLE_DEVICES` 环境变量

**模型权重发现：**

权重发现系统扫描目录并提供下拉选择：

```mermaid
flowchart TD
    ScanDirs["Scan Directories:SoVITS_weights*GPT_weights*"]
    FilterFiles["Filter by Extension:.pth for SoVITS.ckpt for GPT"]
    AddPretrained["Add Pretrained:name2sovits_path keysname2gpt_path keys"]
    SortFiles["custom_sort_key():Natural numeric sorting"]
    UpdateUI["Update Gradio Dropdowns:change_choices()"]

    ScanDirs --> FilterFiles
    FilterFiles --> AddPretrained
    AddPretrained --> SortFiles
    SortFiles --> UpdateUI
```
**来源：** [webui.py71-100](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L71-L100) [webui.py145-161](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L145-L161) [webui.py191-202](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L191-L202) [config.py86-121](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L86-L121)

---

## 进程执行与环境设置 (Process Execution and Environment Setup)

Main WebUI 生成的每个子进程都遵循一致的执行模式，并带有仔细的环境配置。

### 子进程命令构建 (Subprocess Command Construction)

**示例：特征提取进程设置**

对于 `1-get-text.py` (BERT 特征提取)：

1.  **配置字典：**

    ```
    config = {    "inp_text": inp_text,    "inp_wav_dir": inp_wav_dir,    "exp_name": exp_name,    "opt_dir": f"{exp_root}/{exp_name}",    "bert_pretrained_dir": bert_pretrained_dir,    "i_part": "0",  # 进程索引    "all_parts": "3",  # 总进程数    "_CUDA_VISIBLE_DEVICES": "1",  # GPU 分配    "is_half": "True"}
    ```

2.  **环境更新：**

    ```
    os.environ.update(config)
    ```

3.  **命令构建：**

    ```
    cmd = '"%s" -s GPT_SoVITS/prepare_datasets/1-get-text.py' % python_exec
    ```

4.  **执行：**

    ```
    p = Popen(cmd, shell=True)ps1a.append(p)  # 跟踪进程
    ```


**训练进程配置：**

训练进程通过临时文件而非环境变量接收配置：

```mermaid
flowchart TD
    LoadBase["Load base config:s2.json or s1longer.yaml"]
    UpdateParams["Update with UI params:batch_size, epochspretrained paths"]
    WriteTmp["Write to TEMP/:tmp_s2.jsontmp_s1.yaml"]
    PassPath["Command line:--config tmp_s2.json"]

    LoadBase --> UpdateParams
    UpdateParams --> WriteTmp
    WriteTmp --> PassPath
```
**来源：** [webui.py808-811](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L808-L811) [webui.py542-544](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L542-L544) [webui.py636](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L636-L636) [webui.py504-540](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L504-L540)

---

## UI 结构与状态管理 (UI Structure and State Management)

Main WebUI 使用 Gradio 的组件系统，并对进程控制进行仔细的状态管理。

### Gradio 应用结构 (Gradio Application Structure)

```mermaid
flowchart TD
    AppBlock["gr.Blocks:title='GPT-SoVITS WebUI'css=css, js=js"]
    TopHTML["gr.HTML:License noticetop_html.format()"]
    Tabs["gr.Tabs()"]
    Tab0["gr.TabItem:'0-前置数据集获取工具'"]
    Tab1["gr.TabItem:'1-GPT-SoVITS-TTS'"]
    Acc0a["0a: UVR5open_uvr5, close_uvr5 buttons"]
    Acc0b["0b: SlicerParameters + buttons"]
    Acc0c["0c: ASRModel selection + buttons"]
    Acc0d["0d: Annotationpath_list + buttons"]
    ModelInfo["Accordion: 微调模型信息exp_name, gpu_info_boxversion_checkbox"]
    PretrainedPaths["Accordion: 预训练模型路径pretrained_s1, s2G, s2D"]
    Tab1A["TabItem: 1A-训练集格式化inp_text, inp_wav_dirAccordions: 1Aa, 1Ab, 1Ac, 1Aabc"]
    Tab1B["TabItem: 1B-训练1Ba: SoVITS1Bb: GPT"]

    AppBlock --> TopHTML
    AppBlock --> Tabs
    Tabs --> Tab0
    Tabs --> Tab1
    Tab0 --> Acc0a
    Tab0 --> Acc0b
    Tab0 --> Acc0c
    Tab0 --> Acc0d
    Tab1 --> ModelInfo
    Tab1 --> PretrainedPaths
    Tab1 --> Tab1A
    Tab1 --> Tab1B
```
**按钮状态管理模式：**

每个进程控制使用成对的按钮，并具有可见性切换功能：

> **[Mermaid stateDiagram]**
> *(图表结构无法解析)*

**事件处理器 (Event Handlers)：**

所有按钮点击都使用 `.click()` 处理器，这些处理器会生成多个 UI 更新：

```
button_open.click(    open_function,    [input1, input2, ...],  # 输入组件    [info_box, button_open, button_close, output1, ...]  # 输出组件)
```
**更新字典格式：**

函数生成更新字典以修改 UI 组件：

```
yield (    "Process started",  # info_box 文本    {"__type__": "update", "visible": False},  # 隐藏打开按钮    {"__type__": "update", "visible": True},   # 显示关闭按钮    {"__type__": "update", "value": result}    # 更新输出)
```
**来源：** [webui.py1305-1650](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1305-L1650) [webui.py270-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L270-L295) [webui.py545-571](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L545-L571)

---

## 国际化支持 (Internationalization Support)

Main WebUI 通过 i18n 系统支持多种语言，并具有动态语言选择功能。

### 语言系统集成 (Language System Integration)

```mermaid
flowchart TD
    LangArg["sys.argv[-1]Command line language"]
    ScanLang["scan_language_list()"]
    ValidateLang["Valid language?"]
    SetEnv["os.environ['language']"]
    CreateI18n["i18n = I18nAuto(language)"]
    TranslateFuncs["i18n() function calls:i18n('进程已终止')i18n('GPU卡号以-分割')i18n('训练集格式化工具')"]
    ProcessNames["Process names:process_name_uvr5process_name_asrprocess_name_1a, 1b, 1c"]
    UILabels["All UI labels:Textbox labelsButton valuesTab titles"]
    AutoSelect["language = 'Auto'"]

    LangArg --> ScanLang
    ScanLang --> ValidateLang
    ValidateLang --> SetEnv
    ValidateLang --> AutoSelect
    AutoSelect --> SetEnv
    SetEnv --> CreateI18n
    CreateI18n --> TranslateFuncs
    TranslateFuncs --> ProcessNames
    TranslateFuncs --> UILabels
```
**进程状态消息：**

`process_info()` 函数翻译状态指示器：

| 指示器 | 中文示例 | 功能 |
| --- | --- | --- |
| "opened" | "已开启" | 进程已启动 |
| "closed" | "已关闭" | 进程已终止 |
| "running" | "运行中" | 进程正在执行 |
| "occupy" | "占用中,需先终止才能开启下一次任务" | 无法启动 (繁忙) |
| "finish" | "已完成" | 成功完成 |
| "failed" | "失败" | 执行失败 |

**来源：** [webui.py64-68](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L64-L68) [webui.py244-264](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L244-L264) [webui.py267](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L267-L267)

---

## 集成点 (Integration Points)

Main WebUI 作为一个中央枢纽，与所有其他系统组件集成。

### 系统集成图 (System Integration Map)

```mermaid
flowchart TD
    CoreUI["Process ManagementTab OrganizationVersion Control"]
    UVR5UI["tools/uvr5/webui.pyPort: 9873"]
    SubfixUI["tools/subfix_webui.pyPort: 9871"]
    InferUI["inference_webui.pyinference_webui_fast.pyPort: 9872"]
    GetText["1-get-text.pyBERT features"]
    GetHubert["2-get-hubert-wav32k.pySSL features"]
    GetSV["2-get-sv.pySpeaker embeddings"]
    GetSemantic["3-get-semantic.pySemantic tokens"]
    SliceAudio["slice_audio.pyAudio segmentation"]
    ASRScripts["tools/asr/*.pyFunASR/Whisper"]
    Denoise["cmd-denoise.pyNoise reduction"]
    S1Train["s1_train.pyGPT training"]
    S2Train["s2_train.pySoVITS v1/v2"]
    S2TrainLora["s2_train_v3_lora.pySoVITS v3/v4"]
    ConfigPy["config.pyGlobal settingsPath managementGPU detection"]
    WeightMgmt["Weight directories:SoVITS_weights_*GPT_weights_*"]
    PretrainedMgmt["pretrained_models/Base modelsBERT, HuBERT"]
    MyUtils["tools/my_utils.pyclean_path()check_for_existance()"]
    ProcessCkpt["process_ckpt.pyVersion detectionModel loading"]
    I18nSystem["tools/i18n/Multi-language support"]

    CoreUI --> UVR5UI
    CoreUI --> SubfixUI
    CoreUI --> InferUI
    CoreUI --> GetText
    CoreUI --> GetHubert
    CoreUI --> GetSV
    CoreUI --> GetSemantic
    CoreUI --> SliceAudio
    CoreUI --> ASRScripts
    CoreUI --> Denoise
    CoreUI --> S1Train
    CoreUI --> S2Train
    CoreUI --> S2TrainLora
    CoreUI --> ConfigPy
    CoreUI --> MyUtils
    CoreUI --> I18nSystem
    ConfigPy --> WeightMgmt
    ConfigPy --> PretrainedMgmt
    S1Train --> WeightMgmt
    S2Train --> WeightMgmt
    S2TrainLora --> WeightMgmt
```
**端口分配：**

| 界面 | 端口 | 配置变量 |
| --- | --- | --- |
| Main WebUI | 9874 | `webui_port_main` |
| Inference WebUI | 9872 | `webui_port_infer_tts` |
| UVR5 WebUI | 9873 | `webui_port_uvr5` |
| Annotation WebUI | 9871 | `webui_port_subfix` |
| REST API | 9880 | `api_port` |

**跨组件通信：**

1.  **模型权重更新：** 训练完成后，`change_choices()` 扫描权重目录并更新推理 UI 下拉菜单

2.  **环境变量传递：** 推理 WebUI 通过环境变量接收模型路径：

    ```
    os.environ["gpt_path"] = gpt_pathos.environ["sovits_path"] = sovits_pathos.environ["cnhubert_base_path"] = cnhubert_base_path
    ```

3.  **临时文件通信：** 训练脚本通过 `TEMP/` 中的临时 JSON/YAML 文件接收配置

4.  **基于文件的输出：** 数据处理脚本写入实验目录 (`logs/exp_name/`)，训练脚本从中读取


**来源：** [webui.py331-363](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L331-L363) [config.py140-146](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L140-L146) [webui.py556-562](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L556-L562)

---

## 总结 (Summary)

Main WebUI (`webui.py`) 通过以下方式为整个 GPT-SoVITS 工作流提供集中编排：

-   **进程管理 (Process Management)：** 全局变量跟踪生成的子进程，具有一致的打开/关闭模式和资源清理
-   **基于标签页的组织 (Tab-Based Organization)：** 标签页 0 用于数据准备工具，标签页 1 用于数据集格式化和训练
-   **版本控制 (Version Control)：** 统一的版本选择用于调整路径、资源分配和训练脚本
-   **多 GPU 支持 (Multi-GPU Support)：** 为数据准备并行生成进程，并带有特定于 GPU 的环境配置
-   **配置集成 (Configuration Integration)：** 与 `config.py` 深度集成，用于系统范围的设置和模型发现
-   **子进程协调 (Subprocess Coordination)：** 标准化的命令构建、环境设置和进程生命周期管理

Main WebUI 专为训练工作流而设计。模型训练完成后，使用 Inference WebUI 进行交互式生成，或使用 REST API 进行程序化访问。
