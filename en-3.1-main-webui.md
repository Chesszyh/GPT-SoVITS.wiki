# Main WebUI

Relevant source files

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

## Purpose and Scope

The Main WebUI (`webui.py`) is the central orchestration interface for GPT-SoVITS, providing unified access to data preparation, model training, and system management. It serves as a process manager that spawns and controls various sub-tools and training processes. This interface is designed for users preparing datasets and training custom voice models.

For interactive TTS generation after training, see [Inference WebUI](en-3.2-inference-webui). For programmatic access to trained models, see [REST API](en-3.3-rest-api). For dataset annotation specifically, see [Audio Annotation and Management](en-5.4-audio-annotation-tools).

---

## Architecture Overview

The Main WebUI is implemented as a Gradio application that manages multiple subprocess-based tools and training pipelines. It provides tab-based organization for different workflow stages and maintains global process state for resource coordination.

### System Organization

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
**Sources:** [webui.py1-100](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1-L100) [webui.py1305-1475](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1305-L1475)

---

## Process Management System

The Main WebUI maintains global process references and provides lifecycle management for all spawned subprocesses. This prevents resource conflicts and allows proper cleanup.

### Process State Management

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
**Key Process Management Functions:**

| Function | Purpose | Process Variable | Lines |
| --- | --- | --- | --- |
| `change_label()` | Toggle annotation WebUI | `p_label` | [webui.py270-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L270-L295) |
| `change_uvr5()` | Toggle UVR5 separation UI | `p_uvr5` | [webui.py301-325](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L301-L325) |
| `change_tts_inference()` | Toggle inference WebUI | `p_tts_inference` | [webui.py331-363](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L331-L363) |
| `open_asr()` / `close_asr()` | Control ASR process | `p_asr` | [webui.py371-426](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L371-L426) |
| `open_denoise()` / `close_denoise()` | Control denoising | `p_denoise` | [webui.py432-482](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L432-L482) |
| `open_slice()` / `close_slice()` | Control audio slicing | `ps_slice` | [webui.py682-773](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L682-L773) |
| `open1Ba()` / `close1Ba()` | Control SoVITS training | `p_train_SoVITS` | [webui.py489-583](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L489-L583) |
| `open1Bb()` / `close1Bb()` | Control GPT training | `p_train_GPT` | [webui.py590-675](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L590-L675) |

### Process Lifecycle Pattern

All process management follows a consistent pattern:

> **[Mermaid stateDiagram]**
> *(图表结构无法解析)*

**Kill Process Implementation:**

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
**Sources:** [webui.py204-265](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L204-L265) [webui.py211-241](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L211-L241)

---

## Data Preparation Tools (Tab 0)

Tab 0 provides access to four preprocessing tools that prepare raw audio and text for training. Each tool runs as an independent subprocess.

### Tool Architecture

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
### ASR Model Selection Logic

The ASR tool dynamically selects appropriate models based on user choice:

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
**Dynamic UI Updates:**

-   `change_lang_choices()`: Updates available languages when model changes
-   `change_size_choices()`: Updates available model sizes
-   `change_precision_choices()`: Auto-selects precision based on GPU memory and `is_half`

**Sources:** [webui.py1315-1475](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1315-L1475) [webui.py371-414](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L371-L414) [webui.py1434-1454](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1434-L1454)

---

## Training Pipeline (Tab 1)

Tab 1 orchestrates the complete training workflow from dataset formatting through model training. It consists of two main sections: dataset preparation (1A) and model training (1B).

### Dataset Formatting Pipeline (1A)

The dataset formatting stage consists of three sequential feature extraction steps that can be run individually or as a combined pipeline.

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
**Process Management Pattern:**

Each feature extraction step (`open1a`, `open1b`, `open1c`) follows this pattern:

1.  Check if process list is empty (`ps1a == []`, etc.)
2.  Build configuration dictionary with paths and GPU assignments
3.  Parse GPU string (e.g., "0-1-2") to create parallel processes
4.  Set environment variables for each process
5.  Spawn `subprocess.Popen` for each GPU
6.  Wait for all processes to complete
7.  Merge output files if split across GPUs
8.  Clear process list

**Combined Pipeline (`open1abc`):**

The combined pipeline function executes all three steps sequentially with smart skipping:

-   Checks if `2-name2text.txt` exists before running 1a
-   Checks if `6-name2semantic.tsv` exists before running 1c
-   Always runs 1b (SSL extraction)
-   Handles v2Pro additional SV extraction
-   Provides progress updates through UI

**Sources:** [webui.py780-862](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L780-L862) [webui.py870-953](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L870-L953) [webui.py960-1039](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L960-L1039) [webui.py1046-1261](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1046-L1261)

### Model Training Pipeline (1B)

After dataset formatting, models are trained using the extracted features.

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
**Training Configuration Construction:**

Both training functions (`open1Ba` for SoVITS, `open1Bb` for GPT) follow this pattern:

1.  Check if training process is None
2.  Load base configuration (JSON for SoVITS, YAML for GPT)
3.  Update configuration with user parameters
4.  Adjust for half-precision (`is_half == False` halves batch size)
5.  Set version-specific paths and parameters
6.  Write temporary config to `TEMP/tmp_s1.yaml` or `TEMP/tmp_s2.json`
7.  Build command with Python executable and config path
8.  Spawn training process and wait for completion
9.  Refresh model weight dropdowns
10.  Clear process variable

**Version-Specific Training Differences:**

| Version | SoVITS Script | Config | Training Type | Notes |
| --- | --- | --- | --- | --- |
| v1/v2 | `s2_train.py` | `s2.json` | Standard | Full model training |
| v2Pro/ProPlus | `s2_train.py` | `s2v2Pro.json` | Standard + SV | Speaker verification integrated |
| v3 | `s2_train_v3_lora.py` | `s2.json` | LoRA | Efficient 8GB training |
| v4 | `s2_train_v3_lora.py` | `s2.json` | LoRA | Same as v3 |

**Sources:** [webui.py489-583](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L489-L583) [webui.py590-675](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L590-L675)

---

## Model Version Management

The Main WebUI provides unified version selection that configures all dependent paths and parameters.

### Version Switching Mechanism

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
**Version-Specific Resource Allocation:**

The `set_default()` function adjusts training parameters based on version and GPU memory:

```
# Memory-based batch size calculationif version not in v3v4set:  # v1, v2, v2Pro, v2ProPlus    default_batch_size = minmem // 2    default_sovits_epoch = 8    default_sovits_save_every_epoch = 4else:  # v3, v4    default_batch_size = minmem // 8  # LoRA uses less memory    default_sovits_epoch = 2    default_sovits_save_every_epoch = 1
```
**Version Detection and Validation:**

On startup, the WebUI checks for pretrained model existence:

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
**Sources:** [webui.py104-139](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L104-L139) [webui.py1264-1290](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1264-L1290) [webui.py167-189](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L167-L189)

---

## Configuration and Resource Management

The Main WebUI integrates with `config.py` for system-wide settings and manages GPU resources.

### Configuration Integration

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
**GPU Assignment Strategy:**

The WebUI uses two GPU selection mechanisms:

1.  **Single GPU Selection:** For processes requiring one GPU (inference, denoise)

    -   `fix_gpu_number(input)`: Validates and constrains to available GPUs
    -   Falls back to `default_gpu_numbers` if invalid
2.  **Multi-GPU Selection:** For parallel data processing and training

    -   Format: "0-1-2" for GPUs 0, 1, and 2
    -   Each GPU gets its own process
    -   `_CUDA_VISIBLE_DEVICES` environment variable set per process

**Model Weight Discovery:**

The weight discovery system scans directories and provides dropdown choices:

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
**Sources:** [webui.py71-100](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L71-L100) [webui.py145-161](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L145-L161) [webui.py191-202](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L191-L202) [config.py86-121](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L86-L121)

---

## Process Execution and Environment Setup

Each subprocess spawned by the Main WebUI follows a consistent execution pattern with careful environment configuration.

### Subprocess Command Construction

**Example: Feature Extraction Process Setup**

For `1-get-text.py` (BERT feature extraction):

1.  **Configuration Dictionary:**

    ```
    config = {    "inp_text": inp_text,    "inp_wav_dir": inp_wav_dir,    "exp_name": exp_name,    "opt_dir": f"{exp_root}/{exp_name}",    "bert_pretrained_dir": bert_pretrained_dir,    "i_part": "0",  # Process index    "all_parts": "3",  # Total processes    "_CUDA_VISIBLE_DEVICES": "1",  # GPU assignment    "is_half": "True"}
    ```

2.  **Environment Update:**

    ```
    os.environ.update(config)
    ```

3.  **Command Construction:**

    ```
    cmd = '"%s" -s GPT_SoVITS/prepare_datasets/1-get-text.py' % python_exec
    ```

4.  **Execution:**

    ```
    p = Popen(cmd, shell=True)ps1a.append(p)  # Track process
    ```


**Training Process Configuration:**

Training processes receive configuration via temporary files instead of environment variables:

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
**Sources:** [webui.py808-811](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L808-L811) [webui.py542-544](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L542-L544) [webui.py636](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L636-L636) [webui.py504-540](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L504-L540)

---

## UI Structure and State Management

The Main WebUI uses Gradio's component system with careful state management for process control.

### Gradio Application Structure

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
**Button State Management Pattern:**

Each process control uses paired buttons with visibility toggling:

> **[Mermaid stateDiagram]**
> *(图表结构无法解析)*

**Event Handlers:**

All button clicks use `.click()` handlers that yield multiple UI updates:

```
button_open.click(    open_function,    [input1, input2, ...],  # Input components    [info_box, button_open, button_close, output1, ...]  # Output components)
```
**Update Dictionary Format:**

Functions yield update dictionaries to modify UI components:

```
yield (    "Process started",  # info_box text    {"__type__": "update", "visible": False},  # Hide open button    {"__type__": "update", "visible": True},   # Show close button    {"__type__": "update", "value": result}    # Update output)
```
**Sources:** [webui.py1305-1650](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1305-L1650) [webui.py270-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L270-L295) [webui.py545-571](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L545-L571)

---

## Internationalization Support

The Main WebUI supports multiple languages through the i18n system, with dynamic language selection.

### Language System Integration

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
**Process Status Messages:**

The `process_info()` function translates status indicators:

| Indicator | Chinese Example | Function |
| --- | --- | --- |
| "opened" | "已开启" | Process started |
| "closed" | "已关闭" | Process terminated |
| "running" | "运行中" | Process executing |
| "occupy" | "占用中,需先终止才能开启下一次任务" | Cannot start (busy) |
| "finish" | "已完成" | Completed successfully |
| "failed" | "失败" | Execution failed |

**Sources:** [webui.py64-68](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L64-L68) [webui.py244-264](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L244-L264) [webui.py267](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L267-L267)

---

## Integration Points

The Main WebUI serves as the central hub that integrates with all other system components.

### System Integration Map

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
**Port Allocation:**

| Interface | Port | Config Variable |
| --- | --- | --- |
| Main WebUI | 9874 | `webui_port_main` |
| Inference WebUI | 9872 | `webui_port_infer_tts` |
| UVR5 WebUI | 9873 | `webui_port_uvr5` |
| Annotation WebUI | 9871 | `webui_port_subfix` |
| REST API | 9880 | `api_port` |

**Cross-Component Communication:**

1.  **Model Weight Updates:** After training completes, `change_choices()` scans weight directories and updates inference UI dropdowns

2.  **Environment Variable Passing:** Inference WebUI receives model paths via environment variables:

    ```
    os.environ["gpt_path"] = gpt_pathos.environ["sovits_path"] = sovits_pathos.environ["cnhubert_base_path"] = cnhubert_base_path
    ```

3.  **Temporary File Communication:** Training scripts receive configuration through temporary JSON/YAML files in `TEMP/`

4.  **File-Based Output:** Data processing scripts write to experiment directory (`logs/exp_name/`), which training scripts read


**Sources:** [webui.py331-363](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L331-L363) [config.py140-146](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L140-L146) [webui.py556-562](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L556-L562)

---

## Summary

The Main WebUI (`webui.py`) provides centralized orchestration for the entire GPT-SoVITS workflow through:

-   **Process Management:** Global variables track spawned subprocesses, with consistent open/close patterns and resource cleanup
-   **Tab-Based Organization:** Tab 0 for data preparation tools, Tab 1 for dataset formatting and training
-   **Version Control:** Unified version selection adjusts paths, resource allocation, and training scripts
-   **Multi-GPU Support:** Parallel process spawning for data preparation with GPU-specific environment configuration
-   **Configuration Integration:** Deep integration with `config.py` for system-wide settings and model discovery
-   **Subprocess Coordination:** Standardized command building, environment setup, and process lifecycle management

The Main WebUI is designed for training workflows. After models are trained, use the Inference WebUI for interactive generation or the REST API for programmatic access.
