# Core Models (核心模型)

相关源文件

-   [.gitignore](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/.gitignore)
-   [GPT\_SoVITS/AR/models/t2s\_model.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py)
-   [GPT\_SoVITS/AR/models/utils.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/utils.py)
-   [GPT\_SoVITS/TTS\_infer\_pack/TTS.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TTS.py)
-   [GPT\_SoVITS/configs/tts\_infer.yaml](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/configs/tts_infer.yaml)
-   [GPT\_SoVITS/module/data\_utils.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/data_utils.py)
-   [GPT\_SoVITS/module/mel\_processing.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/mel_processing.py)
-   [GPT\_SoVITS/module/models.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py)
-   [GPT\_SoVITS/onnx\_export.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/onnx_export.py)
-   [api\_v2.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api_v2.py)

本页面记录了构成 GPT-SoVITS 基础的神经网络架构，包括 Text2Semantic (文本转语义) 模型 (GPT) 和 Synthesizer (合成器) 模型 (SoVITS)。有关完整训练流水线的信息，请参阅 [Training Pipeline (训练流水线)](zh-2.3-training-pipeline)。有关推理编排的详细信息，请参阅 [Inference Pipeline (推理流水线)](zh-2.4-inference-pipeline)。

## Architecture Overview (架构概览)

GPT-SoVITS 采用了两阶段神经架构，包括 Autoregressive (自回归) 文本转语义转换，随后是语义转音频合成。系统支持具有不同功能和架构改进的多个模型版本。

### Core Model Components (核心模型组件)

```mermaid
flowchart TD
    T2S["Text2SemanticDecoderAR/models/t2s_model.py"]
    BERT["BERT Embeddingschinese-roberta-wwm-ext-large"]
    Phoneme["Phoneme EmbeddingsTokenEmbedding"]
    SynthTrn["SynthesizerTrnmodule/models.py:796-1011"]
    TextEnc["TextEncodermodule/models.py:154-251"]
    PostEnc["PosteriorEncodermodule/models.py:298-337"]
    Generator["Generatormodule/models.py:407-479"]
    Flow["ResidualCouplingBlockmodule/models.py:253-295"]
    CFM["CFM (v3/v4)module/models.py:1013-1165"]
    DiT["DiT Transformerf5_tts.model.DiT"]
    BigVGAN["BigVGAN Vocoder"]
    MRTE["MRTE Modulemodule/mrte_model.py"]
    SSL["CNHubertfeature_extractor/cnhubert.py"]
    VQ["ResidualVectorQuantizermodule/quantize.py"]
    RefEnc["ReferenceEncodermodule/models.py:616-673"]

    T2S --> SynthTrn
    BERT --> T2S
    Phoneme --> T2S
    TextEnc --> SynthTrn
    PostEnc --> SynthTrn
    Generator --> SynthTrn
    Flow --> SynthTrn
    CFM --> SynthTrn
    DiT --> CFM
    SSL --> TextEnc
    VQ --> TextEnc
    RefEnc --> SynthTrn
    MRTE --> TextEnc
```
**来源：** [GPT\_SoVITS/module/models.py796-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L796-L1011) [GPT\_SoVITS/AR/models/t2s\_model.py260-582](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py#L260-L582)

## Text2Semantic Models (文本转语义模型)

Text2Semantic 组件使用 GPT 风格的自回归 Transformer (Transformer) 将音素序列和 BERT (BERT) 特征转换为语义 Token。

### Text2SemanticDecoder Architecture (Text2SemanticDecoder 架构)

```mermaid
flowchart TD
    Phones["Phoneme IDstorch.LongTensor"]
    BertFeat["BERT Features1024-dim"]
    PromptSem["Prompt Semanticcodes"]
    PhoneEmb["ar_text_embeddingTokenEmbedding"]
    BertProj["bert_projnn.Linear(1024, embedding_dim)"]
    AudioEmb["ar_audio_embeddingTokenEmbedding"]
    PosEmb["ar_text_positionSinePositionalEmbedding"]
    TransEnc["TransformerEncoderh: 12 layers default"]
    AttnMask["Causal Attention Maskxy_attn_mask"]
    PredLayer["ar_predict_layernn.Linear(model_dim, vocab_size)"]
    Sampling["topk_samplingtemperature, top_k, top_p"]

    Phones --> PhoneEmb
    BertFeat --> BertProj
    PromptSem --> AudioEmb
    PhoneEmb --> PosEmb
    BertProj --> PosEmb
    AudioEmb --> PosEmb
    PosEmb --> TransEnc
    AttnMask --> TransEnc
    TransEnc --> PredLayer
    PredLayer --> Sampling
```
**来源：** [GPT\_SoVITS/AR/models/t2s\_model.py260-582](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py#L260-L582) [GPT\_SoVITS/AR/models/t2s\_model.py408-511](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py#L408-L511)

### Model Configuration (模型配置)

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `embedding_dim` | 512 | Token Embedding (嵌入) 维度 |
| `hidden_dim` | 512 | Transformer 隐层维度 |
| `num_head` | 8 | 注意力头数 |
| `num_layers` | 12 | Transformer 层数 |
| `vocab_size` | 1025 | 语义 Token 词汇表大小 |
| `phoneme_vocab_size` | 512 | 音素词汇表大小 |
| `EOS` | 1024 | 序列结束 Token |

**来源：** [GPT\_SoVITS/AR/models/t2s\_model.py24-34](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py#L24-L34)

## Synthesizer Models (合成器模型)

`SynthesizerTrn` 类实现了核心合成模型，该模型使用基于 VITS (VITS) 的架构及其各种增强功能将语义 Token 转换为音频。

### SynthesizerTrn Components (SynthesizerTrn 组件)

```mermaid
flowchart TD
    QuantSSL["Quantized SSL Featuresfrom ResidualVectorQuantizer"]
    EncP["TextEncoder (enc_p)SSL + Text fusion"]
    MRTE1["MRTE ModuleCross-modal alignment"]
    RefAudio["Reference AudioMel spectrogram"]
    EncQ["PosteriorEncoder (enc_q)Ground truth latent"]
    RefEnc1["ReferenceEncoder (ref_enc)Speaker embedding"]
    Flow1["ResidualCouplingBlock (flow)Normalizing flow"]
    Segment["Random segment selectioncommons.rand_slice_segments"]
    Dec["Generator (dec)Neural vocoder"]
    Output["Generated AudioWaveform"]

    QuantSSL --> EncP
    EncP --> MRTE1
    MRTE1 --> Flow1
    RefAudio --> EncQ
    RefAudio --> RefEnc1
    EncQ --> Flow1
    RefEnc1 --> EncP
    RefEnc1 --> EncQ
    RefEnc1 --> Dec
    Flow1 --> Segment
    Segment --> Dec
    Dec --> Output
```
**来源：** [GPT\_SoVITS/module/models.py796-938](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L796-L938) [GPT\_SoVITS/module/models.py940-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L940-L1011)

### TextEncoder Architecture (TextEncoder 架构)

`TextEncoder` 处理 SSL 特征和音素序列，并进行跨模态对齐：

```mermaid
flowchart TD
    SSL["SSL Features768-dim CNHubert"]
    SSLProj["ssl_projConv1d(768, hidden_channels)"]
    SSLEnc["encoder_sslTransformer layers"]
    Text["Text TokensPhoneme IDs"]
    TextEmb["text_embeddingnn.Embedding"]
    TextEnc1["encoder_textTransformer layers"]
    MRTEMod["MRTEMulti-reference timbre encoder"]
    Enc2["encoder2Final transformer"]
    Proj["projConv1d to output channels"]

    SSL --> SSLProj
    SSLProj --> SSLEnc
    Text --> TextEmb
    TextEmb --> TextEnc1
    SSLEnc --> MRTEMod
    TextEnc1 --> MRTEMod
    MRTEMod --> Enc2
    Enc2 --> Proj
```
**来源：** [GPT\_SoVITS/module/models.py154-251](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L154-L251)

## Model Versions and Variants (模型版本与变体)

GPT-SoVITS 支持具有不同功能和架构改进的多个模型版本。

### Version Comparison (版本对比)

| 版本 | 架构 | 关键特性 |
| --- | --- | --- |
| v1 | 标准 VITS | 具有 322 个符号的基础合成 |
| v2 | 增强型 VITS | 改进后具有 347 个符号 |
| v2Pro/v2ProPlus | 声纹增强型 | 额外的 Speaker Verification (声纹验证) 嵌入 |
| v3 | CFM + DiT | 带有 DiT 的 Conditional Flow Matching (条件流匹配) |
| v4 | 高级 CFM | 增强的流匹配架构 |

**来源：** [GPT\_SoVITS/module/models.py590](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L590-L590) [GPT\_SoVITS/module/models.py895-901](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L895-L901)

### Conditional Flow Matching (v3/v4) (条件流匹配 (v3/v4))

```mermaid
flowchart TD
    Noise["Gaussian Noiseε ~ N(0,1)"]
    Flow["Flow Matchingσ_t interpolation"]
    Loss["MSE Loss||v_pred - v_target||²"]
    Input["Input Latentsmu, prompt"]
    Estimator["DiT Estimatorf5_tts.model.DiT"]
    VPred["Velocity Predictionv_pred"]
    Integration["Euler IntegrationODE solving"]
    Output["Generated AudioFinal waveform"]

    Noise --> Flow
    Flow --> Loss
    Input --> Estimator
    Estimator --> VPred
    VPred --> Integration
    Integration --> Output
```
**来源：** [GPT\_SoVITS/module/models.py1013-1165](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L1013-L1165)

### v2Pro Speaker Enhancement (v2Pro 声纹增强)

v2Pro 变体包含额外的声纹验证嵌入：

```mermaid
flowchart TD
    SVEmb["Speaker Embedding20480-dim input"]
    SVProj["sv_embnn.Linear(20480, gin_channels)"]
    GE["Global EmbeddingReference encoder output"]
    Combine["Additionge += sv_emb"]
    PReLU["prelunn.PReLU activation"]
    GE512["ge_to512nn.Linear projection"]

    SVEmb --> SVProj
    GE --> Combine
    SVProj --> Combine
    Combine --> PReLU
    PReLU --> GE512
```
**来源：** [GPT\_SoVITS/module/models.py895-911](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L895-L911)

## Supporting Components (支持组件)

### Vector Quantization (矢量量化)

系统使用 Residual Vector Quantization (残差矢量量化) 进行 SSL 特征离散化：

```mermaid
flowchart TD
    SSL["SSL FeaturesContinuous"]
    RVQ["ResidualVectorQuantizerdimension=768, n_q=1, bins=1024"]
    Codes["Discrete CodesSemantic tokens"]
    Reconstruct["Reconstructedquantized features"]

    SSL --> RVQ
    RVQ --> Codes
    RVQ --> Reconstruct
```
**来源：** [GPT\_SoVITS/module/models.py892-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L892-L1011)

### Multi-Scale Discriminator (多尺度判别器)

训练使用 Multi-period Discriminator (多周期判别器) 进行 Adversarial Learning (对抗学习)：

```mermaid
flowchart TD
    MPD["MultiPeriodDiscriminatorperiods: [2,3,5,7,11] or extended"]
    DiscS["DiscriminatorSScale discriminator"]
    DiscP2["DiscriminatorP(2)Period=2"]
    DiscP3["DiscriminatorP(3)Period=3"]
    DiscPn["DiscriminatorP(n)Period=n"]

    MPD --> DiscS
    MPD --> DiscP2
    MPD --> DiscP3
    MPD --> DiscPn
```
**来源：** [GPT\_SoVITS/module/models.py590-613](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L590-L613) [GPT\_SoVITS/module/models.py481-587](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L481-L587)
