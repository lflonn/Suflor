# Third-party notices

The models and libraries below are not part of Suflör, and each one keeps its own license. Unmodified copies are attached to the release `kurulum-1` of the public repository [lflonn/Suflor](https://github.com/lflonn/Suflor/releases/tag/kurulum-1), from which the setup downloads them; its text names the original address of every file.

## Models

| Component | License |
|---|---|
| Whisper small (OpenAI, converted by [Systran](https://huggingface.co/Systran/faster-whisper-small) and to int8 by [rhasspy](https://huggingface.co/rhasspy/faster-whisper-small-int8)) | MIT |
| [opus-mt-tc-big-en-tr](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-en-tr) and [opus-mt-tc-big-tr-en](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-tr-en) | CC-BY-4.0 |
| [Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B) (Alibaba Cloud, converted to int8 by [jncraton](https://huggingface.co/jncraton/Qwen3-1.7B-ct2-int8)) | Apache-2.0 |
| [Seda v0.2](https://huggingface.co/atasoglu/seda-v0.2) (atasoglu, Turkish speech recognition, unmodified) | CC BY-SA 4.0 |
| Silero VAD | MIT |
| [WeSpeaker](https://github.com/wenet-e2e/wespeaker) CAM++_LM (speaker voiceprints, trained on VoxCeleb, ONNX file from [csukuangfj/speaker-embedding-models](https://huggingface.co/csukuangfj/speaker-embedding-models), unmodified) | CC BY 4.0 |
| [pyannote segmentation 3.0](https://huggingface.co/pyannote/segmentation-3.0) (who speaks when; CNRS, ONNX file from [csukuangfj](https://huggingface.co/csukuangfj/sherpa-onnx-pyannote-segmentation-3-0), unmodified) | MIT |
| [ConvTasNet_Libri2Mix_sepclean_16k](https://huggingface.co/JorisCos/ConvTasNet_Libri2Mix_sepclean_16k) (separates two voices; Joris Cosentino, trained with [Asteroid](https://github.com/asteroid-team/asteroid) on Libri2Mix, which is made from the [LibriSpeech](http://www.openslr.org/12) corpus by Vassil Panayotov, CC BY 4.0). The setup converts it to ONNX; the converted file has the same license | CC BY-SA 4.0 |

The translation models are the OPUS-MT work of the Language Technology Research Group at the University of Helsinki. The setup downloads copies in the CTranslate2 format: English to Turkish in int8 from [VoragoStudios](https://huggingface.co/VoragoStudios/gct-opus-mt-tc-big-en-tr-ct2), Turkish to English in float16 from [ooeoeo](https://huggingface.co/ooeoeo/opus-mt-tc-big-tr-en-ct2-float16), which it then converts to int8. Every file is compared with a known SHA-256 checksum.

## Libraries

| Component | License |
|---|---|
| [Python](https://www.python.org) (on Windows python.org's own installer, only if Python is missing; on macOS the build of [python-build-standalone](https://github.com/astral-sh/python-build-standalone)) | PSF-2.0; the libraries inside have their own licenses |
| faster-whisper, CTranslate2, onnxruntime, comtypes | MIT |
| PyAudioWPatch, sentencepiece, sherpa-onnx | Apache-2.0 |
| catap, PyObjC, sounddevice (only on macOS) | MIT |
| NVIDIA cuBLAS and cuDNN (only with an NVIDIA card, the needed files directly from NVIDIA's server or its PyPI packages, unmodified; not in our release) | NVIDIA's own license |

The other packages pinned in `requirements.txt` are dependencies of these libraries; their licenses are listed on their PyPI pages. PyAV, which faster-whisper names as a dependency, is not used or installed.

The compiled modules in `Suflor.exe` and the `Suflor-mac` packages contain parts of the [Nuitka](https://nuitka.net) runtime library, Copyright (c) Kay Hayen, used under the Nuitka Runtime Library Exception 1.0 to the GNU AGPL v3.
