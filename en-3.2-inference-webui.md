# Inference WebUI

Relevant source files

-   [GPT\_SoVITS/inference\_webui.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py)
-   [GPT\_SoVITS/inference\_webui\_fast.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py)
-   [GPT\_SoVITS/process\_ckpt.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/process_ckpt.py)
-   [tools/assets.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/tools/assets.py)

The Inference WebUI is a dedicated Gradio-based interface for TTS generation, separate from the comprehensive [Main WebUI](en-3.1-main-webui). It provides a streamlined experience focused exclusively on inference with trained GPT-SoVITS models. Users can upload reference audio, configure synthesis parameters, and generate speech without training capabilities.

This interface serves as the interactive frontend, while programmatic access is available via [REST API](en-3.3-rest-api). The underlying inference implementation is documented in [TTS Inference Process](en-7.1-tts-inference-process).

## Overview and Architecture

GPT-SoVITS provides two inference WebUI implementations with different architectural philosophies:

### Architecture Comparison: Direct vs Pipeline

```mermaid
flowchart TD
    IW2["gr.Blocks"]
    IW2_Load["change_sovits_weights"]
    IW2_GPT["change_gpt_weights"]
    IW2_Infer["inference"]
    IW2_TTS["tts_pipelineTTS class"]
    IW2_Config["tts_configTTS_Config"]
    IW1["gr.Blocks"]
    IW1_Load["change_sovits_weights"]
    IW1_GPT["change_gpt_weights"]
    IW1_Infer["get_tts_wav"]
    IW1_VITS["vq_modelSynthesizerTrn/TrnV3"]
    IW1_BigV["bigvgan_modelBigVGAN.from_pretrained"]
    IW1_HiFi["hifigan_modelGenerator"]
    IW1_SV["sv_cn_modelSV"]
    IW1_T2S["t2s_modelText2SemanticLightningModule"]
    IW1_BERT["bert_modelAutoModelForMaskedLM"]
    IW1_SSL["ssl_modelcnhubert.get_model"]

    IW2 --> IW2_Load
    IW2 --> IW2_GPT
    IW2 --> IW2_Infer
    IW2 --> Load_IW2_TTS
    IW2 --> GPT_IW2_TTS
    IW2 --> Infer_IW2_TTS
    IW2 --> TTS_IW2_Config
    IW2 --> Config_IW2_TTS
    IW2 --> Config_IW2_TTS
    IW1 --> IW1_Load
    IW1 --> IW1_GPT
    IW1 --> IW1_Infer
    IW1 --> Load_IW1_VITS
    IW1 --> Load_IW1_BigV
    IW1 --> Load_IW1_HiFi
    IW1 --> Load_IW1_SV
    IW1 --> GPT_IW1_T2S
    IW1 --> Infer_IW1_BERT
    IW1 --> Infer_IW1_SSL
    IW1 --> Infer_IW1_T2S
    IW1 --> Infer_IW1_VITS
```
**Sources:** [GPT\_SoVITS/inference\_webui.py1-220](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L1-L220) [GPT\_SoVITS/inference\_webui\_fast.py1-148](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L1-L148) [TTS\_infer\_pack/TTS.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/TTS_infer_pack/TTS.py)

**Implementation Selection Guide:**

| Aspect | inference\_webui.py | inference\_webui\_fast.py |
| --- | --- | --- |
| **Code organization** | Models loaded as global variables | Encapsulated in `TTS` class |
| **Inference logic** | Inline in `get_tts_wav()` [751-1001](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/751-1001) | Delegated to `tts_pipeline.run()` [198-199](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/198-199) |
| **Model loading** | Manual `torch.load()` + `load_state_dict()` [281-342](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/281-342) | `tts_pipeline.init_vits_weights()` [279](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/279) |
| **Customization** | Direct access to all model operations | Limited by `TTS` API surface |
| **Maintenance** | Requires understanding full inference flow | Higher-level abstractions |
| **Use when** | Debugging, research, custom modifications | Production deployments, standard inference |
| **Code size** | ~1350 lines | ~520 lines |

The fast implementation is recommended for most users. The standard implementation provides lower-level access for advanced use cases requiring custom inference logic.

## Application Initialization

### Startup Configuration Flow

```mermaid
flowchart TD
    EnvVars["Environment Variables"]
    WeightFile["weight.json file"]
    Version["version"]
    GPTPath["gpt_path"]
    SoVITSPath["sovits_path"]
    Port["infer_ttswebui"]
    IsHalf["is_half"]
    CNHubert["cnhubert_base_path"]
    BERT["bert_path"]
    DeviceEnv["CUDA_VISIBLE_DEVICES"]
    WeightData["weight_data dict"]
    DefaultGPT["Fallback GPT path"]
    DefaultSoVITS["Fallback SoVITS path"]
    FinalGPT["Final gpt_path"]
    FinalSoVITS["Final sovits_path"]
    DictLanguage["dict_language_v1 or v2"]
    Precision["FP16 or FP32"]
    HalfMode[".half and dtype=float16"]
    FullMode["dtype=float32"]
    BERTLoad["bert_model loading"]
    SSLLoad["ssl_model loading"]
    GPTInit["t2s_model initialized"]
    SoVITSInit["vq_model initialized"]
    GradioServer["Gradio server0.0.0.0:9872"]

    EnvVars --> Version
    EnvVars --> GPTPath
    EnvVars --> SoVITSPath
    EnvVars --> Port
    EnvVars --> IsHalf
    EnvVars --> CNHubert
    EnvVars --> BERT
    EnvVars --> DeviceEnv
    WeightFile --> WeightData
    WeightData --> DefaultGPT
    WeightData --> DefaultSoVITS
    GPTPath --> FinalGPT
    DefaultGPT --> FinalGPT
    SoVITSPath --> FinalSoVITS
    DefaultSoVITS --> FinalSoVITS
    Version --> DictLanguage
    IsHalf --> Precision
    Precision --> HalfMode
    Precision --> FullMode
    CNHubert --> BERTLoad
    BERT --> SSLLoad
    FinalGPT --> GPTInit
    FinalSoVITS --> SoVITSInit
    Port --> GradioServer
```
**Sources:** [GPT\_SoVITS/inference\_webui.py45-92](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L45-L92) [GPT\_SoVITS/inference\_webui.py163-169](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L163-L169) [GPT\_SoVITS/inference\_webui\_fast.py45-148](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L45-L148)

**Configuration Priority:**

1.  Environment variables (highest)
2.  `weight.json` persisted paths
3.  Default values from `get_weights_names()` scan

**Key Initialization Steps:**

-   `set_high_priority()` [12-22](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/12-22): Sets process priority on Windows
-   `get_weights_names()` [49](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/49): Scans `GPT_weights/` and `SoVITS_weights/` directories
-   `change_gpt_weights(gpt_path)` [376-398](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/376-398): Loads GPT checkpoint
-   `change_sovits_weights(sovits_path)` [229-368](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/229-368): Loads SoVITS model and initializes vocoders

### Model Loading on Startup

```mermaid
flowchart TD
    Start["Application Start"]
    GetWeights["get_weights_names()"]
    ScanGPT["Scan GPT_weights/"]
    ScanSoVITS["Scan SoVITS_weights/"]
    GPTList["GPT_names list"]
    SoVITSList["SoVITS_names list"]
    LoadGPT["change_gpt_weights()"]
    LoadSoVITS["change_sovits_weights()"]
    GPTModel["t2s_model loaded"]
    SoVITSModel["vq_model loaded"]
    VocInit["Initialize vocoderif V3/V4"]
    Ready["WebUI Ready"]

    Start --> GetWeights
    GetWeights --> ScanGPT
    GetWeights --> ScanSoVITS
    ScanGPT --> GPTList
    ScanSoVITS --> SoVITSList
    GPTList --> LoadGPT
    SoVITSList --> LoadSoVITS
    LoadGPT --> GPTModel
    LoadSoVITS --> SoVITSModel
    LoadSoVITS --> VocInit
    GPTModel --> Ready
    SoVITSModel --> Ready
    VocInit --> Ready
```
**Sources:** [GPT\_SoVITS/inference\_webui.py376-400](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L376-L400) [GPT\_SoVITS/inference\_webui\_fast.py125-148](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L125-L148) [config.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/config.py)

## Gradio Interface Structure

### Main Interface Layout

The Gradio interface is organized into four main sections:

**Sources:** [GPT\_SoVITS/inference\_webui.py1134-1327](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L1134-L1327) [GPT\_SoVITS/inference\_webui\_fast.py306-480](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L306-L480)

### Interface Component Details

| Component | Type | Purpose | Key Parameters |
| --- | --- | --- | --- |
| `GPT_dropdown` | Dropdown | Select GPT checkpoint | Sorted by `custom_sort_key()` |
| `SoVITS_dropdown` | Dropdown | Select SoVITS checkpoint | Auto-updates language options |
| `inp_ref` | Audio | Upload reference audio | 3-10 second range enforced |
| `prompt_text` | Textbox | Reference audio transcript | Lines: 5, validates in inference |
| `ref_text_free` | Checkbox | Enable no-prompt mode | Disabled for V3/V4 models |
| `inp_refs` | File | Multiple reference audios | Hidden for V3/V4, average fusion |
| `text` | Textbox | Target synthesis text | Lines: 26, supports newlines |
| `how_to_cut` | Dropdown | Text segmentation method | 6 options from `cut1`\-`cut5` |
| `sample_steps` | Radio | CFM sampling steps V3/V4 | V3: \[4,8,16,32,64,128\], V4: \[4,8,16,32\] |
| `if_sr_Checkbox` | Checkbox | Super-resolution 24→48kHz | V3 only, optional |

## Model Loading and Switching

### SoVITS Model Loading Process

```mermaid
flowchart TD
    Input["User selects SoVITS modelSoVITS_dropdown.change()"]
    ParsePath["Parse model pathHandle name2sovits_path"]
    GetVersion["get_sovits_version_from_path_fast()"]
    CheckHash["Check file hashagainst hash_pretrained_dict"]
    CheckHead["Read first 2 byteshead2version mapping"]
    CheckSize["File size heuristicv1<82MB, v2<700MB, v3>700MB"]
    VersionInfo["version, model_version, if_lora_v3"]
    LoRACheck["if_lora_v3?"]
    CheckBase["Check pretrained baseis_exist_s2gv3/v4"]
    LoadModel["Load Model"]
    Error["Raise FileExistsError"]
    LoadBase["Load pretrained basepath_sovits_v3/v4"]
    ApplyLoRA["Apply LoRALoraConfig + merge_and_unload()"]
    SelectArch["model_version?"]
    InitV2["SynthesizerTrn"]
    InitV3["SynthesizerTrnV3"]
    LoadWeights["load_state_dict()"]
    InitVocoder["model_version?"]
    InitBigVGAN["init_bigvgan()"]
    InitHiFiGAN["init_hifigan()"]
    InitSV["init_sv_cn()"]
    NoVocoder["Integrated vocoder"]
    UpdateUI["Update UI elementsLanguage optionsVisibility toggles"]
    SaveWeight["Save to weight.json"]

    Input --> ParsePath
    ParsePath --> GetVersion
    GetVersion --> CheckHash
    GetVersion --> CheckHead
    GetVersion --> CheckSize
    CheckHash --> VersionInfo
    CheckHead --> VersionInfo
    CheckSize --> VersionInfo
    VersionInfo --> LoRACheck
    LoRACheck --> CheckBase
    LoRACheck --> LoadModel
    CheckBase --> Error
    CheckBase --> LoadBase
    LoadBase --> ApplyLoRA
    ApplyLoRA --> LoadModel
    LoadModel --> SelectArch
    SelectArch --> InitV2
    SelectArch --> InitV3
    InitV2 --> LoadWeights
    InitV3 --> LoadWeights
    LoadWeights --> InitVocoder
    InitVocoder --> InitBigVGAN
    InitVocoder --> InitHiFiGAN
    InitVocoder --> InitSV
    InitVocoder --> NoVocoder
    InitBigVGAN --> UpdateUI
    InitHiFiGAN --> UpdateUI
    InitSV --> UpdateUI
    NoVocoder --> UpdateUI
    UpdateUI --> SaveWeight
```
**Sources:** [GPT\_SoVITS/inference\_webui.py229-368](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L229-L368) [GPT\_SoVITS/process\_ckpt.py100-139](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/process_ckpt.py#L100-L139)

Key functions:

-   **`change_sovits_weights(sovits_path)`** [inference\_webui.py229-368](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/inference_webui.py#L229-L368): Main orchestrator
-   **`get_sovits_version_from_path_fast()`** [process\_ckpt.py100-126](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/process_ckpt.py#L100-L126): Determines version via hash/header/size
-   **`load_sovits_new()`** [process\_ckpt.py129-138](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/process_ckpt.py#L129-L138): Handles custom header format

### Version Detection Strategy

| Method | Check | Version Result |
| --- | --- | --- |
| Hash lookup | First 8KB MD5 hash | Exact pretrained model identification |
| Header bytes | First 2 bytes | `b"03"`→v3 LoRA, `b"04"`→v4 LoRA, `b"05"`→v2Pro |
| File size | Total bytes | <82MB→v1, <700MB→v2, >700MB→v3 |

**Sources:** [GPT\_SoVITS/process\_ckpt.py72-126](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/process_ckpt.py#L72-L126)

### GPT Model Loading

```mermaid
flowchart TD
    Select["User selects GPT modelGPT_dropdown.change()"]
    ParseGPT["Parse pathname2gpt_path"]
    LoadCkpt["torch.load(gpt_path)"]
    ExtractConfig["config = dict_s1['config']"]
    ExtractWeights["weight = dict_s1['weight']"]
    MaxSec["max_sec = config['data']['max_sec']"]
    InitModel["Text2SemanticLightningModule"]
    LoadState["t2s_model.load_state_dict()"]
    SetEval["t2s_model.eval()"]
    ToDevice["Move to deviceApply half precision"]
    SaveJSON["Update weight.json"]

    Select --> ParseGPT
    ParseGPT --> LoadCkpt
    LoadCkpt --> ExtractConfig
    LoadCkpt --> ExtractWeights
    ExtractConfig --> MaxSec
    ExtractConfig --> InitModel
    InitModel --> LoadState
    ExtractWeights --> LoadState
    LoadState --> SetEval
    SetEval --> ToDevice
    ToDevice --> SaveJSON
```
**Sources:** [GPT\_SoVITS/inference\_webui.py376-398](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L376-L398) [GPT\_SoVITS/inference\_webui\_fast.py300-304](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L300-L304)

The GPT model uses a checkpoint dictionary with:

-   `config`: Training configuration including `max_sec` duration limit
-   `weight`: Model state dictionary

## Inference Process

### End-to-End TTS Generation Flow

```mermaid
flowchart TD
    Start["inference_button.click"]
    Validate["Validate inputs"]
    WarnRef["gr.Warning: Upload reference"]
    WarnText["gr.Warning: Enter text"]
    Process["Process Inputs"]
    CheckRefFree["ref_text_free?"]
    LoadRef["Load reference audiolibrosa.load(16kHz)"]
    SkipRef["Skip reference processing"]
    ValidateLen["3s < duration < 10s?"]
    Error["gr.Warning: Invalid duration"]
    ExtractSSL["Extract SSL featuresssl_model.model()"]
    ExtractVQ["VQ encodevq_model.extract_latent()"]
    PromptSem["prompt_semantic codes"]
    CutText["Text Segmentation"]
    CutMethod["how_to_cut?"]
    NoCut["No segmentation"]
    Cut1["cut1(): 4 sentences"]
    Cut2["cut2(): 50 chars"]
    Cut3["cut3(): Chinese period"]
    Cut4["cut4(): English period"]
    Cut5["cut5(): All punctuation"]
    IterateSegments["For each segment"]
    ProcessText["get_phones_and_bert()"]
    LangSeg["LangSegmenter.getTexts()"]
    CleanText["clean_text_inf()"]
    GetBERT["get_bert_inf()Chinese only"]
    T2SInfer["t2s_model.infer_panel()"]
    SemTokens["Semantic tokens"]
    CheckCache["if_freezeand cached?"]
    UseCached["Use cached semantic"]
    GenerateNew["Generate new semantic"]
    DecodeStage["model_version?"]
    DecodeV2["vq_model.decode()Direct synthesis"]
    DecodeV3V4["CFM inference loop"]
    CheckSV["v2Pro/Plus?"]
    WithSV["With sv_emb parameter"]
    WithoutSV["Without sv_emb"]
    Audio["Audio segment"]
    EncPrepare["vq_model.decode_encp()Prepare features"]
    RefMel["Compute reference mel"]
    CFMLoop["Chunked CFM inferencevq_model.cfm.inference()"]
    VocoderChoice["Vocoder?"]
    BigVGAN["bigvgan_model()"]
    HiFiGAN["hifigan_model()"]
    Normalize["Prevent clipping/ max_audio if >1"]
    AppendAudio["Append to audio_opt"]
    AppendPause["Append zero_wav_torch"]
    MoreSegments["More segments?"]
    Concat["torch.cat(audio_opt)"]
    CheckSR["if_sr and v3?"]
    SuperRes["audio_sr()24kHz → 48kHz"]
    ToNumpy["to numpy"]
    Yield["yield (sr, audio_int16)"]

    Start --> Validate
    Validate --> WarnRef
    Validate --> WarnText
    Validate --> Process
    Process --> CheckRefFree
    CheckRefFree --> LoadRef
    CheckRefFree --> SkipRef
    LoadRef --> ValidateLen
    ValidateLen --> Error
    ValidateLen --> ExtractSSL
    ExtractSSL --> ExtractVQ
    ExtractVQ --> PromptSem
    PromptSem --> CutText
    SkipRef --> CutText
    CutText --> CutMethod
    CutMethod --> NoCut
    CutMethod --> Cut1
    CutMethod --> Cut2
    CutMethod --> Cut3
    CutMethod --> Cut4
    CutMethod --> Cut5
    NoCut --> IterateSegments
    Cut1 --> IterateSegments
    Cut2 --> IterateSegments
    Cut3 --> IterateSegments
    Cut4 --> IterateSegments
    Cut5 --> IterateSegments
    IterateSegments --> ProcessText
    ProcessText --> LangSeg
    LangSeg --> CleanText
    CleanText --> GetBERT
    GetBERT --> T2SInfer
    T2SInfer --> SemTokens
    SemTokens --> CheckCache
    CheckCache --> UseCached
    CheckCache --> GenerateNew
    UseCached --> DecodeStage
    GenerateNew --> DecodeStage
    DecodeStage --> DecodeV2
    DecodeStage --> DecodeV3V4
    DecodeV2 --> CheckSV
    CheckSV --> WithSV
    CheckSV --> WithoutSV
    WithSV --> Audio
    WithoutSV --> Audio
    DecodeV3V4 --> EncPrepare
    EncPrepare --> RefMel
    RefMel --> CFMLoop
    CFMLoop --> VocoderChoice
    VocoderChoice --> BigVGAN
    VocoderChoice --> HiFiGAN
    BigVGAN --> Audio
    HiFiGAN --> Audio
    Audio --> Normalize
    Normalize --> AppendAudio
    AppendAudio --> AppendPause
    AppendPause --> MoreSegments
    MoreSegments --> IterateSegments
    MoreSegments --> Concat
    Concat --> CheckSR
    CheckSR --> SuperRes
    CheckSR --> ToNumpy
    SuperRes --> ToNumpy
    ToNumpy --> Yield
```
**Sources:** [GPT\_SoVITS/inference\_webui.py751-1001](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L751-L1001) [GPT\_SoVITS/inference\_webui\_fast.py150-202](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L150-L202)

### Text Segmentation Methods

The `how_to_cut` dropdown controls how long input text is split into manageable segments for synthesis:

| UI Label | Function | Implementation Logic |
| --- | --- | --- |
| 不切 | No segmentation | Text processed as single segment |
| 凑四句一切 | `cut1()` [1023-1035](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1023-1035) | `split()` on punctuation → group 4 segments → `merge_short_text_in_array()` |
| 凑50字一切 | `cut2()` [1038-1060](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1038-1060) | Accumulate chars until >50 → merge last if <50 |
| 按中文句号。切 | `cut3()` [1063-1067](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1063-1067) | `inp.strip("。").split("。")` |
| 按英文句号.切 | `cut4()` [1070-1074](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1070-1074) | `re.split(r"(?<!\d)\.(?!\d)")` (excludes decimals) |
| 按标点符号切 | `cut5()` [1078-1099](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1078-1099) | Split on any punctuation, preserve decimal points |

**Filtering:** All methods remove punctuation-only segments via `set(item).issubset(punctuation)` [1034, 1059, 1066, 1073, 1098](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1034, 1059, 1066, 1073, 1098)

**Processing flow:**

1.  User text passes through selected cut function
2.  Results split on `\n` → `texts.split("\n")` [844](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/844)
3.  Empty segments filtered by `process_text()` [1110-1119](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1110-1119)
4.  Short segments merged by `merge_short_text_in_array(texts, 5)` [846](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/846)

**Sources:** [GPT\_SoVITS/inference\_webui.py831-846](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L831-L846) [GPT\_SoVITS/inference\_webui.py1004-1119](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L1004-L1119) [TTS\_infer\_pack/text\_segmentation\_method.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/TTS_infer_pack/text_segmentation_method.py)

### Language Processing Pipeline

```mermaid
flowchart TD
    InputText["User text + language mode"]
    LangMode["Language mode"]
    AllZH["LangSegmenter.getTexts(text, 'zh')Detect mixed languages"]
    AllYue["Force zh → yue conversion"]
    AllJA["LangSegmenter.getTexts(text, 'ja')"]
    AllKO["LangSegmenter.getTexts(text, 'ko')"]
    EnOnly["Single English segment"]
    Auto["Auto-detect all languages"]
    Mixed["Mixed with EnglishMerge consecutive segments"]
    Segments["Language segmentstextlist + langlist"]
    ProcessEach["For each segment"]
    CleanStep["clean_text_inf(text, lang, version)G2P + phoneme IDs"]
    BERTCheck["lang == 'zh'?"]
    ExtractBERT["get_bert_feature()1024-dim embeddings"]
    ZeroBERT["torch.zeros((1024, len(phones)))No BERT for non-Chinese"]
    Concat["torch.cat(bert_list, dim=1)phones = sum(phones_list)"]
    MinLength["len(phones) >= 6?"]
    Retry["Prepend '.' and retryfinal=True prevents loop"]
    Return["Return phones, bert, norm_text"]

    InputText --> LangMode
    LangMode --> AllZH
    LangMode --> AllYue
    LangMode --> AllJA
    LangMode --> AllKO
    LangMode --> EnOnly
    LangMode --> Auto
    LangMode --> Mixed
    AllZH --> Segments
    AllYue --> Segments
    AllJA --> Segments
    AllKO --> Segments
    EnOnly --> Segments
    Auto --> Segments
    Mixed --> Segments
    Segments --> ProcessEach
    ProcessEach --> CleanStep
    CleanStep --> BERTCheck
    BERTCheck --> ExtractBERT
    BERTCheck --> ZeroBERT
    ExtractBERT --> Concat
    ZeroBERT --> Concat
    Concat --> MinLength
    MinLength --> Retry
    MinLength --> Return
    Retry --> Return
```
**Sources:** [GPT\_SoVITS/inference\_webui.py601-667](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L601-L667) [text/LangSegmenter.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/text/LangSegmenter.py)

Key observation: BERT features are **only extracted for Chinese text** (`lang == "zh"`). All other languages receive zero-filled tensors.

## Parameter Tuning Guide

### GPT Sampling Parameters

These parameters control the GPT model's semantic token generation in `t2s_model.model.infer_panel()` [878-888](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/878-888):

| Parameter | Range | Default | Purpose | Tuning Advice |
| --- | --- | --- | --- | --- |
| `top_k` | 1-100 | 15-20 | Limits token sampling pool | Lower = more deterministic, higher = more variety |
| `top_p` | 0.0-1.0 | 0.6-1.0 | Nucleus sampling cutoff | Lower = safer tokens, higher = riskier |
| `temperature` | 0.0-1.0 | 0.6-1.0 | Sampling distribution sharpness | Lower = stable, higher = creative but unstable |
| `repetition_penalty` | 0.0-2.0 | 1.35 | Penalizes repeated tokens | Only in fast mode; increase if stuttering |

**No-reference mode warning:** When `ref_text_free=True`, avoid very low values (top\_k<5, top\_p<0.4, temperature<0.4) as GPT lacks guidance from prompt context [1271](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1271)

### Synthesis Control Parameters

| Parameter | Range | Default | Purpose | Notes |
| --- | --- | --- | --- | --- |
| `speed` | 0.6-1.65 | 1.0 | Playback speed multiplier | Applied via audio resampling [917, 921](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/917, 921) |
| `pause_second` | 0.1-0.5 | 0.3 | Inter-segment silence duration | Creates `zero_wav_torch` buffer [802-810](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/802-810) |
| `sample_steps` | v3: \[4,8,16,32,64,128\]
v4: \[4,8,16,32\] | v3: 32
v4: 8 | CFM sampling iterations | Higher = better quality but slower [958-960](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/958-960) |
| `if_sr` | Boolean | False | Super-resolution 24→48kHz | v3 only; helps with muffled output [993-998](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/993-998) |
| `if_freeze` | Boolean | False | Cache semantic tokens | Enables experimenting with synthesis params without re-running GPT [874-890](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/874-890) |

**Sources:** [GPT\_SoVITS/inference\_webui.py751-1001](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L751-L1001) [GPT\_SoVITS/inference\_webui.py1250-1280](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L1250-L1280) [GPT\_SoVITS/inference\_webui\_fast.py372-396](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L372-L396)

### V3/V4 CFM Inference Flow

Models v3 and v4 use Conditional Flow Matching with external vocoders instead of integrated synthesis:

```mermaid
flowchart TD
    Start["Per-segment inferencein get_tts_wav loop"]
    GetSpec["get_spepc(ref_wav_path)Returns refer_spec"]
    EncPrompt["vq_model.decode_encp()prompt_semantic + phoneme_ids0→ fea_ref, ge"]
    LoadRefAudio["torchaudio.load(ref_wav_path)"]
    ResampleCheck["sr == tgt_sr?"]
    ResampleAudio["resample(ref_audio, sr, tgt_sr)tgt_sr: v3=24kHz, v4=32kHz"]
    SkipResample["SkipResample"]
    ComputeMel["mel2 = mel_fn(ref_audio)or mel_fn_v4(ref_audio)"]
    NormMel["mel2 = norm_spec(mel2)to [-1, 1] range"]
    AlignTime["T_min = min(mel2.shape[2], fea_ref.shape[2])Trim both to T_min"]
    CheckLength["T_min > Tref?"]
    TrimToRef["Keep last Tref framesv3: Tref=468, v4: Tref=500"]
    KeepAll["Keep all T_min frames"]
    CalcChunk["chunk_len = Tchunk - T_minv3: Tchunk=934, v4: Tchunk=1000"]
    EncTarget["vq_model.decode_encp()pred_semantic + phoneme_ids1→ fea_todo, ge"]
    InitLoop["idx = 0cfm_resss = []"]
    ExtractChunk["fea_todo_chunk =fea_todo[:,:,idx:idx+chunk_len]"]
    CheckEmpty["chunk empty?"]
    ConcatAll["cfm_res = torch.cat(cfm_resss, 2)"]
    ConcatFeats["fea = torch.cat([fea_ref, fea_todo_chunk], 2)"]
    CFMInfer["cfm_res = vq_model.cfm.inference(fea, lengths, mel2, sample_steps,inference_cfg_rate=0)"]
    RemoveRef["cfm_res = cfm_res[:,:,mel2.shape[2]:]Discard reference portion"]
    UpdateContext["mel2 = cfm_res[:,:,-T_min:]fea_ref = fea_todo_chunk[:,:,-T_min:]Slide context window"]
    AppendResult["cfm_resss.append(cfm_res)"]
    IncrementIdx["idx += chunk_len"]
    DenormSpec["cfm_res = denorm_spec(cfm_res)Restore original range"]
    InitVocoder["Vocoder initialized?"]
    InitBigVGAN["init_bigvgan()"]
    InitHiFiGAN["init_hifigan()"]
    SelectVocoder["model_version"]
    UseBigVGAN["wav_gen = bigvgan_model(cfm_res)"]
    UseHiFiGAN["wav_gen = hifigan_model(cfm_res)"]
    ExtractWav["audio = wav_gen[0][0]"]

    Start --> GetSpec
    GetSpec --> EncPrompt
    EncPrompt --> LoadRefAudio
    LoadRefAudio --> ResampleCheck
    ResampleCheck --> ResampleAudio
    ResampleCheck --> SkipResample
    ResampleAudio --> ComputeMel
    SkipResample --> ComputeMel
    ComputeMel --> NormMel
    NormMel --> AlignTime
    AlignTime --> CheckLength
    CheckLength --> TrimToRef
    CheckLength --> KeepAll
    TrimToRef --> CalcChunk
    KeepAll --> CalcChunk
    CalcChunk --> EncTarget
    EncTarget --> InitLoop
    InitLoop --> ExtractChunk
    ExtractChunk --> CheckEmpty
    CheckEmpty --> ConcatAll
    CheckEmpty --> ConcatFeats
    ConcatFeats --> CFMInfer
    CFMInfer --> RemoveRef
    RemoveRef --> UpdateContext
    UpdateContext --> AppendResult
    AppendResult --> IncrementIdx
    IncrementIdx --> ExtractChunk
    ConcatAll --> DenormSpec
    DenormSpec --> InitVocoder
    InitVocoder --> InitBigVGAN
    InitVocoder --> InitHiFiGAN
    InitVocoder --> SelectVocoder
    InitBigVGAN --> SelectVocoder
    InitHiFiGAN --> SelectVocoder
    SelectVocoder --> UseBigVGAN
    SelectVocoder --> UseHiFiGAN
    UseBigVGAN --> ExtractWav
    UseHiFiGAN --> ExtractWav
```
**Sources:** [GPT\_SoVITS/inference\_webui.py923-976](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L923-L976)

**Key Constants:**

| Version | Tref (reference frames) | Tchunk (total chunk) | chunk\_len | Sample rate | Mel function |
| --- | --- | --- | --- | --- | --- |
| v3 | 468 | 934 | 466 | 24kHz | `mel_fn()` [684-696](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/684-696) |
| v4 | 500 | 1000 | 500 | 32kHz | `mel_fn_v4()` [697-709](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/697-709) |

**Chunking Strategy:**

-   **fea\_ref**: Context from previous chunk (last T\_min frames)
-   **fea\_todo\_chunk**: New content to synthesize (chunk\_len frames)
-   **mel2**: Mel-spectrogram context for conditioning
-   Sliding window maintains coherence across long sequences

**CFM Parameters:**

-   `sample_steps` [958](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/958): Number of ODE integration steps (v3: 4-128, v4: 4-32)
-   `inference_cfg_rate=0` [959](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/959): Classifier-free guidance disabled

## Parameter Persistence and Caching

### Weight Persistence

```mermaid
flowchart TD
    WeightJSON["weight.json"]
    Structure["{  'GPT': {'v1': path, 'v2': path, ...},  'SoVITS': {'v1': path, 'v2': path, ...}}"]
    OnChange["Model dropdown changeTriggered by user"]
    LoadModel["Load new model weights"]
    UpdateJSON["Update weight.jsonwith new path"]
    NextLaunch["Next launch readslast-used paths"]

    WeightJSON --> Structure
    Structure --> OnChange
    OnChange --> LoadModel
    LoadModel --> UpdateJSON
    UpdateJSON --> NextLaunch
```
**Sources:** [GPT\_SoVITS/inference\_webui.py57-71](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L57-L71) [GPT\_SoVITS/inference\_webui.py362-367](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L362-L367)

The `weight.json` file stores the most recently used model paths per version, allowing the WebUI to restore the previous session's model selection on restart.

### Inference Result Caching

The `if_freeze` checkbox enables caching of GPT-generated semantic tokens:

```
cache = {}  # Global cache dictionary # In get_tts_wav():if i_text in cache and if_freeze == True:    pred_semantic = cache[i_text]  # Use cached resultelse:    # Generate new semantic tokens    pred_semantic, idx = t2s_model.model.infer_panel(...)    cache[i_text] = pred_semantic  # Store for future use
```
**Sources:** [GPT\_SoVITS/inference\_webui.py748-890](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L748-L890)

This allows users to adjust only SoVITS parameters (speed, vocoder, etc.) without re-running expensive GPT inference, useful for parameter experimentation.

## UI State Management

### Dynamic UI Updates

The SoVITS model change triggers multiple UI updates:

```mermaid
flowchart TD
    ChangeModel["change_sovits_weights()"]
    DetectVersion["Detect version/model_version/if_lora_v3"]
    UpdateDict["dict_language = dict_language_v1 or v2"]
    UpdateDropdowns["Update language dropdownsprompt_language.choicestext_language.choices"]
    CheckV3V4["model_version in v3v4set?"]
    ShowSteps["sample_steps.visible = Truesample_steps.value = 32(v3) or 8(v4)"]
    HideRefs["inp_refs.visible = False"]
    DisableRefFree["ref_text_free.interactive = False"]
    ShowSR["if_sr_Checkbox.visible = True (v3 only)"]
    HideSteps["sample_steps.visible = False"]
    ShowRefs["inp_refs.visible = True"]
    EnableRefFree["ref_text_free.interactive = True"]
    HideSR["if_sr_Checkbox.visible = False"]
    YieldUpdate["yield Gradio update dicts"]

    ChangeModel --> DetectVersion
    DetectVersion --> UpdateDict
    UpdateDict --> UpdateDropdowns
    UpdateDropdowns --> CheckV3V4
    CheckV3V4 --> ShowSteps
    CheckV3V4 --> HideRefs
    CheckV3V4 --> DisableRefFree
    CheckV3V4 --> ShowSR
    CheckV3V4 --> HideSteps
    CheckV3V4 --> ShowRefs
    CheckV3V4 --> EnableRefFree
    CheckV3V4 --> HideSR
    ShowSteps --> YieldUpdate
    HideSteps --> YieldUpdate
```
**Sources:** [GPT\_SoVITS/inference\_webui.py256-279](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L256-L279) [GPT\_SoVITS/inference\_webui\_fast.py260-276](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L260-L276)

This ensures UI controls match model capabilities:

-   V3/V4 require `sample_steps` configuration
-   V3/V4 don't support multiple references (`inp_refs`)
-   V3/V4 don't support reference-free mode
-   V3 supports super-resolution

## Vocoder Management

Different model versions require different vocoders and auxiliary models:

### Model Version Requirements

| Model Version | Vocoder Type | Initialization Function | Model Path | Output Sample Rate |
| --- | --- | --- | --- | --- |
| v1 | Integrated | None | N/A (in SynthesizerTrn) | 32kHz |
| v2 | Integrated | None | N/A (in SynthesizerTrn) | 32kHz |
| v2Pro | Integrated + SV | `init_sv_cn()` [491-495](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/491-495) | `pretrained_eres2netv2w24s4ep4.ckpt` | 32kHz |
| v2ProPlus | Integrated + SV | `init_sv_cn()` [491-495](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/491-495) | `pretrained_eres2netv2w24s4ep4.ckpt` | 32kHz |
| v3 | BigVGAN v2 | `init_bigvgan()` [440-456](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/440-456) | `models--nvidia--bigvgan_v2_24khz_100band_256x` | 24kHz |
| v4 | HiFi-GAN v4 | `init_hifigan()` [459-485](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/459-485) | `gsv-v4-pretrained/vocoder.pth` | 48kHz |

**Sources:** [GPT\_SoVITS/inference\_webui.py440-504](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L440-L504)

### Lazy Initialization Strategy

```mermaid
flowchart TD
    StartInfer["Inference startsget_tts_wav called"]
    CheckVersion["model_version"]
    NoVocInit["Skip vocoder initIntegrated in vq_model.decode"]
    CheckSV["sv_cn_modelis None?"]
    CheckBigV["bigvgan_modelis None?"]
    CheckHiFi["hifigan_modelis None?"]
    CallInitSV["init_sv_cn()Line 900"]
    UseSV["Use existing sv_cn_model"]
    LoadSV["SV(device, is_half)Load eres2netv2"]
    CleanSV["clean_bigvgan_model()clean_hifigan_model()"]
    SVReady["SVReady"]
    CallInitBigV["init_bigvgan()Line 969"]
    UseBigV["Use existing bigvgan_model"]
    LoadBigV["BigVGAN.from_pretrained()use_cuda_kernel=False"]
    RemoveWNBigV["bigvgan_model.remove_weight_norm()"]
    CleanBigV["clean_hifigan_model()clean_sv_cn_model()"]
    BigVReady["BigVReady"]
    CallInitHiFi["init_hifigan()Line 972"]
    UseHiFi["Use existing hifigan_model"]
    LoadHiFi["Generator(initial_channel=100,...)torch.load(vocoder.pth)"]
    RemoveWNHiFi["hifigan_model.remove_weight_norm()"]
    CleanHiFi["clean_bigvgan_model()clean_sv_cn_model()"]
    HiFiReady["HiFiReady"]
    DirectDecode["vq_model.decode()"]
    SVDecode["vq_model.decode(sv_emb=...)"]
    BigVGANCall["bigvgan_model(cfm_res)"]
    HiFiGANCall["hifigan_model(cfm_res)"]

    StartInfer --> CheckVersion
    CheckVersion --> NoVocInit
    CheckVersion --> CheckSV
    CheckVersion --> CheckBigV
    CheckVersion --> CheckHiFi
    CheckSV --> CallInitSV
    CheckSV --> UseSV
    CallInitSV --> LoadSV
    LoadSV --> CleanSV
    CleanSV --> SVReady
    CheckBigV --> CallInitBigV
    CheckBigV --> UseBigV
    CallInitBigV --> LoadBigV
    LoadBigV --> RemoveWNBigV
    RemoveWNBigV --> CleanBigV
    CleanBigV --> BigVReady
    CheckHiFi --> CallInitHiFi
    CheckHiFi --> UseHiFi
    CallInitHiFi --> LoadHiFi
    LoadHiFi --> RemoveWNHiFi
    RemoveWNHiFi --> CleanHiFi
    CleanHiFi --> HiFiReady
    NoVocInit --> DirectDecode
    UseSV --> SVDecode
    SVReady --> SVDecode
    UseBigV --> BigVGANCall
    BigVReady --> BigVGANCall
    UseHiFi --> HiFiGANCall
    HiFiReady --> HiFiGANCall
```
**Sources:** [GPT\_SoVITS/inference\_webui.py895-976](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L895-L976)

### Memory Management Functions

Vocoder cleanup functions ensure only one vocoder occupies GPU memory:

```
def clean_bigvgan_model():  # Lines 418-426    global bigvgan_model    if bigvgan_model:        bigvgan_model = bigvgan_model.cpu()        bigvgan_model = None        torch.cuda.empty_cache() def clean_hifigan_model():  # Lines 407-415    # Similar pattern def clean_sv_cn_model():  # Lines 429-437    # Similar pattern, moves embedding_model to CPU
```
**Cleanup Trigger Points:**

-   `init_bigvgan()` calls `clean_hifigan_model()` + `clean_sv_cn_model()` [451-452](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/451-452)
-   `init_hifigan()` calls `clean_bigvgan_model()` + `clean_sv_cn_model()` [480-481](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/480-481)
-   `init_sv_cn()` calls `clean_bigvgan_model()` + `clean_hifigan_model()` [494-495](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/494-495)

This mutual exclusion prevents running multiple vocoders simultaneously.

## Implementation Comparison

### Feature Matrix

| Feature | inference\_webui.py | inference\_webui\_fast.py |
| --- | --- | --- |
| **Model loading** | Manual `torch.load()` [381](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/381) | `tts_pipeline.init_vits_weights()` [279](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/279) |
| **Version detection** | `get_sovits_version_from_path_fast()` [233](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/233) | Same [237](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/237) |
| **BERT extraction** | `get_bert_feature()` [171-184](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/171-184) | Inside `TTS.run()` |
| **SSL extraction** | `ssl_model.model()` [823](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/823) | Inside `TTS.run()` |
| **Text segmentation** | `cut1()`\-`cut5()` [1023-1099](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1023-1099) | `get_method(cut_method)` [509](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/509) |
| **GPT inference** | `t2s_model.model.infer_panel()` [878](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/878) | Inside `TTS.run()` |
| **v1/v2 decode** | `vq_model.decode()` [916-922](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/916-922) | Inside `TTS.run()` |
| **v3/v4 CFM** | Inline loop [952-976](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/952-976) | Inside `TTS.run()` |
| **Caching** | Manual `cache[i_text]` dict [748, 874-890](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/748, 874-890) | Not supported |
| **Streaming** | Single yield [1001](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/1001) | Generator per segment [198-199](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/198-199) |
| **Parallel inference** | Not supported | `parallel_infer` parameter [419](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/419) |
| **Seed control** | Not supported | `seed` and `keep_random` [428-429](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/428-429) |
| **Repetition penalty** | Not supported | GPT parameter [394](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/394) |
| **Lines of code** | ~1350 | ~520 |

**Sources:** [GPT\_SoVITS/inference\_webui.py1-1350](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L1-L1350) [GPT\_SoVITS/inference\_webui\_fast.py1-524](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L1-L524) [TTS\_infer\_pack/TTS.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/TTS_infer_pack/TTS.py)

### When to Use Each Implementation

**Use `inference_webui.py` when:**

-   Debugging inference issues at a low level
-   Modifying inference logic (custom sampling strategies)
-   Understanding the complete flow for research purposes
-   Needing the `if_freeze` caching feature for parameter experiments

**Use `inference_webui_fast.py` when:**

-   Standard inference workflows
-   Production deployments requiring cleaner code
-   Leveraging newer features (parallel inference, seed control, repetition penalty)
-   Maintaining the codebase with fewer lines to manage

The fast version delegates to `TTS` class [TTS\_infer\_pack/TTS.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/TTS_infer_pack/TTS.py) which uses configuration from [GPT\_SoVITS/configs/tts\_infer.yaml](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/configs/tts_infer.yaml)

## Launch Configuration

### Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `version` | `"v2"` | Default model version to load |
| `gpt_path` | From weight.json | GPT checkpoint path |
| `sovits_path` | From weight.json | SoVITS checkpoint path |
| `cnhubert_base_path` | `"GPT_SoVITS/pretrained_models/chinese-hubert-base"` | SSL model location |
| `bert_path` | `"GPT_SoVITS/pretrained_models/chinese-roberta-wwm-ext-large"` | BERT model location |
| `infer_ttswebui` | `9872` | Port number |
| `is_share` | `"False"` | Gradio share link |
| `is_half` | `"True"` | FP16 precision |
| `_CUDA_VISIBLE_DEVICES` | \- | GPU device selection |
| `language` | `"Auto"` | UI language |

**Sources:** [GPT\_SoVITS/inference\_webui.py45-90](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L45-L90) [GPT\_SoVITS/inference\_webui\_fast.py45-68](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui_fast.py#L45-L68)

### Command Line Launch

```
# Standard inference UIpython GPT_SoVITS/inference_webui.py # Fast inference UIpython GPT_SoVITS/inference_webui_fast.py # With environment variablesversion=v3 gpt_path=/path/to/gpt.ckpt sovits_path=/path/to/sovits.pth python GPT_SoVITS/inference_webui.py # With language settingpython GPT_SoVITS/inference_webui.py zh_CN
```
The last command-line argument overrides the `language` environment variable for UI localization.

**Sources:** [GPT\_SoVITS/inference\_webui.py129-131](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L129-L131) [tools/i18n/i18n.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/tools/i18n/i18n.py)

## Special Features

### Process Priority Adjustment (Windows)

```
def set_high_priority():    """Set current Python process to HIGH_PRIORITY_CLASS"""    if os.name != "nt":        return  # Windows only    p = psutil.Process(os.getpid())    try:        p.nice(psutil.HIGH_PRIORITY_CLASS)        print("Process priority set to High")    except psutil.AccessDenied:        print("Insufficient permission (run as administrator)")
```
**Sources:** [GPT\_SoVITS/inference\_webui.py12-22](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L12-L22)

Attempts to elevate process priority on Windows for better real-time performance, called immediately at module import.

### Language Support Matrix

| Version | Supported Languages |
| --- | --- |
| V1 | Chinese, English, Japanese, Chinese-English mix, Japanese-English mix, Auto |
| V2+ | V1 languages + Cantonese, Korean, Cantonese-English mix, Korean-English mix, Auto-Cantonese |

**Sources:** [GPT\_SoVITS/inference\_webui.py140-161](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L140-L161)

The language dropdown is dynamically updated when switching between V1 and V2+ models via `change_sovits_weights()`.

### Super-Resolution (V3 Only)

```
def audio_sr(audio, sr):    global sr_model    if sr_model == None:        from tools.audio_sr import AP_BWE        try:            sr_model = AP_BWE(device, DictToAttrRecursive)        except FileNotFoundError:            gr.Warning("Super-resolution model not downloaded")            return audio.cpu().detach().numpy(), sr    return sr_model(audio, sr)
```
**Sources:** [GPT\_SoVITS/inference\_webui.py733-743](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/inference_webui.py#L733-L743)

V3 models output 24kHz audio. The optional super-resolution upsamples to 48kHz using the Audio Perceptual Bandwidth Extension (AP\_BWE) model from [tools/audio\_sr.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/tools/audio_sr.py)

## Error Handling

Common validation checks:

| Condition | Error Message | Implementation |
| --- | --- | --- |
| Missing reference audio | "请上传参考音频" | [inference\_webui.py770-773](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/inference_webui.py#L770-L773) |
| Missing synthesis text | "请填入推理文本" | [inference\_webui.py774-777](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/inference_webui.py#L774-L777) |
| Reference audio not 3-10s | "参考音频在3~10秒范围外，请更换！" | [inference\_webui.py814-816](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/inference_webui.py#L814-L816) |
| V3 with ref\_text\_free | "V3不支持无参考文本模式" | [inference\_webui\_fast.py201](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/inference_webui_fast.py#L201-L201) |
| LoRA without base model | "底模缺失，无法加载相应 LoRA 权重" | [inference\_webui.py238-240](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/inference_webui.py#L238-L240) |

All errors use `gr.Warning()` for non-blocking user notifications in the Gradio interface.
