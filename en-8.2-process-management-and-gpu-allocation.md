# Process Management and GPU Allocation

Relevant source files

-   [api.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py)
-   [config.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py)
-   [webui.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py)

This document describes how GPT-SoVITS manages operating system processes for various tools and allocates GPU resources across these processes. The system orchestrates multiple concurrent Python subprocesses (training, preprocessing, inference) while carefully managing GPU memory and compute resources to prevent conflicts and maximize hardware utilization.

For information about model loading and version detection, see [Version Detection and Model Loading](en-8.3-version-detection-and-model-loading). For details on the main WebUI interface that triggers these processes, see [Main WebUI](en-3.1-main-webui).

---

## Hardware Detection and Capability Assessment

The system performs automatic hardware detection at startup to determine available compute resources and their capabilities. This information is used throughout the codebase to make intelligent decisions about precision, batch sizes, and device allocation.

### GPU Enumeration Process

```mermaid
flowchart TD
    Start["System Initializationconfig.py:179-195"]
    GetCount["torch.cuda.device_count()GPU_COUNT"]
    CheckAvail["torch.cuda.is_available()?"]
    IterateGPUs["Iterate i in range(GPU_COUNT)config.py:179-180"]
    GetCapability["get_device_dtype_sm(i)config.py:149-168"]
    CheckSM["SM Version >= 5.3?Memory >= 4GB?"]
    Check16Series["GTX 16xx series?SM == 7.5?"]
    CheckModern["SM > 6.1?"]
    UseCPU["device = cpudtype = float32"]
    UseFloat32["device = cuda:idtype = float32"]
    UseFloat16["device = cuda:idtype = float16"]
    AddToIndex["GPU_INDEX.add(i)GPU_INFOS.append(info)"]
    SelectInfer["Select infer_devicemax by (SM, Memory)"]
    SetCPUMode["IS_GPU = FalseAdd CPU_INFO"]

    Start --> GetCount
    GetCount --> CheckAvail
    CheckAvail --> SetCPUMode
    CheckAvail --> IterateGPUs
    IterateGPUs --> GetCapability
    GetCapability --> CheckSM
    CheckSM --> UseCPU
    CheckSM --> Check16Series
    Check16Series --> UseFloat32
    Check16Series --> CheckModern
    CheckModern --> UseFloat32
    CheckModern --> UseFloat16
    UseFloat32 --> AddToIndex
    UseFloat16 --> AddToIndex
    AddToIndex --> SelectInfer
```
**Hardware Detection Logic**

The `get_device_dtype_sm` function evaluates each GPU's suitability based on three criteria:

| Criterion | Threshold | Result |
| --- | --- | --- |
| Memory | < 4GB | CPU fallback |
| SM Version | < 5.3 | CPU fallback |
| SM Version | 6.1 or 16xx series | FP32 on CUDA |
| SM Version | \> 6.1 | FP16 on CUDA |

Sources: [config.py149-168](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L149-L168) [config.py179-195](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L179-L195)

### Device Selection Strategy

```mermaid
flowchart TD
    AllGPUs["All Detected GPUstmp list"]
    SM["1. SM Version(Compute Capability)"]
    Memory["2. Memory Size(Total VRAM)"]
    MaxDevice["max(tmp, key=lambda x: (x[2], x[3]))[0]config.py:194"]
    InferDevice["infer_deviceUsed for inference by default"]

    AllGPUs --> MaxDevice
    SM --> MaxDevice
    Memory --> MaxDevice
    MaxDevice --> InferDevice
```
The system selects the most capable GPU for inference by prioritizing compute capability (SM version) over memory size. This ensures modern architectures with tensor cores are preferred when available.

Sources: [config.py194-195](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L194-L195)

---

## GPU Allocation Architecture

### Environment Variable Control

GPT-SoVITS uses the `_CUDA_VISIBLE_DEVICES` environment variable (not standard `CUDA_VISIBLE_DEVICES`) to control GPU visibility for spawned subprocesses. The underscore prefix prevents conflicts with user-set environment variables.

```mermaid
flowchart TD
    UserInput["User GPU Selection(WebUI/CLI)"]
    Validate["fix_gpu_number(input)webui.py:145-151"]
    ValidateMulti["fix_gpu_numbers(inputs)webui.py:154-161"]
    SetEnv["os.environ['_CUDA_VISIBLE_DEVICES']= str(gpu_number)"]
    SpawnProcess["Popen(cmd, shell=True)Subprocess inherits environment"]
    SubprocessRead["Subprocess reads_CUDA_VISIBLE_DEVICES"]
    TorchCUDA["torch.cuda.set_device()or CUDA_VISIBLE_DEVICES mapping"]
    DefaultGPU["Return default_gpu_numbers"]
    KeepInput["Return original input"]

    UserInput --> Validate
    UserInput --> ValidateMulti
    Validate --> SetEnv
    Validate --> DefaultGPU
    ValidateMulti --> SetEnv
    ValidateMulti --> KeepInput
    SetEnv --> SpawnProcess
    SpawnProcess --> SubprocessRead
    SubprocessRead --> TorchCUDA
    DefaultGPU --> SetEnv
    KeepInput --> SetEnv
```
**GPU Number Validation**

The validation functions ensure GPU indices are within the valid range `GPU_INDEX` set:

```
# Example: GPU_INDEX = {0, 1, 2} for a 3-GPU system# Input: "5" -> Output: default_gpu_numbers (e.g., 0)# Input: "0,1,5" -> Output: "0,1,0" (5 clamped to default)
```
Sources: [webui.py145-161](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L145-L161)

### Multi-GPU Allocation Strategy

For data preprocessing tasks, the system supports splitting work across multiple GPUs using a hyphen-separated format:

```mermaid
flowchart TD
    GPUInput["GPU Input Stringe.g., '0-1-2'"]
    Split["gpu_numbers.split('-')Returns ['0', '1', '2']"]
    CountParts["all_parts = len(gpu_names)"]
    Loop["for i_part in range(all_parts)"]
    ConfigUpdate["config.update({'i_part': str(i_part),'all_parts': str(all_parts),'_CUDA_VISIBLE_DEVICES': gpu})webui.py:799-805"]
    SetEnv["os.environ.update(config)"]
    SpawnProcess["p = Popen(cmd, shell=True)ps1a.append(p)"]
    WaitAll["for p in ps1a: p.wait()"]
    MergeResults["Merge partial outputse.g., 2-name2text-0.txt+ 2-name2text-1.txt-> 2-name2text.txt"]

    GPUInput --> Split
    Split --> CountParts
    CountParts --> Loop
    Loop --> ConfigUpdate
    ConfigUpdate --> SetEnv
    SetEnv --> SpawnProcess
    SpawnProcess --> WaitAll
    WaitAll --> MergeResults
```
**Parallel Processing Pattern**

Each spawned process receives:

-   `i_part`: Current partition index (0-indexed)
-   `all_parts`: Total number of partitions
-   `_CUDA_VISIBLE_DEVICES`: Assigned GPU index

The subprocess script divides the workload based on these parameters:

```
# In subprocess (e.g., 1-get-text.py)i_part = int(os.environ['i_part'])all_parts = int(os.environ['all_parts'])# Process items where: idx % all_parts == i_part
```
Sources: [webui.py796-811](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L796-L811) [webui.py889-901](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L889-L901) [webui.py983-995](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L983-L995)

---

## Process Management Architecture

### Global Process Registry

The WebUI maintains global variables to track active subprocesses:

| Variable | Type | Purpose | Singleton |
| --- | --- | --- | --- |
| `p_label` | `Popen` | Annotation WebUI subprocess | Yes |
| `p_uvr5` | `Popen` | UVR5 vocal separation WebUI | Yes |
| `p_asr` | `Popen` | ASR transcription subprocess | Yes |
| `p_denoise` | `Popen` | Denoising subprocess | Yes |
| `p_tts_inference` | `Popen` | Inference WebUI subprocess | Yes |
| `p_train_SoVITS` | `Popen` | SoVITS training subprocess | Yes |
| `p_train_GPT` | `Popen` | GPT training subprocess | Yes |
| `ps_slice` | `list[Popen]` | Audio slicing subprocesses | No (multi-process) |
| `ps1a` | `list[Popen]` | BERT/text feature extraction | No (multi-GPU) |
| `ps1b` | `list[Popen]` | Hubert feature extraction | No (multi-GPU) |
| `ps1c` | `list[Popen]` | Semantic token extraction | No (multi-GPU) |
| `ps1abc` | `list[Popen]` | One-click preparation pipeline | No (multi-stage) |

Sources: [webui.py204-208](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L204-L208) [webui.py485-486](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L485-L486) [webui.py586-587](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L586-L587) [webui.py678-679](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L678-L679) [webui.py776-777](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L776-L777) [webui.py865-867](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L865-L867) [webui.py956-957](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L956-L957) [webui.py1042-1043](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1042-L1043)

### Process Lifecycle State Machine

> **[Mermaid stateDiagram]**
> *(图表结构无法解析)*

Sources: [webui.py270-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L270-L295) [webui.py371-414](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L371-L414) [webui.py780-840](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L780-L840)

### Process Spawning Pattern

All process spawning follows a consistent pattern across different tools:

```mermaid
flowchart TD
    CheckNull["process_varis None?"]
    ShowOccupied["yield 'occupy' messageReturn without spawning"]
    ValidateInputs["Validate input pathscheck_for_existance()"]
    CleanPaths["Clean pathsmy_utils.clean_path()"]
    BuildConfig["Build config dict{inp_text, exp_name, ...}"]
    SetGPU["Set GPU via environment_CUDA_VISIBLE_DEVICES"]
    BuildCmd["Construct command stringcmd = f'python script.py ...'"]
    UpdateUI1["yield 'opened' messageHide open buttonShow close button"]
    SpawnProcess["p = Popen(cmd, shell=True)Append to process list"]
    WaitComplete["p.wait()Block until completion"]
    PostProcess["Post-processing(merge files, etc.)"]
    UpdateUI2["yield 'finish' messageShow open buttonHide close button"]
    CleanupVar["process_var = Noneor list.clear()"]

    CheckNull --> ShowOccupied
    CheckNull --> ValidateInputs
    ValidateInputs --> CleanPaths
    CleanPaths --> BuildConfig
    BuildConfig --> SetGPU
    SetGPU --> BuildCmd
    BuildCmd --> UpdateUI1
    UpdateUI1 --> SpawnProcess
    SpawnProcess --> WaitComplete
    WaitComplete --> PostProcess
    PostProcess --> UpdateUI2
    UpdateUI2 --> CleanupVar
```
Sources: [webui.py780-846](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L780-L846) [webui.py870-937](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L870-L937) [webui.py960-1023](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L960-L1023)

---

## Platform-Specific Process Termination

### Cross-Platform Kill Strategy

The system uses different termination strategies based on the operating system:

```mermaid
flowchart TD
    KillRequest["kill_process(pid, process_name)webui.py:234-241"]
    CheckPlatform["platform.system()"]
    Windows["Windows Branchsystem == 'Windows'"]
    Unix["Unix/Linux/macOS Branchsystem != 'Windows'"]
    TaskKill["subprocess.run('taskkill /t /f /pid %s' % pid,shell=True,stdout=DEVNULL,stderr=DEVNULL)"]
    ProcTree["kill_proc_tree(pid)webui.py:211-228"]
    GetParent["parent = psutil.Process(pid)"]
    GetChildren["children = parent.children(recursive=True)"]
    KillChildren["for child in children:os.kill(child.pid, SIGTERM)"]
    KillParent["os.kill(parent.pid, SIGTERM)"]
    PrintMsg["print(process_name + '进程已终止')"]

    KillRequest --> CheckPlatform
    CheckPlatform --> Windows
    CheckPlatform --> Unix
    Windows --> TaskKill
    Unix --> ProcTree
    ProcTree --> GetParent
    GetParent --> GetChildren
    GetChildren --> KillChildren
    KillChildren --> KillParent
    TaskKill --> PrintMsg
    KillParent --> PrintMsg
```
**Windows Termination**

Uses `taskkill` with flags:

-   `/t`: Terminates process tree (children included)
-   `/f`: Forceful termination
-   `/pid`: Target process ID

**Unix Termination**

Uses `psutil` to recursively find children, then sends `SIGTERM` signals. This approach is more granular but requires the `psutil` library for reliable process tree traversal.

Sources: [webui.py211-241](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L211-L241)

---

## Training Process Management

### SoVITS Training Configuration

```mermaid
flowchart TD
    UIParams["User Parameters- batch_size- total_epoch- exp_name- gpu_numbers1Ba- lora_rank, etc."]
    CheckNull["p_train_SoVITSis None?"]
    LoadConfig["Load base configs2.json or s2{version}.jsonwebui.py:507-514"]
    ModifyConfig["Modify config- Update batch_size- Set pretrained paths- Configure LoRAwebui.py:519-536"]
    AdjustFP16["is_half== False?"]
    DisableFP16["data['train']['fp16_run'] = Falsebatch_size = max(1, batch_size // 2)"]
    WriteTemp["Write to tmp_s2.jsonwebui.py:538-540"]
    SelectScript["version inv3/v4?"]
    ScriptV12["cmd = 's2_train.py'webui.py:542"]
    ScriptV34["cmd = 's2_train_v3_lora.py'webui.py:544"]
    Spawn["p_train_SoVITS = Popen(cmd)webui.py:553"]
    Wait["p_train_SoVITS.wait()Block until training completes"]
    Refresh["SoVITS_dropdown_update,GPT_dropdown_update =change_choices()webui.py:556"]
    Cleanup["p_train_SoVITS = None"]
    ShowOccupied["Return 'occupy' message"]

    UIParams --> CheckNull
    CheckNull --> LoadConfig
    CheckNull --> ShowOccupied
    LoadConfig --> ModifyConfig
    ModifyConfig --> AdjustFP16
    AdjustFP16 --> DisableFP16
    AdjustFP16 --> WriteTemp
    DisableFP16 --> WriteTemp
    WriteTemp --> SelectScript
    SelectScript --> ScriptV12
    SelectScript --> ScriptV34
    ScriptV12 --> Spawn
    ScriptV34 --> Spawn
    Spawn --> Wait
    Wait --> Refresh
    Refresh --> Cleanup
```
**Configuration Modifications**

Key parameters modified before training:

1.  `batch_size`: Halved if FP32 mode
2.  `gpu_numbers`: Set via config dict, not environment variable (DDP handles internally)
3.  `pretrained_s2G/s2D`: Initialize from pretrained weights
4.  `lora_rank`: Only for v3/v4 LoRA training
5.  `grad_ckpt`: Gradient checkpointing for memory efficiency

Sources: [webui.py489-583](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L489-L583)

### GPT Training Configuration

```mermaid
flowchart TD
    UIParams["User Parameters- batch_size- total_epoch- exp_name- gpu_numbers- if_dpo, etc."]
    CheckNull["p_train_GPTis None?"]
    LoadConfig["Load YAML configs1longer.yaml (v1)or s1longer-v2.yaml (v2+)webui.py:604-608"]
    ModifyConfig["Modify config- Update batch_size- Set paths- Configure DPOwebui.py:613-627"]
    SetGPUEnv["os.environ['_CUDA_VISIBLE_DEVICES']= fix_gpu_numbers(gpu_numbers)webui.py:630"]
    SetHz["os.environ['hz'] = '25hz'webui.py:631"]
    WriteTemp["Write to tmp_s1.yamlwebui.py:632-634"]
    BuildCmd["cmd = 's1_train.py--config_file tmp_s1.yaml'webui.py:636"]
    Spawn["p_train_GPT = Popen(cmd)webui.py:645"]
    Wait["p_train_GPT.wait()Block until training completes"]
    Refresh["Update weight dropdownschange_choices()webui.py:648"]
    Cleanup["p_train_GPT = None"]
    ShowOccupied["Return 'occupy' message"]

    UIParams --> CheckNull
    CheckNull --> LoadConfig
    CheckNull --> ShowOccupied
    LoadConfig --> ModifyConfig
    ModifyConfig --> SetGPUEnv
    SetGPUEnv --> SetHz
    SetHz --> WriteTemp
    WriteTemp --> BuildCmd
    BuildCmd --> Spawn
    Spawn --> Wait
    Wait --> Refresh
    Refresh --> Cleanup
```
**GPT-Specific Environment Setup**

Unlike SoVITS training, GPT training:

1.  Uses environment variable `_CUDA_VISIBLE_DEVICES` for GPU selection (gets converted inside training script)
2.  Sets semantic token rate via `os.environ['hz']`
3.  Relies on PyTorch Lightning's DDP for multi-GPU coordination

Sources: [webui.py590-675](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L590-L675)

---

## Data Preparation Pipeline Management

### One-Click Pipeline (1Aabc)

The one-click preparation pipeline orchestrates three sequential stages, each with multi-GPU parallel processing:

```mermaid
flowchart TD
    Start["open1abc() calledwebui.py:1046-1261"]
    CheckNull["ps1abcis empty?"]
    CheckStage1A["2-name2text.txtexists andvalid?"]
    Stage1A["Stage 1A: BERT Extractionfor i_part in gpu_names:  spawn 1-get-text.py  ps1abc.append(p)webui.py:1083-1095"]
    Wait1A["for p in ps1abc:  p.wait()webui.py:1101-1102"]
    Merge1A["Merge partial files2-name2text-0.txt +2-name2text-1.txt -> ...webui.py:1104-1111"]
    Stage1B["Stage 1B: Hubert Extractionfor i_part in gpu_names:  spawn 2-get-hubert-wav32k.py  ps1abc.append(p)webui.py:1130-1142"]
    Wait1B["for p in ps1abc:  p.wait()webui.py:1148-1149"]
    CheckV2Pro["'Pro' inversion?"]
    StageSV["Speaker Verificationfor i_part in gpu_names:  spawn 2-get-sv.py  ps1abc.append(p)webui.py:1152-1164"]
    WaitSV["for p in ps1abc:  p.wait()webui.py:1165-1166"]
    CheckStage1C["6-name2semantic.tsvexists andvalid?"]
    Stage1C["Stage 1C: Semantic Tokensfor i_part in gpu_names:  spawn 3-get-semantic.py  ps1abc.append(p)webui.py:1192-1204"]
    Wait1C["for p in ps1abc:  p.wait()webui.py:1210-1211"]
    Merge1C["Merge semantic files6-name2semantic-0.tsv +6-name2semantic-1.tsv -> ...webui.py:1213-1220"]
    Cleanup["ps1abc = []yield 'finish'webui.py:1226-1230"]
    ShowOccupied["Return 'occupy' message"]

    Start --> CheckNull
    CheckNull --> ShowOccupied
    CheckNull --> CheckStage1A
    CheckStage1A --> Stage1A
    CheckStage1A --> Stage1B
    Stage1A --> Wait1A
    Wait1A --> Merge1A
    Merge1A --> Stage1B
    Stage1B --> Wait1B
    Wait1B --> CheckV2Pro
    CheckV2Pro --> StageSV
    CheckV2Pro --> CheckStage1C
    StageSV --> WaitSV
    WaitSV --> CheckStage1C
    CheckStage1C --> Stage1C
    CheckStage1C --> Cleanup
    Stage1C --> Wait1C
    Wait1C --> Merge1C
    Merge1C --> Cleanup
```
**Pipeline Characteristics**

1.  **Skip Logic**: Checks for existing output files before running each stage
2.  **Sequential Stages**: 1A → 1B → (1B-SV if v2Pro) → 1C must run in order
3.  **Parallel Within Stages**: Each stage spawns multiple GPU processes
4.  **Progress Updates**: Yields UI updates like "1A-Doing", "1A-Done, 1B-Doing"
5.  **Error Recovery**: Try-catch wrapper calls `close1abc()` on failure

Sources: [webui.py1046-1261](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1046-L1261)

### File Merging Strategy

After parallel processing completes, partial results are merged:

```mermaid
flowchart TD
    P0["2-name2text-0.txt(GPU 0 results)"]
    P1["2-name2text-1.txt(GPU 1 results)"]
    P2["2-name2text-2.txt(GPU 2 results)"]
    Read["Read all partial filesopt = []for i_part in range(all_parts):  with open(txt_path) as f:    opt += f.read().split('')"]
    Merge["Merge into single filewith open(path_text, 'w') as f:  f.write(''.join(opt) + '')"]
    Delete["Delete partial filesos.remove(txt_path)"]
    Final["2-name2text.txt(Combined results)"]

    P0 --> Read
    P1 --> Read
    P2 --> Read
    Read --> Merge
    Merge --> Delete
    Delete --> Final
```
This pattern is used for:

-   Text features: [webui.py819-827](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L819-L827)
-   Semantic tokens: [webui.py1003-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1003-L1011) [webui.py1213-1220](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1213-L1220)

Sources: [webui.py819-827](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L819-L827) [webui.py1003-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1003-L1011) [webui.py1213-1220](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1213-L1220)

---

## Subprocess Tool Launching

### WebUI Subprocess Management

Some tools launch their own Gradio WebUIs in separate processes:

```mermaid
flowchart TD
    Tools["Tool WebUIs"]
    MainUI["Main WebUIwebui.pyPort 9874"]
    InferUI["Inference WebUIinference_webui.pyPort 9872"]
    UVR5UI["UVR5 WebUItools/uvr5/webui.pyPort 9873"]
    SubfixUI["Annotation WebUItools/subfix_webui.pyPort 9871"]
    EnvVars["EnvironmentVariables"]

    MainUI --> InferUI
    MainUI --> UVR5UI
    MainUI --> SubfixUI
    InferUI --> EnvVars
    UVR5UI --> EnvVars
    SubfixUI --> EnvVars
```
**Inference WebUI Spawning**

```
# webui.py:331-363def change_tts_inference(...):    if p_tts_inference is None:        os.environ["gpt_path"] = gpt_path        os.environ["sovits_path"] = sovits_path        os.environ["cnhubert_base_path"] = cnhubert_base_path        os.environ["bert_path"] = bert_path        os.environ["_CUDA_VISIBLE_DEVICES"] = str(fix_gpu_number(gpu_number))        os.environ["is_half"] = str(is_half)        os.environ["infer_ttswebui"] = str(webui_port_infer_tts)        os.environ["is_share"] = str(is_share)                cmd = f'"{python_exec}" -s GPT_SoVITS/inference_webui.py "{language}"'        p_tts_inference = Popen(cmd, shell=True)
```
The spawned process reads these environment variables to configure itself without requiring command-line arguments.

Sources: [webui.py331-363](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L331-L363) [webui.py270-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L270-L295) [webui.py301-325](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L301-L325)

---

## Resource Cleanup and Memory Management

### CUDA Memory Cleanup in API

The API server provides explicit cleanup functions for models that consume significant GPU memory:

```mermaid
flowchart TD
    Models["Loaded Modelsin api.py"]
    CleanBigVGAN["clean_bigvgan_model()api.py:215-223"]
    CleanHiFiGAN["clean_hifigan_model()api.py:204-212"]
    CleanSV["clean_sv_cn_model()api.py:226-234"]
    ToCPU["model = model.cpu()Move to CPU memory"]
    SetNone["model = NoneRelease reference"]
    EmptyCache["torch.cuda.empty_cache()Free GPU memory"]

    CleanBigVGAN --> ToCPU
    CleanHiFiGAN --> ToCPU
    CleanSV --> ToCPU
    ToCPU --> SetNone
    SetNone --> EmptyCache
```
**Cleanup Pattern**

All cleanup functions follow the same pattern:

1.  Move model to CPU (if exists)
2.  Set global variable to `None`
3.  Call `torch.cuda.empty_cache()` to release cached memory

This is important because:

-   BigVGAN and HiFiGAN are ~200MB vocoder models
-   Speaker verification model is ~100MB
-   Multiple versions may be loaded during model switching

Sources: [api.py204-234](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L204-L234)

### Lazy Initialization Strategy

Models are initialized only when needed:

```mermaid
flowchart TD
    Request["TTS Requestapi.py:830-1068"]
    CheckVersion["model version?"]
    V12["v1/v2/v2Pro"]
    V3["v3"]
    V4["v4"]
    CheckBigVGAN["bigvgan_modelis None?"]
    CheckHiFiGAN["hifigan_modelis None?"]
    CheckSV["sv_cn_modelis None?(v2Pro only)"]
    InitBigVGAN["init_bigvgan()Load BigVGAN v2api.py:237-252"]
    InitHiFiGAN["init_hifigan()Load HiFiGAN v4api.py:255-279"]
    InitSV["init_sv_cn()Load eres2netv2api.py:285-287"]
    UseModel["Use existing modelfrom global variable"]

    Request --> CheckVersion
    CheckVersion --> V12
    CheckVersion --> V3
    CheckVersion --> V4
    V3 --> CheckBigVGAN
    V4 --> CheckHiFiGAN
    V12 --> CheckSV
    CheckBigVGAN --> InitBigVGAN
    CheckBigVGAN --> UseModel
    CheckHiFiGAN --> InitHiFiGAN
    CheckHiFiGAN --> UseModel
    CheckSV --> InitSV
    CheckSV --> UseModel
    InitBigVGAN --> UseModel
    InitHiFiGAN --> UseModel
    InitSV --> UseModel
```
This ensures:

-   Only required models are loaded into VRAM
-   Model switching between versions is efficient
-   Memory footprint is minimized

Sources: [api.py854-862](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L854-L862) [api.py1016-1021](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L1016-L1021) [api.py890-893](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L890-L893)

---

## Batch Size and Precision Adjustment

### Automatic Batch Size Calculation

The system calculates default batch sizes based on available GPU memory:

```mermaid
flowchart TD
    SetDefault["set_default()webui.py:104-139"]
    CheckGPU["IS_GPU(GPU available)?"]
    MinMem["minmem = min(mem)Smallest GPU VRAM"]
    CheckVersion["version in{v3, v4}?"]
    BatchV12["default_batch_size =minmem // 2default_batch_size_s1 =minmem // 2"]
    BatchV34["default_batch_size =minmem // 8default_batch_size_s1 =minmem // 2"]
    CPUBatch["default_batch_size =psutil.virtual_memory().total/ 1024^3 / 4"]
    Clamp["Ensure minimum 1default_batch_size = max(1, ...)"]
    MaxBatch["default_max_batch_size =default_batch_size * 3"]

    SetDefault --> CheckGPU
    CheckGPU --> MinMem
    CheckGPU --> CPUBatch
    MinMem --> CheckVersion
    CheckVersion --> BatchV12
    CheckVersion --> BatchV34
    BatchV12 --> Clamp
    BatchV34 --> Clamp
    CPUBatch --> Clamp
    Clamp --> MaxBatch
```
**Batch Size Formulas**

| Condition | SoVITS Batch Size | GPT Batch Size | Reasoning |
| --- | --- | --- | --- |
| GPU, v1/v2 | VRAM ÷ 2 | VRAM ÷ 2 | Standard memory usage |
| GPU, v3/v4 | VRAM ÷ 8 | VRAM ÷ 2 | CFM requires more memory |
| CPU | RAM ÷ 4 | RAM ÷ 4 | Conservative for CPU training |

The formula uses GPU memory in GB as the divisor input (e.g., 8GB GPU → batch\_size = 4 for v1/v2).

Sources: [webui.py104-139](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L104-L139)

### Precision Fallback for FP32

When `is_half=False`, the system automatically adjusts settings:

```mermaid
flowchart TD
    CheckHalf["is_half== False?"]
    SoVITS["SoVITS Training Config"]
    GPT["GPT Training Config"]
    SoVITSAdj["data['train']['fp16_run'] = Falsebatch_size = max(1, batch_size // 2)webui.py:519-521"]
    GPTAdj["data['train']['precision'] = '32'batch_size = max(1, batch_size // 2)webui.py:613-615"]
    NoAdj["Use FP16 settingsNo adjustment"]

    CheckHalf --> SoVITS
    CheckHalf --> GPT
    CheckHalf --> NoAdj
    SoVITS --> SoVITSAdj
    GPT --> GPTAdj
```
FP32 mode uses 2x more memory per parameter, so batch size is halved to maintain similar memory usage.

Sources: [webui.py519-521](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L519-L521) [webui.py613-615](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L613-L615)

---

## Training Configuration File Management

### Temporary Configuration Pattern

Training processes use temporary configuration files to avoid conflicts:

```mermaid
flowchart TD
    BaseConfig["Base Configs2.json ors1longer.yaml"]
    LoadAndModify["Load → ModifyPython dict/YAML"]
    TempFile["Temporary ConfigTEMP/tmp_s2.json orTEMP/tmp_s1.yaml"]
    TrainingScript["Training Scripts2_train.py ors1_train.py"]
    Cleanup["Temp file persistsfor debugging,overwritten on next run"]

    BaseConfig --> LoadAndModify
    LoadAndModify --> TempFile
    TempFile --> TrainingScript
    TrainingScript --> Cleanup
```
**Configuration Flow**

1.  Load base config from `GPT_SoVITS/configs/`
2.  Modify parameters based on user input
3.  Write to `TEMP/tmp_s2.json` or `TEMP/tmp_s1.yaml`
4.  Pass temp file path to training script
5.  Temp file remains for inspection but gets overwritten next run

Sources: [webui.py538-540](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L538-L540) [webui.py632-634](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L632-L634)

### Multi-GPU Training Configuration

**SoVITS Multi-GPU (s2\_train.py)**

GPU allocation is handled via config file, not environment variable:

```
# webui.py:530data["train"]["gpu_numbers"] = gpu_numbers1Ba  # e.g., "0,1,2" # Inside s2_train.py (not shown in provided files)# Reads config["train"]["gpu_numbers"]# Uses torch.nn.DataParallel or DistributedDataParallel
```
**GPT Multi-GPU (s1\_train.py)**

Uses environment variable for PyTorch Lightning DDP:

```
# webui.py:630os.environ["_CUDA_VISIBLE_DEVICES"] = str(fix_gpu_numbers(gpu_numbers.replace("-", ","))) # Inside s1_train.py (not shown in provided files)# PyTorch Lightning trainer reads CUDA_VISIBLE_DEVICES# Automatically sets up DDP across visible GPUs
```
Sources: [webui.py530](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L530-L530) [webui.py630](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L630-L630)

---

## Process Monitoring and UI Integration

### Gradio UI Updates via Yielding

Process management functions use Python generators to provide real-time UI updates:

```mermaid
flowchart TD
    UserClick["User clicks button"]
    FunctionCall["Call process function(returns generator)"]
    Yield1["yield (  'Process opening',  hide_open_button,  show_close_button)"]
    GradioUpdate["Gradio updates UIimmediately"]
    SpawnWait["Spawn processp.wait()"]
    Yield2["yield (  'Process complete',  show_open_button,  hide_close_button)"]
    GradioFinal["Gradio final update"]

    UserClick --> FunctionCall
    FunctionCall --> Yield1
    Yield1 --> GradioUpdate
    GradioUpdate --> SpawnWait
    SpawnWait --> Yield2
    Yield2 --> GradioFinal
```
**Yield Pattern**

All process management functions follow this pattern:

```
def open_process(...):    if process_var is None:        # Initial yield: update UI to "running" state        yield (            process_info(name, "opened"),            {"__type__": "update", "visible": False},  # hide open button            {"__type__": "update", "visible": True},   # show close button        )                # Do actual work        p = Popen(cmd, shell=True)        p.wait()                # Final yield: update UI to "complete" state        yield (            process_info(name, "finish"),            {"__type__": "update", "visible": True},   # show open button            {"__type__": "update", "visible": False},  # hide close button        )
```
Sources: [webui.py280-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L280-L295) [webui.py386-405](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L386-L405) [webui.py812-840](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L812-L840)

### Process State Messages

The `process_info()` function provides internationalized status messages:

| Indicator | English Meaning | Used When |
| --- | --- | --- |
| `"opened"` | "Process opened" | Process starts |
| `"closed"` | "Process closed" | Process terminated |
| `"running"` | "Process running" | Process in progress |
| `"finish"` | "Process finished" | Process completed successfully |
| `"failed"` | "Process failed" | Process encountered error |
| `"occupy"` | "Process occupied, must terminate before starting next" | Tried to start while running |

Sources: [webui.py244-264](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L244-L264)

---

## Summary

The GPT-SoVITS process management system provides:

1.  **Robust Hardware Detection**: Automatic GPU enumeration with capability assessment
2.  **Flexible GPU Allocation**: Support for single-GPU, multi-GPU, and multi-process scenarios
3.  **Safe Process Lifecycle**: Prevention of concurrent execution via null checks
4.  **Platform Portability**: Cross-platform process termination (Windows/Unix)
5.  **Memory Optimization**: Automatic batch size calculation and precision fallback
6.  **User-Friendly UI**: Real-time status updates via generator pattern
7.  **Resource Cleanup**: Explicit memory management for GPU models

The architecture balances simplicity (global process variables) with functionality (multi-GPU parallel processing) to provide a reliable training and inference environment.

Sources: [webui.py1-1261](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1-L1261) [config.py148-196](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L148-L196) [api.py204-287](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L204-L287)
