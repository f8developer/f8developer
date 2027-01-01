[![f8dev](banner.svg)](https://f8dev.com)

## Hey, I'm Ivan

I write low-level stuff and mess with a lot of hardware. Mostly C++ and Rust, plus ESP32s and other microcontrollers. I'm also into OS dev and game engines, and lately I've been trying to squeeze more speed out of my GPU.

I study Computer Systems and Technologies at the Technical University of Varna, Bulgaria.

**I'm looking for a job.** Junior, internship or contract, in C/C++ or Rust systems work, embedded, or making AI models run faster. Remote is fine. Email me at [ivanresen2006@gmail.com](mailto:ivanresen2006@gmail.com) or find me on [LinkedIn](https://www.linkedin.com/in/ivan-georgiev-641a021b0).

### Things you can look at

- [loopres-fastdecode](https://github.com/f8developer/loopres-fastdecode) makes a Qwen3-1.7B model decode faster by not copying the KV cache on every token. It's 1.53x faster per token at 12k context. On real generation it's more like 1.16x.
- [rdna3-train-envelope](https://github.com/f8developer/rdna3-train-envelope) is me finding out how big a model I can train on one RX 7900 XTX. A 1.1B MoE fits at 32k context in 14.5 GiB.
- I got a [small driver cleanup](https://github.com/reactos/reactos/pull/8721) merged into ReactOS, and I have a [tooltip fix](https://gitlab.winehq.org/wine/wine/-/merge_requests/10338) waiting for review in Wine.

### Things that are still private

I'm happy to show you the code if you ask.

- **Gosho** is my 3D game engine. The runtime is C++23 and the editor is Rust. You can build a scene, press play and export it as a standalone game.
- **FES** is an 8-bit console that never existed, designed like it came out in the 80s. I wrote the spec first, then the assembler, emulator and debugger in Rust.
- **A CPU inference engine** for Qwen models, in C++. It has 4-bit weights and AVX2 and AVX-512 kernels.

### Work

**Union Computers** (2026–present). I co-founded a custom PC company and build the online store it runs on, including card payments, supplier stock sync, shipping labels and ERP integration.

### What I use

- **Languages:** C, C++, Rust, Python, C#
- **AI and GPU:** PyTorch, ROCm, llama.cpp, Hugging Face Transformers
- **Microcontrollers:** ESP32, STM32, RP2040, RP2350
- **FPGA:** Tang Nano 9K
- **Electronics:** designing custom PCBs and soldering SMD parts
- **Reverse engineering:** Ghidra
- **Setup:** Ryzen 9 7950X and an RX 7900 XTX on Linux (CachyOS)
