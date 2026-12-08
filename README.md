<div align="center">

# Ashwath David

**ML engineer · agent harnesses · model optimization and training**

M.S. Data Science, University of Maryland · graduating May 2027

I train large models and build the harnesses that let agents run on them reliably.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashwath-david/)
&nbsp;
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/NetoAISolutions)
&nbsp;
[![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2504.16460)
&nbsp;
[![Email](https://img.shields.io/badge/adavid12@umd.edu-333?style=flat-square&logo=gmail&logoColor=white)](mailto:adavid12@umd.edu)

</div>

<br/>

#### what I'm working on

- **Agent harnesses.** The loop around the model matters as much as the model: planning and critique, tool routing, memory, sandboxed execution, approval gates, and evals that catch an agent being confidently wrong. I build these for ViNG, NetoAI's agentic AI workspace for network engineers.
- **Model optimization and training.** Domain adaptation of large MoE models, distilling their reasoning into smaller dense ones, and getting them served cheaply (LoRA/FSDP, quantization, vLLM, TensorRT-LLM).
- **Evaluation.** LLM-as-judge and contamination-safe benchmarks, so a number on a leaderboard means what it says.

<br/>

#### selected work

| | |
|---|---|
| **284B MoE adaptation** | Telecom SFT of DeepSeek-V4-Flash (284B MoE) with FSDP-sharded LoRA on 4×H100, then distilled into Qwen-3.5-27B to match a 120B open model at ~4.4× fewer parameters. |
| **[TSLAM](https://huggingface.co/NetoAISolutions)** | Open telecom LLMs (1.5B–18B) trained on 2B+ tokens with SageMaker and Trainium at 8× lower cost than GPU. **#1 on GSMA Open Telco LLM Benchmarks 2.0.** Served on vLLM and TensorRT at 50K+ requests a day. |
| **[T-VEC](https://huggingface.co/NetoAISolutions/T-VEC)** | First telecom embedding model (triplet-loss fine-tune of gte-Qwen2-1.5B). EMNLP 2025, MIT licensed, 296K+ downloads. |
| **Tool-calling agents** | Fine-tuned Nous Hermes for tool calling and built its agent harness. Closed-loop IP and 5G Core fault management with Jio, Pegasystems and MuleSoft, recognized at TM Forum DTW Ignite. |
| **GSMA Open Telco benchmarks** | Sole engineering lead on the evaluation infrastructure across 15+ operators, and author of its LLM-as-judge framework. Built the 100K-example IETF RFC corpus behind the OTel models (acknowledged in a NeurIPS 2026 Spotlight paper). |
| **[NovaOps v2](https://github.com/adx-coder/NovaOps_v2)** | Multi-agent SRE incident response: eight agents diagnose, an isolated four-juror panel validates the root cause, and every remediation clears a policy-as-code gate. |
| **FLOW** | Model-agnostic voice agent platform at sub-500ms time-to-first-audio, with barge-in that accumulates evidence and can reverse a wrong interrupt. |
| **knots** | 2nd place, UMD Smith Main Street AI Hackathon 2026. Agents discover and vet AI tools for small businesses; people approve what goes live. |

Earlier: founding engineer on [Synapt](https://synapt.ai) at Prodapt (Gartner-recognized GenAI developer platform), and mechanistic-interpretability research on geopolitical bias in LLMs at UMD CLIP Lab (IC2S2 2026).

<br/>

#### papers

```
[1] T-VEC: Telecom Vectorization Model        EMNLP 2025       arxiv.org/abs/2504.16460
[2] TSLAM: Telecom-Specific Language Model    preprint         arxiv.org/abs/2505.07877
[3] Low-Latency Voice Agents for Telecom      preprint         arxiv.org/abs/2508.04721
[4] GeopoliScope (geopolitical bias in LLMs)  IC2S2 2026
[5] Feature Extraction for IoT Security       ICIDCA 2024      Elsevier
```

<br/>

#### toolbox

```
training      PyTorch · LoRA / QLoRA · FSDP · DeepSpeed · SFT · DPO · RLHF · distillation · Trainium
optimization  vLLM · TensorRT-LLM · Triton · quantization (GPTQ, AWQ, FP8, INT8)
agents        harness design · tool-calling fine-tunes · MCP · LangGraph · AWS Strands · sandboxed execution
evals         LLM-as-judge · benchmark design · contamination and drift checks · W&B
retrieval     Qdrant · Milvus · FAISS · Neo4j · hybrid search · reranking
infra         FastAPI · PostgreSQL · Redis · Kafka · Docker · Kubernetes · AWS · GCP
languages     Python · C++ · SQL · TypeScript
```
