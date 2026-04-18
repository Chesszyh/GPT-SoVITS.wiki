# 进程管理与 GPU 分配 (Process Management and GPU Allocation)

相关源文件

-   [api.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py)
-   [config.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py)
-   [webui.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py)

本文档描述了 GPT-SoVITS 如何为各种工具管理操作系统进程，以及如何在这些进程之间分配 GPU 资源。该系统协调多个并发 Python 子进程 (Concurrent Python subprocesses)（训练、预处理、推理），同时仔细管理 GPU 显存和计算资源 (GPU memory and compute resources)，以防止冲突并最大限度地提高硬件利用率。

有关模型加载和版本检测的信息，请参阅[版本检测与模型加载](zh-8.3-version-detection-and-model-loading)。有关触发这些进程的主 WebUI 界面的详细信息，请参阅[主 WebUI](zh-3.1-main-webui)。

---

## 硬件检测与能力评估 (Hardware Detection and Capability Assessment)

系统在启动时执行自动硬件检测 (Hardware Detection)，以确定可用的计算资源及其能力。这些信息在整个代码库中用于对精度 (Precision)、批处理大小 (Batch sizes) 和设备分配 (Device allocation) 做出智能决策。

### GPU 枚举过程 (GPU Enumeration Process)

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
**硬件检测逻辑**

`get_device_dtype_sm` 函数根据三个标准评估每个 GPU 的适用性：

| 标准 | 阈值 | 结果 |
| --- | --- | --- |
| 显存 | < 4GB | 回退到 CPU |
| SM 版本 (SM Version) | < 5.3 | 回退到 CPU |
| SM 版本 | 6.1 或 16xx 系列 | CUDA 上的 FP32 |
| SM 版本 | \> 6.1 | CUDA 上的 FP16 |

来源： [config.py149-168](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L149-L168) [config.py179-195](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L179-L195)

### 设备选择策略 (Device Selection Strategy)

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
系统通过优先考虑计算能力 (Compute capability) (SM 版本) 而非显存大小，为推理选择性能最强的 GPU。这确保了在可用时优先选用带有张量核心 (Tensor cores) 的现代架构。

来源： [config.py194-195](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L194-L195)

---

## GPU 分配架构 (GPU Allocation Architecture)

### 环境变量控制 (Environment Variable Control)

GPT-SoVITS 使用 `_CUDA_VISIBLE_DEVICES` 环境变量 (Environment Variable)（而非标准的 `CUDA_VISIBLE_DEVICES`）来控制生成的子进程的 GPU 可见性。下划线前缀可防止与用户设置的环境变量发生冲突。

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
**GPU 编号验证 (GPU Number Validation)**

验证函数确保 GPU 索引在 `GPU_INDEX` 设置的有效范围内：

```
# 示例：对于一个 3-GPU 系统，GPU_INDEX = {0, 1, 2}# 输入："5" -> 输出：default_gpu_numbers (例如 0)# 输入："0,1,5" -> 输出："0,1,0" (5 被限制为默认值)
```
来源： [webui.py145-161](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L145-L161)

### 多 GPU 分配策略 (Multi-GPU Allocation Strategy)

对于数据预处理 (Data Preprocessing) 任务，系统支持使用连字符分隔格式 (Hyphen-separated format) 将工作拆分到多个 GPU 上：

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
**并行处理模式 (Parallel Processing Pattern)**

每个生成的进程都会接收到：

-   `i_part`：当前分区索引 (Partition index)（从 0 开始）
-   `all_parts`：总分区数
-   `_CUDA_VISIBLE_DEVICES`：分配的 GPU 索引

子进程脚本根据这些参数划分工作负载 (Workload)：

```
# 在子进程中（例如 1-get-text.py）i_part = int(os.environ['i_part'])all_parts = int(os.environ['all_parts'])# 处理满足以下条件的条目：idx % all_parts == i_part
```
来源： [webui.py796-811](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L796-L811) [webui.py889-901](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L889-L901) [webui.py983-995](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L983-L995)

---

## 进程管理架构 (Process Management Architecture)

### 全局进程注册表 (Global Process Registry)

WebUI 维护全局变量来跟踪活动的子进程：

| 变量 | 类型 | 用途 | 单例 (Singleton) |
| --- | --- | --- | --- |
| `p_label` | `Popen` | 标注 WebUI 子进程 | 是 |
| `p_uvr5` | `Popen` | UVR5 人声分离 WebUI | 是 |
| `p_asr` | `Popen` | ASR 转录子进程 | 是 |
| `p_denoise` | `Popen` | 去噪子进程 | 是 |
| `p_tts_inference` | `Popen` | 推理 WebUI 子进程 | 是 |
| `p_train_SoVITS` | `Popen` | SoVITS 训练子进程 | 是 |
| `p_train_GPT` | `Popen` | GPT 训练子进程 | 是 |
| `ps_slice` | `list[Popen]` | 音频切割子进程 | 否（多进程） |
| `ps1a` | `list[Popen]` | BERT/文本特征提取 | 否（多 GPU） |
| `ps1b` | `list[Popen]` | Hubert 特征提取 | 否（多 GPU） |
| `ps1c` | `list[Popen]` | 语义令牌提取 | 否（多 GPU） |
| `ps1abc` | `list[Popen]` | 一键准备流水线 | 否（多阶段） |

来源： [webui.py204-208](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L204-L208) [webui.py485-486](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L485-L486) [webui.py586-587](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L586-L587) [webui.py678-679](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L678-L679) [webui.py776-777](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L776-L777) [webui.py865-867](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L865-L867) [webui.py956-957](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L956-L957) [webui.py1042-1043](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1042-L1043)

### 进程生命周期状态机 (Process Lifecycle State Machine)

> **[Mermaid 状态图]**
> *(图表结构无法解析)*

来源： [webui.py270-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L270-L295) [webui.py371-414](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L371-L414) [webui.py780-840](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L780-L840)

### 进程生成模式 (Process Spawning Pattern)

所有工具的进程生成都遵循一致的模式：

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
来源： [webui.py780-846](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L780-L846) [webui.py870-937](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L870-L937) [webui.py960-1023](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L960-L1023)

---

## 特定平台的进程终止 (Platform-Specific Process Termination)

### 跨平台终止策略 (Cross-Platform Kill Strategy)

系统根据操作系统使用不同的终止策略 (Termination strategies)：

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
**Windows 终止**

使用带有以下标志的 `taskkill`：

-   `/t`：终止进程树 (Process tree)（包括子进程）
-   `/f`：强制终止
-   `/pid`：目标进程 ID

**Unix 终止**

使用 `psutil` 递归寻找子进程，然后发送 `SIGTERM` 信号。这种方法更细粒度，但需要 `psutil` 库来实现可靠的进程树遍历。

来源： [webui.py211-241](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L211-L241)

---

## 训练进程管理 (Training Process Management)

### SoVITS 训练配置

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
**配置修改**

训练前修改的关键参数：

1.  `batch_size`：如果在 FP32 模式下则减半
2.  `gpu_numbers`：通过配置字典设置，而非环境变量（DDP 在内部处理）
3.  `pretrained_s2G/s2D`：从预训练权重初始化
4.  `lora_rank`：仅用于 v3/v4 LoRA 训练 (LoRA training)
5.  `grad_ckpt`：用于提高内存效率的梯度检查点 (Gradient checkpointing)

来源： [webui.py489-583](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L489-L583)

### GPT 训练配置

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
**GPT 特定的环境设置**

与 SoVITS 训练不同，GPT 训练：

1.  使用环境变量 `_CUDA_VISIBLE_DEVICES` 进行 GPU 选择（在训练脚本内部转换）
2.  通过 `os.environ['hz']` 设置语义令牌速率
3.  依靠 PyTorch Lightning 的 DDP (分布式数据并行) 进行多 GPU 协调

来源： [webui.py590-675](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L590-L675)

---

## 数据准备流水线管理 (Data Preparation Pipeline Management)

### 一键准备流水线 (One-Click Pipeline) (1Aabc)

一键准备流水线协调了三个顺序阶段，每个阶段都具有多 GPU 并行处理能力：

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
**流水线特性**

1.  **跳过逻辑**：在运行每个阶段之前检查现有的输出文件
2.  **顺序阶段**：必须按 1A → 1B → (如果是 v2Pro 则执行 1B-SV) → 1C 的顺序运行
3.  **阶段内并行**：每个阶段会生成多个 GPU 进程
4.  **进度更新**：产生 UI 更新，如 "1A-Doing", "1A-Done, 1B-Doing"
5.  **错误恢复**：try-catch 封装器在失败时调用 `close1abc()`

来源： [webui.py1046-1261](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1046-L1261)

### 文件合并策略 (File Merging Strategy)

在并行处理完成后，部分结果将被合并：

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
该模式用于：

-   文本特征： [webui.py819-827](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L819-L827)
-   语义令牌： [webui.py1003-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1003-L1011) [webui.py1213-1220](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1213-L1220)

来源： [webui.py819-827](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L819-L827) [webui.py1003-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1003-L1011) [webui.py1213-1220](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1213-L1220)

---

## 子进程工具启动 (Subprocess Tool Launching)

### WebUI 子进程管理

某些工具在单独的进程中启动它们自己的 Gradio WebUI：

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
**生成推理 WebUI**

```
# webui.py:331-363def change_tts_inference(...):    if p_tts_inference is None:        os.environ["gpt_path"] = gpt_path        os.environ["sovits_path"] = sovits_path        os.environ["cnhubert_base_path"] = cnhubert_base_path        os.environ["bert_path"] = bert_path        os.environ["_CUDA_VISIBLE_DEVICES"] = str(fix_gpu_number(gpu_number))        os.environ["is_half"] = str(is_half)        os.environ["infer_ttswebui"] = str(webui_port_infer_tts)        os.environ["is_share"] = str(is_share)                cmd = f'"{python_exec}" -s GPT_SoVITS/inference_webui.py "{language}"'        p_tts_inference = Popen(cmd, shell=True)
```
生成的进程读取这些环境变量来配置自身，而不需要命令行参数。

来源： [webui.py331-363](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L331-L363) [webui.py270-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L270-L295) [webui.py301-325](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L301-L325)

---

## 资源清理与显存管理 (Resource Cleanup and Memory Management)

### API 中的 CUDA 显存清理

API 服务器为消耗大量 GPU 显存的模型提供了显式的清理函数：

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
**清理模式**

所有清理函数都遵循相同的模式：

1.  将模型移动到 CPU (如果存在)
2.  将全局变量设置为 `None`
3.  调用 `torch.cuda.empty_cache()` 来释放缓存的显存

这一点非常重要，因为：

-   BigVGAN 和 HiFiGAN 是约 200MB 的声码器模型
-   人声验证模型约为 100MB
-   在模型切换期间可能会加载多个版本

来源： [api.py204-234](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L204-L234)

### 延迟初始化策略 (Lazy Initialization Strategy)

模型仅在需要时进行初始化：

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
这确保了：

-   仅将所需的模型加载到显存 (VRAM) 中
-   不同版本之间的模型切换是高效的
-   最大限度地减少内存占用 (Memory footprint)

来源： [api.py854-862](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L854-L862) [api.py1016-1021](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L1016-L1021) [api.py890-893](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L890-L893)

---

## 批处理大小与精度调整 (Batch Size and Precision Adjustment)

### 自动批处理大小计算

系统根据可用的 GPU 显存计算默认批处理大小：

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
**批处理大小公式**

| 条件 | SoVITS 批处理大小 | GPT 批处理大小 | 原因 |
| --- | --- | --- | --- |
| GPU, v1/v2 | VRAM ÷ 2 | VRAM ÷ 2 | 标准显存使用 |
| GPU, v3/v4 | VRAM ÷ 8 | VRAM ÷ 2 | CFM 需要更多显存 |
| CPU | RAM ÷ 4 | RAM ÷ 4 | CPU 训练的保守估计 |

该公式使用以 GB 为单位的 GPU 显存作为除数输入（例如，8GB GPU → v1/v2 的 `batch_size` = 4）。

来源： [webui.py104-139](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L104-L139)

### FP32 的精度回退 (Precision Fallback for FP32)

当 `is_half=False` 时，系统会自动调整设置：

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
FP32 模式下每个参数使用的显存是 FP16 的 2 倍，因此批处理大小减半以维持类似的显存使用量。

来源： [webui.py519-521](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L519-L521) [webui.py613-615](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L613-L615)

---

## 训练配置文件管理 (Training Configuration File Management)

### 临时配置模式 (Temporary Configuration Pattern)

训练过程使用临时配置文件以避免冲突：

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
**配置流程**

1.  从 `GPT_SoVITS/configs/` 加载基础配置
2.  根据用户输入修改参数
3.  写入 `TEMP/tmp_s2.json` 或 `TEMP/tmp_s1.yaml`
4.  将临时文件路径传递给训练脚本
5.  临时文件保留以供检查，但在下次运行期间会被覆盖

来源： [webui.py538-540](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L538-L540) [webui.py632-634](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L632-L634)

### 多 GPU 训练配置 (Multi-GPU Training Configuration)

**SoVITS 多 GPU (s2\_train.py)**

GPU 分配通过配置文件处理，而非环境变量：

```
# webui.py:530data["train"]["gpu_numbers"] = gpu_numbers1Ba  # 例如 "0,1,2" # 在 s2_train.py 内部（未在提供的文件中显示）# 读取 config["train"]["gpu_numbers"]# 使用 torch.nn.DataParallel 或 DistributedDataParallel
```
**GPT 多 GPU (s1\_train.py)**

使用环境变量来实现 PyTorch Lightning DDP：

```
# webui.py:630os.environ["_CUDA_VISIBLE_DEVICES"] = str(fix_gpu_numbers(gpu_numbers.replace("-", ","))) # 在 s1_train.py 内部（未在提供的文件中显示）# PyTorch Lightning trainer 读取 CUDA_VISIBLE_DEVICES# 在可见的 GPU 上自动设置 DDP
```
来源： [webui.py530](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L530-L530) [webui.py630](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L630-L630)

---

## 进程监控与 UI 集成 (Process Monitoring and UI Integration)

### 通过 Yield 进行 Gradio UI 更新

进程管理函数使用 Python 生成器 (Generator) 提供实时的 UI 更新：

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
**Yield 模式**

所有进程管理函数都遵循此模式：

```
def open_process(...):    if process_var is None:        # 初始 yield：将 UI 更新为 "运行中" 状态        yield (            process_info(name, "opened"),            {"__type__": "update", "visible": False},  # 隐藏打开按钮            {"__type__": "update", "visible": True},   # 显示关闭按钮        )                # 执行实际工作        p = Popen(cmd, shell=True)        p.wait()                # 最终 yield：将 UI 更新为 "完成" 状态        yield (            process_info(name, "finish"),            {"__type__": "update", "visible": True},   # 显示打开按钮            {"__type__": "update", "visible": False},  # 隐藏关闭按钮        )
```
来源： [webui.py280-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L280-L295) [webui.py386-405](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L386-L405) [webui.py812-840](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L812-L840)

### 进程状态消息 (Process State Messages)

`process_info()` 函数提供了国际化的状态消息：

| 指示器 | 英文含义 | 使用场景 |
| --- | --- | --- |
| `"opened"` | "Process opened" | 进程启动 |
| `"closed"` | "Process closed" | 进程被终止 |
| `"running"` | "Process running" | 进程进行中 |
| `"finish"` | "Process finished" | 进程成功完成 |
| `"failed"` | "Process failed" | 进程遇到错误 |
| `"occupy"` | "Process occupied, must terminate before starting next" | 正在运行时尝试启动 |

来源： [webui.py244-264](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L244-L264)

---

## 总结 (Summary)

GPT-SoVITS 的进程管理系统提供了：

1.  **稳健的硬件检测**：具有能力评估的自动 GPU 枚举
2.  **灵活的 GPU 分配**：支持单 GPU、多 GPU 和多进程场景
3.  **安全的进程生命周期**：通过空值检查防止并发执行
4.  **平台可移植性**：跨平台进程终止（Windows/Unix）
5.  **显存优化**：自动批处理大小计算和精度回退
6.  **用户友好的 UI**：通过生成器模式实现实时状态更新
7.  **资源清理**：针对 GPU 模型的显式内存管理

该架构平衡了简单性（全局进程变量）和功能性（多 GPU 并行处理），以提供可靠的训练和推理环境。

来源： [webui.py1-1261](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/webui.py#L1-L1261) [config.py148-196](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py#L148-L196) [api.py204-287](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api.py#L204-L287)
