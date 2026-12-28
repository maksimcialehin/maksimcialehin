<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=170&section=header&text=Maksim%20Cialehin&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=ML%20Engineer%20%C2%B7%20Speech%20and%20NLP&descAlignY=58&descSize=18" width="100%"/>

<a href="https://github.com/maksimcialehin">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=36BCF7&center=true&vCenter=true&width=640&lines=Machine+Translation+%E2%80%94+training+to+production;Speech+recognition+for+low-resource+languages;From+raw+data+to+a+served+model" alt="typing"/>
</a>

<p>
  <a href="https://www.linkedin.com/in/maksim-cialehin"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://huggingface.co/sheptai"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"/></a>
  <a href="mailto:maksim.cialehin@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

</div>

## About

ML engineer and Python developer with **3 years 10 months** of commercial experience in machine translation, speech recognition, NLP, and backend services for ML products.

I work across the full path: data collection and filtering, model training and evaluation, inference optimization, and production deployment.

- Currently: machine translation, ASR, and backend services around production models
- Focus: NMT, ASR, LLM fine-tuning, efficient inference with CTranslate2 and ONNX
- Public models: Belarusian Whisper checkpoints on [Hugging Face](https://huggingface.co/sheptai)
- Open source: merged fixes in [Eole](https://github.com/eole-nlp/eole) and [CTranslate2](https://github.com/OpenNMT/CTranslate2)
- Open to: ML Engineer and Python developer roles

## Featured projects

| Project | What it does | Highlights |
|---|---|---|
| **[voice-agent](https://github.com/maksimcialehin/voice-agent-STS)** | Fully local voice agent for English, Polish, and Belarusian on 8 GB VRAM | Belarusian LID 0% → 97–100%; be WER 57% → 18%; tool calls 50% → 97%; first audio p50 1.27 s |
| **[mcp-server-ASR-MT](https://github.com/maksimcialehin/mcp-server-ASR-MT)** | MCP server for transcription, language ID, translation, and a glossary | FLEURS eval for en / pl / be; NLLB via CTranslate2; Docker and HTTP |
| **[rag-ladder-bench](https://github.com/maksimcialehin/rag-ladder-bench)** | Same questions answered by closed-book, BM25, dense, hybrid, and an agent | 200 test questions; accuracy, fact recall, refusals, and token cost |

## Featured models

| Model | What it is | Result |
|---|---|---|
| **[whisper-small-belarusian-v2](https://huggingface.co/sheptai/whisper-small-belarusian-v2)** | Whisper-small fine-tune for Belarusian ASR | CER 2.96 / WER 10.54 on a 300-utterance FLEURS `be` subset |
| **[whisper-small-belarusian-v1](https://huggingface.co/sheptai/whisper-small-belarusian-v1)** | Earlier Whisper-small Belarusian checkpoint | CER 4.39 / WER 16.17 on the same subset |
| **[whisper-cpp-small-belarusian-v1-GGML](https://huggingface.co/sheptai/whisper-cpp-small-belarusian-v1-GGML)** | GGML conversion of v1 for whisper.cpp | f16 weights for local CPU/GPU inference |

Training data: Mozilla Common Voice 27.0 (`be`) and Google FLEURS (`be_by`). The v2 card compares against other public Whisper-small Belarusian models on that FLEURS subset.

## Open-source contributions

- **[Eole #483](https://github.com/eole-nlp/eole/pull/483)** — fixed relative-position handling in KV-cached decoding; added regression coverage for static/dynamic shapes and multi-token prefill.
- **[Eole #486](https://github.com/eole-nlp/eole/pull/486)** — fixed FP16 overflow in manual attention and added regression tests.
- **[Eole #480](https://github.com/eole-nlp/eole/pull/480)** — fixed BF16/FP16 compute-type propagation into CUDA autocast.
- **[CTranslate2 #2138](https://github.com/OpenNMT/CTranslate2/pull/2138)** — fixed Eole relative-position key scaling in the model converter.

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,linux,docker,fastapi,django,postgresql,git,gitlab&perline=10" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white"/>
  <img src="https://img.shields.io/badge/CTranslate2-555555?style=flat-square"/>
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenNMT%20%2F%20Eole-555555?style=flat-square"/>
  <img src="https://img.shields.io/badge/Whisper-412991?style=flat-square"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" width="100%"/>
