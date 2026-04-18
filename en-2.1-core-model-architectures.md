# Core Models

Relevant source files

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

This page documents the neural network architectures that form the foundation of GPT-SoVITS, including the Text2Semantic models (GPT) and synthesizer models (SoVITS). For information about the complete training pipeline, see [Training Pipeline](en-2.3-training-pipeline). For details about inference orchestration, see [Inference Pipeline](en-2.4-inference-pipeline).

## Architecture Overview

GPT-SoVITS employs a two-stage neural architecture consisting of autoregressive text-to-semantic conversion followed by semantic-to-audio synthesis. The system supports multiple model versions with different capabilities and architectural improvements.

### Core Model Components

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
**Sources:** [GPT\_SoVITS/module/models.py796-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L796-L1011) [GPT\_SoVITS/AR/models/t2s\_model.py260-582](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py#L260-L582)

## Text2Semantic Models

The Text2Semantic component converts phoneme sequences and BERT features into semantic tokens using a GPT-style autoregressive transformer.

### Text2SemanticDecoder Architecture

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
**Sources:** [GPT\_SoVITS/AR/models/t2s\_model.py260-582](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py#L260-L582) [GPT\_SoVITS/AR/models/t2s\_model.py408-511](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py#L408-L511)

### Model Configuration

| Parameter | Default Value | Description |
| --- | --- | --- |
| `embedding_dim` | 512 | Token embedding dimension |
| `hidden_dim` | 512 | Transformer hidden dimension |
| `num_head` | 8 | Number of attention heads |
| `num_layers` | 12 | Number of transformer layers |
| `vocab_size` | 1025 | Semantic token vocabulary size |
| `phoneme_vocab_size` | 512 | Phoneme vocabulary size |
| `EOS` | 1024 | End-of-sequence token |

**Sources:** [GPT\_SoVITS/AR/models/t2s\_model.py24-34](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py#L24-L34)

## Synthesizer Models

The `SynthesizerTrn` class implements the core synthesis model that converts semantic tokens to audio using a VITS-based architecture with various enhancements.

### SynthesizerTrn Components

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
**Sources:** [GPT\_SoVITS/module/models.py796-938](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L796-L938) [GPT\_SoVITS/module/models.py940-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L940-L1011)

### TextEncoder Architecture

The `TextEncoder` processes SSL features and phoneme sequences with cross-modal alignment:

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
**Sources:** [GPT\_SoVITS/module/models.py154-251](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L154-L251)

## Model Versions and Variants

GPT-SoVITS supports multiple model versions with different capabilities and architectural improvements.

### Version Comparison

| Version | Architecture | Key Features |
| --- | --- | --- |
| v1 | Standard VITS | Basic synthesis with 322 symbols |
| v2 | Enhanced VITS | Improved with 347 symbols |
| v2Pro/v2ProPlus | Speaker-enhanced | Additional speaker verification embeddings |
| v3 | CFM + DiT | Conditional Flow Matching with DiT |
| v4 | Advanced CFM | Enhanced flow matching architecture |

**Sources:** [GPT\_SoVITS/module/models.py590](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L590-L590) [GPT\_SoVITS/module/models.py895-901](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L895-L901)

### Conditional Flow Matching (v3/v4)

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
**Sources:** [GPT\_SoVITS/module/models.py1013-1165](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L1013-L1165)

### v2Pro Speaker Enhancement

The v2Pro variants include additional speaker verification embeddings:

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
**Sources:** [GPT\_SoVITS/module/models.py895-911](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L895-L911)

## Supporting Components

### Vector Quantization

The system uses residual vector quantization for SSL feature discretization:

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
**Sources:** [GPT\_SoVITS/module/models.py892-1011](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L892-L1011)

### Multi-Scale Discriminator

Training uses a multi-period discriminator for adversarial learning:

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
**Sources:** [GPT\_SoVITS/module/models.py590-613](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L590-L613) [GPT\_SoVITS/module/models.py481-587](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/module/models.py#L481-L587)
