# Eakkachat Sathaphon

I make language models faster and more useful in Thai: fine-tuning, quantization, speculative decoding, serving and evaluation.

- Third-year B.Sc. student in Artificial Intelligence Technology, KMITL, Bangkok
- Research intern at the MANGO LLM Lab, CMKL University
- **Open to remote part-time, contract and internship work**

[LinkedIn](https://www.linkedin.com/in/eakkachat-sathaphon-7959883a0/) · [Hugging Face](https://huggingface.co/Eggchad) · [GitLab](https://gitlab.com/eakkachatkao)

## Selected work

| Project | What it does | Result |
|---|---|---|
| [mango-a100](https://github.com/esathaph/mango-a100) *(team)* | Serves a 9B Thai/English LLM on one A100 with a Rust/CUDA engine and vLLM | #1 on the CMKL GreenMind Hackathon leaderboard; 5.4K tok/s at 256 concurrent requests |
| [thai-sft-loops](https://github.com/esathaph/thai-sft-loops) | Paper, pre-registrations and code on why cheap Thai fine-tuning makes a small model repeat itself | Belebele-th 0.417 to 0.568 from fine-tuning; a KL penalty keeps 78 to 79% of that gain and brings loops close to the base model |
| [kmitl-tcas-advisor](https://github.com/esathaph/kmitl-tcas-advisor) *(team; I was team leader and AI technical lead)* | Thai question answering in Rust that quotes its source or declines to answer | Correctly refused 90% of unanswerable questions on a 150-question held-out test |
| [line-shop-assistant](https://github.com/esathaph/line-shop-assistant) | LINE assistant for small shops, with citations and human hand-off | 87.5% answer accuracy on the first run of a frozen 30-question Thai test; about 70 ms per question on a laptop CPU |

I also contributed to [MANGO2-Inkling-2-Mini](https://huggingface.co/CMKL/MANGO2-Inkling-2-Mini) at CMKL. Its retrained draft model raised mean Thai acceptance length from 1.45 to 3.37 at temperature 1.0.

## Tools

Python, PyTorch, Hugging Face, vLLM, llama.cpp, Rust, CUDA, FastAPI, Docker, Linux

## Awards, 2026

- Winner (Royal Trophy), BDI Young Innovator Hackathon: team lead and lead developer, AI pipeline for NMR signals
- Winner, NTU Innovating Functional Recovery Hackathon: stroke-rehabilitation game with custom hardware
- Winner, Thailand Anti-Scam Ideathon by Google: a concept for detecting romance-scam manipulation
