<img src="assets/hero.svg" width="100%" alt="Eakkachat Sathaphon. Thai LLMs, speech, inference. The waveform is real output from Xajja TTS.">

**I build Thai AI and make it small, fast and measurable.** From training a voice from scratch to serving a 9B model on one GPU.

Research intern at the MANGO LLM Lab, CMKL University · AI Technology student at KMITL, Bangkok · **Open to remote work**

**[Portfolio](https://portfolio.eakkachat-portfolio.workers.dev/)** · [LinkedIn](https://www.linkedin.com/in/eakkachat-sathaphon-7959883a0/) · [Hugging Face](https://huggingface.co/Eggchad) · [GitLab](https://gitlab.com/eakkachatkao)

<img src="assets/numbers.svg" width="100%" alt="0.84 MB for a complete Thai voice on CPU. Number 1 at the GreenMind Hackathon, as a team. Thai draft acceptance length from 1.45 to 3.37. 5.4K tokens per second from a 9B model on one A100, as a team.">

## Xajja TTS สัจจะ

A Thai voice in **750,633 parameters**. It reads numbers, dates and mixed English, and runs in a browser tab or on a plain CPU, with no server and no GPU.

**[Hear it in your browser](https://huggingface.co/spaces/Eggchad/xajja-tts)** · [Model card](https://huggingface.co/Eggchad/xajja-tts) · [Source](https://github.com/esathaph/xajja-tts)

- Rust engine and text reader, compiled to WebAssembly
- About 320 times faster than real time on one desktop CPU thread
- Approved for [PyThaiTTS](https://github.com/PyThaiNLP/PyThaiTTS/pull/39), PyThaiNLP's text-to-speech library

**New:** two voices with a choice of emotion, [Kangwan](https://huggingface.co/spaces/Eggchad/xajja-1-kangwan) and the 246K-parameter [Anu](https://huggingface.co/spaces/Eggchad/xajja-1-anu), plus the [training kit](https://github.com/esathaph/xajja-training-kit). Synthetic voices; listening judged by one person so far.

## Systems

**[mango-a100](https://github.com/esathaph/mango-a100)** · team · Rust, CUDA, vLLM<br>
A 9B Thai/English model on a single A100. First on the CMKL GreenMind leaderboard, 5.4K tok/s at 256 concurrent requests, 23.2 tokens per joule at 200 W.

**[MANGO2-Inkling-2-Mini](https://huggingface.co/CMKL/MANGO2-Inkling-2-Mini)** · contributor, CMKL · speculative decoding<br>
The retrained draft model accepts 3.37 tokens per step on Thai, up from 1.45, at temperature 1.0.

**[thai-sft-loops](https://github.com/esathaph/thai-sft-loops)** · paper and code · PyTorch, LoRA<br>
Why cheap Thai fine-tuning makes a small model repeat itself, and a KL penalty that stops most of it while keeping 78 to 79% of the gain. Every decisive test was pre-registered.

**[kmitl-tcas-advisor](https://github.com/esathaph/kmitl-tcas-advisor)** · team leader and AI technical lead · Rust<br>
Thai question answering that cites its source or says it doesn't know. It refused 90% of unanswerable questions on a held-out test.

**[line-shop-assistant](https://github.com/esathaph/line-shop-assistant)** · Python, FastAPI<br>
A LINE assistant for small shops. 87.5% answer accuracy on the first run of a frozen test, about 70 ms per question on a laptop CPU.

## Stack

`Rust` `Python` `CUDA` `WebAssembly` `PyTorch` `Transformers` `vLLM` `llama.cpp` `FastAPI` `Docker` `Linux`

## Wins, 2026

- **BDI Young Innovator Hackathon**, Royal Trophy: team lead and lead developer, AI for NMR signals
- **NTU Innovating Functional Recovery**, winner: stroke-rehabilitation game with custom hardware
- **Thailand Anti-Scam Ideathon by Google**, winner: a concept for detecting romance-scam manipulation
