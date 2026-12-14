# motools-mo-hinh

Model files downloaded by the MoTools panel (Adobe Premiere Pro / After Effects extension) for on-device speech recognition.
Files are attached to the Releases of this repository; the panel pins each file by size and SHA-256.

## large-v3-int8

Whisper large-v3 converted to CTranslate2 with int8 weights, for [faster-whisper](https://github.com/SYSTRAN/faster-whisper).

- Source: [openai/whisper-large-v3](https://huggingface.co/openai/whisper-large-v3), revision `06f233fe06e710322aca913c1bc4249a0d71fce1`, licensed Apache-2.0 by OpenAI.
- Modification: weights quantized to int8 and converted to the CTranslate2 format. No training or fine-tuning.
- Command: `ct2-transformers-converter --model openai/whisper-large-v3 --output_dir large-v3-int8 --quantization int8 --copy_files tokenizer.json preprocessor_config.json` (ctranslate2 4.9.3, transformers 5.20.2).
- Size: model.bin 1,551,326,177 bytes (the float16 conversion is 3,087,284,237 bytes).
- Measured on FLEURS vi_vn dev, 60 utterances (1,731 syllables), CPU, auto language: word error rate 6.99 % for these int8 files,
  7.51 % for the float16 conversion loaded as int8; 50 of 60 transcripts identical.

| File | Bytes | SHA-256 |
|---|---|---|
| model.bin | 1551326177 | bba445638b80555fb51b1cc6be7ce2d5cb64e86eba6b0453c850daf92f1ec996 |
| config.json | 2634 | f277d9390e65adc1630b349151eca38aaf7420c41c814271928854edcfd6ffbe |
| preprocessor_config.json | 340 | 7ccc62c6f2765af1f3b46c00c9b5894426835a05021c8b9c01eecb6dfb542711 |
| tokenizer.json | 2480617 | 6d8cbd7cd0d8d5815e478dac67b85a26bbe77c1f5e0c6d76d1ce2abc0e5f21ca |
| vocabulary.json | 1119981 | 697ee5a65726e46b4d294d1a243d98e1878f5d81caba17891b1c5ebab7a912a9 |

## License

The model weights are distributed under the Apache License 2.0 (see `LICENSE`), as released by OpenAI. This repository is not affiliated with OpenAI.
