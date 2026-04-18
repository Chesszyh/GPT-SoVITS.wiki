# Text Processing Pipeline

Relevant source files

-   [.gitignore](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/.gitignore)
-   [GPT\_SoVITS/AR/models/t2s\_model.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/t2s_model.py)
-   [GPT\_SoVITS/AR/models/utils.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/AR/models/utils.py)
-   [GPT\_SoVITS/TTS\_infer\_pack/TTS.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TTS.py)
-   [GPT\_SoVITS/TTS\_infer\_pack/TextPreprocessor.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TextPreprocessor.py)
-   [GPT\_SoVITS/configs/tts\_infer.yaml](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/configs/tts_infer.yaml)
-   [GPT\_SoVITS/text/chinese.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/chinese.py)
-   [GPT\_SoVITS/text/chinese2.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/chinese2.py)
-   [GPT\_SoVITS/text/zh\_normalization/num.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/zh_normalization/num.py)
-   [GPT\_SoVITS/text/zh\_normalization/text\_normlization.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/zh_normalization/text_normlization.py)
-   [api\_v2.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/api_v2.py)

This document covers the multi-language text processing pipeline in GPT-SoVITS, which converts raw text input into phonetic representations suitable for TTS synthesis. The pipeline handles language detection, text normalization, and grapheme-to-phoneme (G2P) conversion for Chinese, Japanese, Korean, English, and Cantonese.

For information about the overall TTS inference process, see [Inference Pipeline](en-2.4-inference-pipeline). For training data preparation workflows, see [Data Preparation](en-5-data-preparation).

## Overview

The text processing pipeline transforms raw multi-language text into phonetic sequences and BERT features consumed by the TTS models. The main orchestrator is the `TextPreprocessor` class in [GPT\_SoVITS/TTS\_infer\_pack/TextPreprocessor.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TextPreprocessor.py) which coordinates language detection, normalization, G2P conversion, and BERT feature extraction.

The pipeline consists of five key stages:

1.  **Text Segmentation** - `pre_seg_text()` splits input by punctuation and length constraints
2.  **Language Detection** - `LangSegmenter.getTexts()` identifies language segments
3.  **Text Normalization** - Language-specific `text_normalize()` functions convert numbers, dates, symbols
4.  **G2P Conversion** - Language-specific `g2p()` generates phoneme sequences with tone markers
5.  **BERT Feature Extraction** - `get_bert_feature()` produces contextual embeddings for Chinese text

```mermaid
flowchart TD
    RawText["Raw Input Text"]
    TextPreprocessor["TextPreprocessor(bert_model, tokenizer, device)"]
    PreSegText["preprocess(text, lang, text_split_method)"]
    PreSegTextCall["pre_seg_text()"]
    FilterEmpty["filter_text()"]
    SplitBigText["split_big_text() if len > 510"]
    TextSegments["List of text segments"]
    SegmentLoop["for each segment:"]
    GetPhonesAndBert["segment_and_extract_feature_for_text()"]
    LangSegmenter["LangSegmenter.getTexts(text, lang)"]
    LangSegments["Language segments"]
    CleanTextInf["clean_text_inf(text, lang, version)"]
    CleanText["text.cleaner.clean_text()"]
    G2PPhones["phones, word2ph, norm_text"]
    CleanedToSequence["cleaned_text_to_sequence(phones, version)"]
    PhoneIDs["Phone token IDs"]
    GetBertInf["get_bert_inf(phones, word2ph, norm_text, lang)"]
    BERTCheck["lang == 'zh'?"]
    GetBertFeature["get_bert_feature(norm_text, word2ph)"]
    ZeroFeatures["torch.zeros((1024, len(phones)))"]
    BERTTokenizer["tokenizer(text, return_tensors='pt')"]
    BERTModel["bert_model(**inputs, output_hidden_states=True)"]
    BERTConcat["torch.cat(res['hidden_states'][-3:-2], -1)"]
    BERTRepeat["res[i].repeat(word2ph[i], 1)"]
    ResultDict["dict: phones, bert_features, norm_text"]

    RawText --> TextPreprocessor
    TextPreprocessor --> PreSegText
    PreSegText --> PreSegTextCall
    PreSegTextCall --> FilterEmpty
    FilterEmpty --> SplitBigText
    SplitBigText --> TextSegments
    TextSegments --> SegmentLoop
    SegmentLoop --> GetPhonesAndBert
    GetPhonesAndBert --> LangSegmenter
    LangSegmenter --> LangSegments
    LangSegments --> CleanTextInf
    CleanTextInf --> CleanText
    CleanText --> G2PPhones
    G2PPhones --> CleanedToSequence
    CleanedToSequence --> PhoneIDs
    G2PPhones --> GetBertInf
    GetBertInf --> BERTCheck
    BERTCheck --> GetBertFeature
    BERTCheck --> ZeroFeatures
    GetBertFeature --> BERTTokenizer
    BERTTokenizer --> BERTModel
    BERTModel --> BERTConcat
    BERTConcat --> BERTRepeat
    PhoneIDs --> ResultDict
    BERTRepeat --> ResultDict
    ZeroFeatures --> ResultDict
```
**TextPreprocessor Pipeline with Code Function Names**

Sources: [GPT\_SoVITS/TTS\_infer\_pack/TextPreprocessor.py52-75](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TextPreprocessor.py#L52-L75) [GPT\_SoVITS/TTS\_infer\_pack/TextPreprocessor.py117-189](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TextPreprocessor.py#L117-L189) [GPT\_SoVITS/TTS\_infer\_pack/TextPreprocessor.py191-222](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TextPreprocessor.py#L191-L222)

## Language Detection and Segmentation

The `LangSegmenter` class automatically detects and segments mixed-language text into homogeneous language blocks using the `fast_langdetect` library and custom heuristics.

### LangSegmenter Architecture

```mermaid
flowchart TD
    LangMapZh["'zh': 'zh'"]
    LangMapYue["'yue': 'zh'"]
    LangMapWuu["'wuu': 'zh'"]
    LangMapZhTw["'zh-tw': 'x'"]
    LangMapKo["'ko': 'ko'"]
    LangMapJa["'ja': 'ja'"]
    LangMapEn["'en': 'en'"]
    InputText["Mixed Language Text"]
    LangSplitter["LangSplitter(lang_map=DEFAULT_LANG_MAP)"]
    SplitByLang["lang_splitter.split_by_lang(text)"]
    InitialSegs["Initial Language Segments"]
    FullEnCheck["full_en(dict_item['text'])"]
    SetEnglish["dict_item['lang'] = 'en'"]
    SplitJakoJa["split_jako('ja', dict_item)"]
    SplitJakoKo["split_jako('ko', ko_item)"]
    FullCjkCheck["full_cjk(temp_item['text'])"]
    SetChinese["lang = 'zh'"]
    MergeLang["merge_lang(lang_list, item)"]
    FinalSegs["Final Language Segments"]

    InputText --> LangSplitter
    LangSplitter --> SplitByLang
    SplitByLang --> InitialSegs
    InitialSegs --> FullEnCheck
    FullEnCheck --> SetEnglish
    InitialSegs --> SplitJakoJa
    SplitJakoJa --> SplitJakoKo
    SplitJakoKo --> FullCjkCheck
    FullCjkCheck --> SetChinese
    SetEnglish --> MergeLang
    SetChinese --> MergeLang
    MergeLang --> FinalSegs
```
**Language Detection and Segmentation Implementation Details** </old\_str>

<old\_str>

### Normalization Process

```mermaid
flowchart TD
    RawText["Raw Text"]
    SpecialSymbolCheck["Check for special symbols"]
    CleanSpecialFunc["clean_special(text, language, special_s, target_symbol)"]
    ModuleImport["import('text.' + language_module_map[language])"]
    HasTextNormalize["hasattr(language_module, 'text_normalize')"]
    TextNormalizeCall["language_module.text_normalize(text)"]
    SkipNorm["norm_text = text"]
    G2PCall["language_module.g2p(norm_text)"]
    SymbolValidation["phones = ['UNK' if ph not in symbols else ph for ph in phones]"]
    ReturnTriple["return phones, word2ph, norm_text"]
    SpecialSymbolReplace["text.replace(special_s, ',')"]
    SpecialG2P["language_module.g2p(norm_text)"]
    SpecialSymbolMap["ph == ',' -> target_symbol"]

    RawText --> SpecialSymbolCheck
    SpecialSymbolCheck --> CleanSpecialFunc
    SpecialSymbolCheck --> ModuleImport
    ModuleImport --> HasTextNormalize
    HasTextNormalize --> TextNormalizeCall
    HasTextNormalize --> SkipNorm
    TextNormalizeCall --> G2PCall
    SkipNorm --> G2PCall
    G2PCall --> SymbolValidation
    SymbolValidation --> ReturnTriple
    CleanSpecialFunc --> SpecialSymbolReplace
    SpecialSymbolReplace --> SpecialG2P
    SpecialG2P --> SpecialSymbolMap
```
**Text Cleaning and Normalization Implementation Flow** </old\_str> <new\_str> The segmentation process handles several edge cases through specific utility functions:

| Function | Purpose | Implementation Details |
| --- | --- | --- |
| `full_en()` | Detect pure English text | `r'^(?=.*[A-Za-z])[A-Za-z0-9\s\u0020-\u007E\u2000-\u206F\u3000-\u303F\uFF00-\uFFEF]+$'` |
| `full_cjk()` | Extract CJK characters | Unicode ranges: `0x4E00-0x9FFF`, `0x3400-0x4DB5`, etc. |
| `split_jako()` | Separate Japanese/Korean | Pattern: `r"([\u3041-\u3096\u3099...]+...)"` for Japanese |
| `merge_lang()` | Consolidate adjacent segments | Check `lang_list[-1]['lang'] == item['lang']` |

### LangSegmenter Class Structure

**LangSegmenter Class and Dependency Structure**

Sources: [GPT\_SoVITS/text/LangSegmenter/langsegmenter.py17-46](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/LangSegmenter/langsegmenter.py#L17-L46) [GPT\_SoVITS/text/LangSegmenter/langsegmenter.py77-213](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/LangSegmenter/langsegmenter.py#L77-L213)

The segmentation process handles several edge cases:

| Function | Purpose | Implementation |
| --- | --- | --- |
| `full_en()` | Detect pure English text | Regex pattern matching ASCII + punctuation |
| `full_cjk()` | Extract CJK characters | Unicode range detection for Chinese/Japanese/Korean |
| `split_jako()` | Separate Japanese/Korean | Language-specific character pattern matching |
| `merge_lang()` | Consolidate adjacent segments | Merge segments with same language tag |

Sources: [GPT\_SoVITS/text/LangSegmenter/langsegmenter.py17-75](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/LangSegmenter/langsegmenter.py#L17-L75) [GPT\_SoVITS/text/LangSegmenter/langsegmenter.py91-167](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/LangSegmenter/langsegmenter.py#L91-L167)

## Text Normalization

Text normalization is handled by the `clean_text()` function in the cleaner module, which applies language-specific preprocessing and handles special symbols.

### Chinese Text Normalization (zh\_normalization)

Chinese text normalization converts numbers, dates, and symbols to speakable text using the `TextNormalizer` class:

```mermaid
flowchart TD
    ChineseText["Chinese Input Text"]
    TextNormalizer["TextNormalizer()"]
    Normalize["normalize(text)"]
    Split["_split(text, lang='zh')"]
    Sentences["List of sentences"]
    NormLoop["for sentence in sentences:"]
    NormSentence["normalize_sentence(sentence)"]
    TraditionalToSimp["tranditional_to_simplified(sentence)"]
    F2HConvert["F2H_ASCII_LETTERS, F2H_DIGITS, F2H_SPACE"]
    REDateReplace["RE_DATE.sub(replace_date, sentence)"]
    RETimeReplace["RE_TIME.sub(replace_time, sentence)"]
    RETempReplace["RE_TEMPERATURE.sub(replace_temperature, sentence)"]
    REASMDReplace["RE_ASMD.sub(replace_asmd, sentence)"]
    REFracReplace["RE_FRAC.sub(replace_frac, sentence)"]
    REPercentReplace["RE_PERCENTAGE.sub(replace_percentage, sentence)"]
    REPhoneReplace["RE_MOBILE_PHONE.sub(replace_mobile, sentence)"]
    RENumberReplace["RE_NUMBER.sub(replace_number, sentence)"]
    PostReplace["_post_replace(sentence)"]
    NormalizedText["Normalized Chinese Text"]

    ChineseText --> TextNormalizer
    TextNormalizer --> Normalize
    Normalize --> Split
    Split --> Sentences
    Sentences --> NormLoop
    NormLoop --> NormSentence
    NormSentence --> TraditionalToSimp
    TraditionalToSimp --> F2HConvert
    F2HConvert --> REDateReplace
    REDateReplace --> RETimeReplace
    RETimeReplace --> RETempReplace
    RETempReplace --> REASMDReplace
    REASMDReplace --> REFracReplace
    REFracReplace --> REPercentReplace
    REPercentReplace --> REPhoneReplace
    REPhoneReplace --> RENumberReplace
    RENumberReplace --> PostReplace
    PostReplace --> NormalizedText
```
**Chinese Text Normalization Pipeline in zh\_normalization**

Key normalization patterns handled:

-   **Dates**: `2023年12月25日` → `二零二三年十二月二十五日`
-   **Numbers**: `3.14` → `三点一四`, `42` → `四十二`
-   **Fractions**: `1/2` → `二分之一`
-   **Percentages**: `85%` → `百分之八十五`
-   **Phone Numbers**: `13812345678` → `一三八 一二三四 五六七八` (grouped)
-   **Math**: `2+3=5` → `二加三等于五`

Sources: [GPT\_SoVITS/text/zh\_normalization/text\_normlization.py61-176](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/zh_normalization/text_normlization.py#L61-L176) [GPT\_SoVITS/text/zh\_normalization/num.py317-340](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/zh_normalization/num.py#L317-L340)

### Chinese G2P Processing (chinese2.py)

The Chinese v2 module uses G2PW for polyphone disambiguation and tone sandhi processing:

```mermaid
flowchart TD
    NormText["Normalized Text"]
    G2PFunc["g2p(text)"]
    SplitBySep["re.split(pattern, text)"]
    Segments["sentence segments"]
    G2PInternal["_g2p(segments)"]
    RemoveEnglish["re.sub('[a-zA-Z]+', '', seg)"]
    PsgCut["psg.lcut(seg)"]
    WordPosPairs["(word, pos) pairs"]
    PreMerge["tone_modifier.pre_merge_for_modify(seg_cut)"]
    G2PWCheck["is_g2pw enabled?"]
    G2PWCall["g2pw.lazy_pinyin(seg, style=Style.TONE3)"]
    PypinyinCall["lazy_pinyin(word, style=Style.TONE3)"]
    CorrectPron["correct_pronunciation(word, word_pinyins)"]
    GetInitFin["_get_initials_finals(word)"]
    ToInitials["to_initials(pinyin)"]
    ToFinals["to_finals_tone3(pinyin)"]
    ToneSandhi["tone_modifier.modified_tone(word, pos, sub_finals)"]
    MergeErhua["_merge_erhua(sub_initials, sub_finals, word, pos)"]
    PinyinMap["pinyin_to_symbol_map[pinyin].split(' ')"]
    AddTone["new_v = new_v + tone"]
    Phones["phones = [new_c, new_v]"]
    Word2ph["word2ph.append(len(phone))"]

    NormText --> G2PFunc
    G2PFunc --> SplitBySep
    SplitBySep --> Segments
    Segments --> G2PInternal
    G2PInternal --> RemoveEnglish
    RemoveEnglish --> PsgCut
    PsgCut --> WordPosPairs
    WordPosPairs --> PreMerge
    PreMerge --> G2PWCheck
    G2PWCheck --> G2PWCall
    G2PWCheck --> PypinyinCall
    G2PWCall --> CorrectPron
    PypinyinCall --> GetInitFin
    CorrectPron --> ToInitials
    ToInitials --> ToFinals
    GetInitFin --> ToFinals
    ToFinals --> ToneSandhi
    ToneSandhi --> MergeErhua
    MergeErhua --> PinyinMap
    PinyinMap --> AddTone
    AddTone --> Phones
    Phones --> Word2ph
```
**Chinese G2P Pipeline with Tone Processing**

Key components:

-   **G2PW Model**: BERT-based polyphone disambiguation at [GPT\_SoVITS/text/G2PWModel](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/G2PWModel)
-   **Tone Sandhi**: `ToneSandhi` class applies tone change rules (e.g., 不 + 4th tone → 2nd tone)
-   **Erhua Handling**: `_merge_erhua()` merges 儿 suffix: `花儿` → `h ua r1`
-   **Symbol Mapping**: `pinyin_to_symbol_map` from [GPT\_SoVITS/text/opencpop-strict.txt](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/opencpop-strict.txt)

Sources: [GPT\_SoVITS/text/chinese2.py73-295](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/chinese2.py#L73-L295) [GPT\_SoVITS/text/chinese2.py142-178](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/chinese2.py#L142-L178) [GPT\_SoVITS/text/g2pw/\_\_init\_\_.py85-120](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/g2pw/__init__.py#L85-L120)

### Text Segmentation and Preprocessing

Before language-specific processing, `TextPreprocessor.pre_seg_text()` performs critical text preparation:

```mermaid
flowchart TD
    InputText["Input Text"]
    StripNewline["text.strip('')"]
    LengthCheck["len(text) == 0?"]
    EmptyReturn["return []"]
    GetFirstCheck["get_first(text) < 4?"]
    AddPeriod["'。' + text or '.' + text"]
    KeepText["text"]
    SegMethod["seg_method = get_seg_method(text_split_method)"]
    SegCall["text = seg_method(text)"]
    ReplaceDoubleNewline["while '' in text: replace with ''"]
    SplitByNewline["texts = text.split('')"]
    FilterText["filter_text(texts)"]
    MergeShort["merge_short_text_in_array(texts, threshold=5)"]
    IterateTexts["for text in texts:"]
    SymbolCheck["re.sub('\W+', '', text) empty?"]
    SkipText["continue"]
    CheckEnd["text[-1] not in splits?"]
    AppendPeriod["text += '。' or '.'"]
    KeepText2["text"]
    LengthCheck510["len(text) > 510?"]
    SplitBigText["split_big_text(text)"]
    AppendText["texts.append(text)"]

    InputText --> StripNewline
    StripNewline --> LengthCheck
    LengthCheck --> EmptyReturn
    LengthCheck --> GetFirstCheck
    GetFirstCheck --> AddPeriod
    GetFirstCheck --> KeepText
    AddPeriod --> SegMethod
    KeepText --> SegMethod
    SegMethod --> SegCall
    SegCall --> ReplaceDoubleNewline
    ReplaceDoubleNewline --> SplitByNewline
    SplitByNewline --> FilterText
    FilterText --> MergeShort
    MergeShort --> IterateTexts
    IterateTexts --> SymbolCheck
    SymbolCheck --> SkipText
    SymbolCheck --> CheckEnd
    CheckEnd --> AppendPeriod
    CheckEnd --> KeepText2
    AppendPeriod --> LengthCheck510
    KeepText2 --> LengthCheck510
    LengthCheck510 --> SplitBigText
    LengthCheck510 --> AppendText
    SplitBigText --> AppendText
```
**Text Segmentation and Validation Process in TextPreprocessor**

Key segmentation parameters:

-   **Threshold**: Minimum length 5 characters per segment (prevents over-fragmentation)
-   **Max Length**: 510 characters (BERT input limit minus special tokens)
-   **Punctuation Handling**: Ensures all segments end with punctuation for proper prosody

Sources: [GPT\_SoVITS/TTS\_infer\_pack/TextPreprocessor.py77-115](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TextPreprocessor.py#L77-L115) [GPT\_SoVITS/TTS\_infer\_pack/text\_segmentation\_method.py90-107](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/text_segmentation_method.py#L90-L107)

### Language Module Mapping and Clean Text Flow

The `clean_text()` function in [GPT\_SoVITS/text/cleaner.py](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/cleaner.py) dynamically imports language modules:

```mermaid
flowchart TD
    CleanText["clean_text(text, language, version)"]
    VersionMap["version mapping"]
    MapV1["language_module_map_v1"]
    MapV2["language_module_map_v2"]
    ZhV1["'zh': 'chinese'"]
    ZhV2["'zh': 'chinese2'"]
    KoV2["'ko': 'korean'"]
    YueV2["'yue': 'cantonese'"]
    Import["import('text.' + module)"]
    HasTextNorm["hasattr(language_module, 'text_normalize')?"]
    TextNormCall["norm_text = language_module.text_normalize(text)"]
    NoNorm["norm_text = text"]
    G2PCall["phones, word2ph, norm_text = language_module.g2p(norm_text)"]
    UNKReplace["phones = ['UNK' if ph not in symbols else ph for ph in phones]"]

    CleanText --> VersionMap
    VersionMap --> MapV1
    VersionMap --> MapV2
    MapV1 --> ZhV1
    MapV2 --> ZhV2
    MapV2 --> KoV2
    MapV2 --> YueV2
    ZhV1 --> Import
    ZhV2 --> Import
    KoV2 --> Import
    YueV2 --> Import
    Import --> HasTextNorm
    HasTextNorm --> TextNormCall
    HasTextNorm --> NoNorm
    TextNormCall --> G2PCall
    NoNorm --> G2PCall
    G2PCall --> UNKReplace
```
**clean\_text() Language Module Resolution**

| Language | v1 Module | v2 Module | text\_normalize | Special Features |
| --- | --- | --- | --- | --- |
| Chinese (zh) | `chinese` | `chinese2` | ✓ | G2PW polyphone, tone sandhi, erhua |
| Japanese (ja) | `japanese` | `japanese` | ✓ | OpenJTalk, user dictionary |
| English (en) | `english` | `english` | ✗ | CMU Dict, ARPA phones |
| Korean (ko) | N/A | `korean` | ✓ | G2pK, Hangul decomposition |
| Cantonese (yue) | N/A | `cantonese` | ✓ | Jyutping, Y-prefix system |

Sources: [GPT\_SoVITS/text/cleaner.py21-55](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/cleaner.py#L21-L55) [GPT\_SoVITS/text/cleaner.py58-82](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/cleaner.py#L58-L82)

## Language-Specific G2P Processing

Each language module implements specialized grapheme-to-phoneme conversion with language-specific features.

### Japanese Processing (japanese.py)

Japanese processing uses OpenJTalk for morphological analysis and prosodic feature extraction. The module handles user dictionary loading and Windows path compatibility.

```mermaid
flowchart TD
    UserDictCsv["USERDIC_CSV_PATH"]
    UserDictBin["USERDIC_BIN_PATH"]
    UserDictHash["USERDIC_HASH_PATH"]
    MecabDictIndex["pyopenjtalk.mecab_dict_index()"]
    UpdateGlobalJtalk["pyopenjtalk.update_global_jtalk_with_user_dict()"]
    JapaneseText["Japanese Text"]
    SymbolsToJapanese["symbols_to_japanese(text)"]
    PreprocessJap["preprocess_jap(text, with_prosody)"]
    WithProsodyCheck["with_prosody parameter"]
    PyopenjtalkG2pProsody["pyopenjtalk_g2p_prosody(sentence)"]
    PyopenjtalkG2p["pyopenjtalk.g2p(sentence)"]
    ProsodyPhones["Prosody phone list"]
    BasicPhones["Basic phone list"]
    PostReplacePh["post_replace_ph(i) for i in phones"]
    JapanesePhoneList["Japanese Phone List"]

    JapaneseText --> SymbolsToJapanese
    SymbolsToJapanese --> PreprocessJap
    PreprocessJap --> WithProsodyCheck
    WithProsodyCheck --> PyopenjtalkG2pProsody
    WithProsodyCheck --> PyopenjtalkG2p
    PyopenjtalkG2pProsody --> ProsodyPhones
    PyopenjtalkG2p --> BasicPhones
    ProsodyPhones --> PostReplacePh
    BasicPhones --> PostReplacePh
    PostReplacePh --> JapanesePhoneList
```
**Japanese G2P Processing with OpenJTalk Functions**

### Japanese User Dictionary System

```mermaid
flowchart TD
    UserdictCsv["userdict.csv"]
    HashCheck["get_hash() != stored hash?"]
    MecabDictIndex["pyopenjtalk.mecab_dict_index(csv, bin)"]
    LoadExisting["Load existing user.dict"]
    WriteHash["Write new hash to userdict.md5"]
    UpdateGlobal["pyopenjtalk.update_global_jtalk_with_user_dict()"]
    JtalkReady["OpenJTalk with Custom Dictionary"]

    UserdictCsv --> HashCheck
    HashCheck --> MecabDictIndex
    HashCheck --> LoadExisting
    MecabDictIndex --> WriteHash
    WriteHash --> UpdateGlobal
    LoadExisting --> UpdateGlobal
    UpdateGlobal --> JtalkReady
```
**Japanese User Dictionary Loading Process**

Key implementation details:

-   **User Dictionary**: Automatic loading from `ja_userdic/userdict.csv` with MD5 hash verification
-   **Windows Compatibility**: Special handling for non-ASCII paths using TEMP directory
-   **Prosody Analysis**: `pyopenjtalk_g2p_prosody()` extracts pitch accent patterns with `[`, `]`, `#` symbols
-   **Symbol Replacement**: `post_replace_ph()` normalizes punctuation and special characters

Sources: [GPT\_SoVITS/text/japanese.py50-77](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/japanese.py#L50-L77) [GPT\_SoVITS/text/japanese.py151-171](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/japanese.py#L151-L171) [GPT\_SoVITS/text/japanese.py267-271](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/japanese.py#L267-L271)

### Korean Processing (korean.py)

Korean processing handles Hangul phonetic transformations and number normalization using the G2pK library with Windows compatibility fixes.

```mermaid
flowchart TD
    WinG2p["win_G2p class (Windows)"]
    CheckMecab["check_mecab()"]
    EunjeonMecab["Mecab with dicpath handling"]
    G2pGlobal["_g2p = G2p()"]
    KoreanText["Korean Text"]
    LatinToHangul["latin_to_hangul(text)"]
    NumberToHangul["number_to_hangul(text)"]
    G2pCall["_g2p(text)"]
    DivideHangul["divide_hangul(text)"]
    FixG2pk2Error["fix_g2pk2_error(text)"]
    RegexSub["re.sub(r'([\u3131-\u3163])$', r'\1.', text)"]
    PostReplacePh["[post_replace_ph(i) for i in text]"]
    KoreanPhoneList["Korean Phone List"]

    KoreanText --> LatinToHangul
    LatinToHangul --> NumberToHangul
    NumberToHangul --> G2pCall
    G2pCall --> DivideHangul
    DivideHangul --> FixG2pk2Error
    FixG2pk2Error --> RegexSub
    RegexSub --> PostReplacePh
    PostReplacePh --> KoreanPhoneList
```
**Korean G2P Processing with G2pK Functions**

### Korean Number Processing

```mermaid
flowchart TD
    NumberText["Numeric Text"]
    FindTokens["re.findall(r'(\d[\d,]*)([\uac00-\ud71f]+)', text)"]
    ClassifierCheck["classifier in _korean_classifiers?"]
    PureKorean["hangul_number(num, sino=False)"]
    SinoKorean["hangul_number(num, sino=True)"]
    KoreanWords["스무, 서른, etc."]
    ChineseWords["일, 이, 삼, etc."]
    ReplaceInText["text.replace(f'{num}{classifier}', f'{spelledout}{classifier}')"]

    NumberText --> FindTokens
    FindTokens --> ClassifierCheck
    ClassifierCheck --> PureKorean
    ClassifierCheck --> SinoKorean
    PureKorean --> KoreanWords
    SinoKorean --> ChineseWords
    KoreanWords --> ReplaceInText
    ChineseWords --> ReplaceInText
```
**Korean Number-to-Hangul Conversion Logic**

Key implementation details:

-   **G2pK Integration**: Uses `G2p()` class with custom Windows path handling for eunjeon MeCab
-   **Hangul Decomposition**: `j2hcj(h2j(text))` from jamo library for character decomposition
-   **Number Systems**: Distinguishes between pure Korean (한국어) and Sino-Korean (한자어) numbers
-   **Error Correction**: `fix_g2pk2_error()` handles specific G2pK output issues with ㅇㅡㄹ/ㄹㅡㄹ patterns
-   **IPA Conversion**: Maps complex IPA symbols to simplified representations

Sources: [GPT\_SoVITS/text/korean.py324-332](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/korean.py#L324-L332) [GPT\_SoVITS/text/korean.py183-277](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/korean.py#L183-L277) [GPT\_SoVITS/text/korean.py155-167](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/korean.py#L155-L167)

### Cantonese Processing (cantonese.py)

Cantonese processing uses Jyutping romanization with ToJyutping library and applies Y-prefix to distinguish from Mandarin phones.

```mermaid
flowchart TD
    CantoneseText["Cantonese Text"]
    TextNormalize["text_normalize(text)"]
    GetJyutping["get_jyutping(text)"]
    ToJyutpingGetList["ToJyutping.get_jyutping_list(text)"]
    JyutpingArray["jyutping_array"]
    JyupingToInitialsFinalsTones["jyuping_to_initials_finals_tones(jyutping)"]
    JyutpingToInitialsFinalsTones["JyutpingToInitialsFinalsTones"]
    InitialsLoop["for syllable in jyutping_syllables"]
    PunctCheck["syllable in punctuation?"]
    AppendPunct["initials_finals.append(syllable)"]
    ToneExtract["tone = int(syllable[-1])"]
    InitialMatch["for initial in INITIALS: if syllable_without_tone.startswith(initial)"]
    FinalExtract["final = syllable_without_tone[len(initial):] or initial[-1]"]
    ExtendPhones["initials_finals.extend([initial, final])"]
    ExtendTones["tones.extend([-1, tone])"]
    YPrefixLoop["for a, b in zip(initials_finals, tones)"]
    AddYPrefix["todo not in punctuation_set"]
    YPrefixed["todo = 'Y%s' % todo"]
    KeepOriginal["todo = a"]
    AppendPhone["phones.append(todo)"]
    ReturnResult["return phones, word2ph"]

    CantoneseText --> TextNormalize
    TextNormalize --> GetJyutping
    GetJyutping --> ToJyutpingGetList
    ToJyutpingGetList --> JyutpingArray
    JyutpingArray --> JyupingToInitialsFinalsTones
    JyutpingToInitialsFinalsTones --> InitialsLoop
    InitialsLoop --> PunctCheck
    PunctCheck --> AppendPunct
    PunctCheck --> ToneExtract
    ToneExtract --> InitialMatch
    InitialMatch --> FinalExtract
    FinalExtract --> ExtendPhones
    ExtendPhones --> ExtendTones
    ExtendTones --> YPrefixLoop
    YPrefixLoop --> AddYPrefix
    AddYPrefix --> YPrefixed
    AddYPrefix --> KeepOriginal
    YPrefixed --> AppendPhone
    KeepOriginal --> AppendPhone
    AppendPhone --> ReturnResult
```
**Cantonese G2P Processing with Jyutping Functions**

### Cantonese INITIALS Constants

```mermaid
flowchart TD
    InitialsConst["INITIALS list"]
    BasicInitials["aa, aai, aak, aap, aat, aau, ai, au, ap, at, ak, a"]
    ConsonantInitials["p, b, e, ts, t, dz, d, kw, k, gw, g, f, h, l, m, ng, n, s, y, w, c, z, j"]
    FinalInitials["ong, on, ou, oi, ok, o, uk, ung"]
    SpecialInitials["sp, spl, spn, sil"]
    Matching["startswith() pattern matching"]

    InitialsConst --> BasicInitials
    InitialsConst --> ConsonantInitials
    InitialsConst --> FinalInitials
    InitialsConst --> SpecialInitials
    BasicInitials --> Matching
    ConsonantInitials --> Matching
    FinalInitials --> Matching
    SpecialInitials --> Matching
```
**Cantonese INITIALS Pattern Matching System**

Key implementation details:

-   **Jyutping Parsing**: `ToJyutping.get_jyutping_list()` returns (word, syllable) tuples with tone numbers
-   **Initial-Final Split**: Pattern matching against 56 predefined INITIALS including special cases
-   **Tone Processing**: Six-tone system (1-6) with -1 for consonants and 0 for punctuation
-   **Y-Prefix System**: All non-punctuation phones get "Y" prefix to distinguish from Mandarin
-   **Text Normalization**: Uses `TextNormalizer` from zh\_normalization module

Sources: [GPT\_SoVITS/text/cantonese.py203-212](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/cantonese.py#L203-L212) [GPT\_SoVITS/text/cantonese.py118-173](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/cantonese.py#L118-L173) [GPT\_SoVITS/text/cantonese.py12-57](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/cantonese.py#L12-L57)

### BERT Feature Extraction for Chinese

Chinese text receives contextual BERT embeddings to improve prosody and pronunciation:

```mermaid
flowchart TD
    ChinesePhones["Chinese Phones + word2ph"]
    GetBertInf["get_bert_inf(phones, word2ph, norm_text, lang)"]
    LangCheck["language == 'zh'?"]
    GetBertFeature["get_bert_feature(norm_text, word2ph)"]
    ZeroTensor["torch.zeros((1024, len(phones)))"]
    TokenizerCall["tokenizer(text, return_tensors='pt')"]
    MoveToDevice["inputs[i].to(device)"]
    BERTModelCall["bert_model(**inputs, output_hidden_states=True)"]
    ConcatLayers["torch.cat(res['hidden_states'][-3:-2], -1)"]
    RemoveCLS["[0].cpu()[1:-1]"]
    BERTPerChar["res: (seq_len, 1024)"]
    AssertLen["assert len(word2ph) == len(text)"]
    PhoneLevelLoop["for i in range(len(word2ph)):"]
    RepeatFeature["res[i].repeat(word2ph[i], 1)"]
    PhoneLevelFeature["phone_level_feature.append(repeat_feature)"]
    CatFeatures["torch.cat(phone_level_feature, dim=0)"]
    TransposeBERT["phone_level_feature.T"]
    BERTOutput["BERT features: (1024, n_phones)"]

    ChinesePhones --> GetBertInf
    GetBertInf --> LangCheck
    LangCheck --> GetBertFeature
    LangCheck --> ZeroTensor
    GetBertFeature --> TokenizerCall
    TokenizerCall --> MoveToDevice
    MoveToDevice --> BERTModelCall
    BERTModelCall --> ConcatLayers
    ConcatLayers --> RemoveCLS
    RemoveCLS --> BERTPerChar
    BERTPerChar --> AssertLen
    AssertLen --> PhoneLevelLoop
    PhoneLevelLoop --> RepeatFeature
    RepeatFeature --> PhoneLevelFeature
    PhoneLevelFeature --> CatFeatures
    CatFeatures --> TransposeBERT
    TransposeBERT --> BERTOutput
```
**BERT Feature Extraction Process in TextPreprocessor**

Implementation details:

-   **Model**: `chinese-roberta-wwm-ext-large` from HuggingFace
-   **Layer Selection**: Concatenates hidden states from layers -3 and -2 (total 1024 dims)
-   **Phone-Level Alignment**: Each character's BERT vector is repeated `word2ph[i]` times
-   **Non-Chinese Handling**: Zero tensors for languages without BERT support

Sources: [GPT\_SoVITS/TTS\_infer\_pack/TextPreprocessor.py191-222](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TextPreprocessor.py#L191-L222) [GPT\_SoVITS/TTS\_infer\_pack/TTS.py484-491](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/TTS_infer_pack/TTS.py#L484-L491)

## Symbol System and Token Conversion

The pipeline converts phonetic representations to token sequences using versioned symbol systems.

### Symbol System Architecture

```mermaid
flowchart TD
    Consonants["Consonants (c)"]
    Vowels["Vowels with tones (v)"]
    Japanese["Japanese symbols (ja_symbols)"]
    English["ARPA phonemes (arpa)"]
    Korean["Korean jamo (ko_symbols)"]
    Cantonese["Cantonese Y- prefixed (yue_symbols)"]
    Punctuation["Punctuation (pu_symbols)"]
    Phones["Phone Sequences"]
    VersionCheck["Version Check"]
    SymbolsV1["symbols.symbols"]
    SymbolsV2["symbols2.symbols"]
    MapV1["_symbol_to_id_v1"]
    MapV2["_symbol_to_id_v2"]
    TokenSeq["Token ID Sequence"]

    Phones --> VersionCheck
    VersionCheck --> SymbolsV1
    VersionCheck --> SymbolsV2
    SymbolsV1 --> MapV1
    SymbolsV2 --> MapV2
    MapV1 --> TokenSeq
    MapV2 --> TokenSeq
```
**Symbol System and Token Conversion**

### Symbol Set Comparison

| Symbol Type | v1 Support | v2 Support | Count (v2) |
| --- | --- | --- | --- |
| Chinese consonants | ✓ | ✓ | 25 |
| Chinese vowels | ✓ | ✓ | 195 (5 tones × 39 finals) |
| Japanese phonemes | ✓ | ✓ | 39 |
| English ARPA | ✓ | ✓ | 71 |
| Korean jamo | ✗ | ✓ | 28 |
| Cantonese Jyutping | ✗ | ✓ | 379 |
| Punctuation | ✓ | ✓ | 10 |

Sources: [GPT\_SoVITS/text/\_\_init\_\_.py14-28](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/__init__.py#L14-L28) [GPT\_SoVITS/text/symbols2.py782-788](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/symbols2.py#L782-L788) [GPT\_SoVITS/text/symbols.py396-397](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/symbols.py#L396-L397)

## Error Handling and Edge Cases

The text processing pipeline includes robust error handling for common issues through specific validation and fallback mechanisms.

### Common Processing Issues and Solutions

| Issue | Detection Method | Resolution Function | Implementation |
| --- | --- | --- | --- |
| Unknown phonemes | Symbol validation | `clean_text()` line 54 | `phones = ["UNK" if ph not in symbols else ph for ph in phones]` |
| Short English sequences | Length check | `clean_text()` line 48-49 | `if len(phones) < 4: phones = [","] + phones` |
| Mixed encoding | Character filtering | Language-specific | `re.sub(r"[^\u4e00-\u9fa5" + "".join(punctuation) + r"]+", "", text)` |
| Punctuation clustering | Regex replacement | `replace_consecutive_punctuation()` | `re.sub(pattern, r"\1", text)` |
| Special symbols | Pattern matching | `clean_special()` | Replace `special_s` with `target_symbol` |

### Word-to-Phone Alignment Implementation

The `word2ph` output provides character-to-phone alignment crucial for TTS synthesis, implemented differently by each language module:

```mermaid
flowchart TD
    ChineseText["你好 (2 chars)"]
    ChinesePhones["['n', 'i3', 'h', 'ao3'] (4 phones)"]
    ChineseWord2ph2["[2, 2] (2+2=4 phones)"]
    TextInput["Input Text"]
    LangSpecific["Language Module"]
    ChineseWord2ph["chinese2: word2ph per character"]
    EnglishWord2ph["english: word2ph = None"]
    OtherWord2ph["japanese/korean: word2ph = None"]
    Word2phArray["word2ph = [phone_count_per_char]"]
    Word2phNone["word2ph = None"]
    AssertCheck["assert len(phones) == sum(word2ph)"]
    AssertCheck2["assert len(norm_text) == len(word2ph)"]

    TextInput --> LangSpecific
    LangSpecific --> ChineseWord2ph
    LangSpecific --> EnglishWord2ph
    LangSpecific --> OtherWord2ph
    ChineseWord2ph --> Word2phArray
    EnglishWord2ph --> Word2phNone
    OtherWord2ph --> Word2phNone
    Word2phArray --> AssertCheck
    AssertCheck --> AssertCheck2
```
**Language-Specific Word-to-Phone Alignment**

### Error Handling in Language Modules

```mermaid
flowchart TD
    JapaneseUserDict["Japanese User Dict"]
    PathCompatibility["Windows path handling"]
    TempDirectory["TEMP/ja/ fallback"]
    KoreanG2pk["Korean G2pK"]
    EunjeonCheck["Check eunjeon installation"]
    PathHandling["Non-ASCII path handling"]
    EnglishCMU["English CMU Dict"]
    CacheSystem["Pickle cache system"]
    HotReload["Hot reload from engdict-hot.rep"]
    ChineseG2PW["Chinese G2PW"]
    FallbackPypinyin["Fallback to pypinyin if g2pw unavailable"]

    JapaneseUserDict --> PathCompatibility
    PathCompatibility --> TempDirectory
    KoreanG2pk --> EunjeonCheck
    EunjeonCheck --> PathHandling
    EnglishCMU --> CacheSystem
    CacheSystem --> HotReload
    ChineseG2PW --> FallbackPypinyin
```
**Language-Specific Error Handling Mechanisms**

Key error handling implementations:

-   **Japanese**: Windows path compatibility with automatic TEMP directory fallback for non-ASCII paths
-   **Korean**: `eunjeon` dependency checking and MeCab dictionary path handling
-   **English**: Dictionary caching system with hot-reload capability for custom pronunciations
-   **Chinese**: Graceful fallback from G2PW to pypinyin when advanced models unavailable

Sources: [GPT\_SoVITS/text/cleaner.py42-55](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/cleaner.py#L42-L55) [GPT\_SoVITS/text/japanese.py11-77](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/japanese.py#L11-L77) [GPT\_SoVITS/text/korean.py12-56](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/korean.py#L12-L56) [GPT\_SoVITS/text/english.py210-220](https://github.com/RVC-Boss/GPT-SoVITS/blob/c767f0b8/GPT_SoVITS/text/english.py#L210-L220)

## Integration Points

The text processing pipeline integrates with other system components:

-   **TTS Inference**: Provides tokenized input sequences for GPT models
-   **Training Pipeline**: Generates phone sequences for dataset preparation
-   **API Endpoints**: Handles text preprocessing for REST API requests
-   **WebUI**: Powers real-time text processing in the user interface

For details on how processed text flows into model inference, see [Inference Pipeline](en-2.4-inference-pipeline). For training data preparation using this pipeline, see [Feature Extraction](en-5.3-feature-extraction-scripts).
