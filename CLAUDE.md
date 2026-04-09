# CLAUDE.md - AI Assistant Guide for llama.cpp

> **IMPORTANT:** Thoroughly review [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md) before beginning any work.
> This project does **not** accept fully AI-generated pull requests. AI tools may only be used in an assistive capacity.

## Project Overview

llama.cpp is a high-performance C/C++ inference library for Large Language Models (LLMs). It provides:
- CPU and GPU inference with extensive quantization support
- An OpenAI-compatible HTTP server
- Support for 50+ model architectures (LLaMA, Gemma, Qwen, Mistral, DeepSeek, etc.)
- 18 hardware backends (CPU, CUDA, Metal, Vulkan, HIP, SYCL, OpenCL, CANN, etc.)

The core tensor computation is handled by **ggml**, an embedded tensor library. Models are loaded in the **GGUF** format.

## Repository Structure

```
llama.cpp/
├── include/              # Public API headers (llama.h, llama-cpp.h)
├── src/                  # Core library implementation
│   └── models/           # Per-architecture model implementations (~130 files)
├── ggml/                 # ggml tensor library
│   ├── include/          # ggml public headers (ggml.h, ggml-backend.h, gguf.h)
│   └── src/              # ggml core + backend implementations
│       ├── ggml-cpu/     # CPU backend (SIMD: AVX, NEON, etc.)
│       ├── ggml-cuda/    # NVIDIA CUDA backend
│       ├── ggml-metal/   # Apple Metal backend
│       ├── ggml-vulkan/  # Vulkan backend
│       ├── ggml-sycl/    # Intel SYCL backend
│       ├── ggml-hip/     # AMD HIP backend
│       ├── ggml-opencl/  # OpenCL backend
│       └── ...           # Other backends (CANN, RPC, WebGPU, etc.)
├── common/               # Shared utilities (arg parsing, chat, sampling, grammar, etc.)
│   └── jinja/            # Jinja2 template engine
├── tools/                # Executable tools
│   ├── cli/              # Command-line interface
│   ├── server/           # OpenAI-compatible HTTP server
│   │   ├── webui/        # SvelteKit-based Web UI
│   │   └── tests/        # Server test suite (pytest)
│   ├── quantize/         # Model quantization
│   ├── llama-bench/      # Performance benchmarking
│   ├── perplexity/       # Perplexity evaluation
│   ├── imatrix/          # Importance matrix calculation
│   ├── tokenize/         # Tokenization testing
│   └── ...               # Other tools (gguf-split, export-lora, tts, etc.)
├── examples/             # Example programs (simple, chat, training, embedding, etc.)
├── tests/                # Test suite (50+ test files)
├── vendor/               # Vendored dependencies (cpp-httplib, nlohmann-json, stb, miniaudio)
├── scripts/              # Python helper scripts (benchmarks, unicode generation, etc.)
├── docs/                 # Documentation
│   ├── build.md          # Build instructions
│   ├── development/      # Dev guides (adding models, parsing, debugging)
│   └── backend/          # Backend-specific docs
├── cmake/                # CMake helper modules
├── ci/                   # CI scripts for local testing
└── .github/              # CI workflows (34), issue/PR templates, labeler
```

## Building

**Primary build system: CMake (3.14+)**

```bash
# Basic CPU build
cmake -B build
cmake --build build --config Release

# With CUDA
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release

# With Metal (macOS)
cmake -B build -DGGML_METAL=ON
cmake --build build --config Release

# Use Ninja and ccache for faster builds
cmake -B build -G Ninja -DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
cmake --build build --config Release

# Debug build
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

CMake presets are available in `CMakePresets.json` (e.g., `x64-linux-gcc-release`, `arm64-apple-clang-release`).

Key CMake options:
- `GGML_CUDA`, `GGML_METAL`, `GGML_VULKAN`, `GGML_SYCL`, etc. - Enable backends
- `LLAMA_BUILD_TESTS` - Build tests (ON by default)
- `LLAMA_BUILD_TOOLS` - Build tools (ON by default)
- `LLAMA_BUILD_EXAMPLES` - Build examples (ON by default)
- `LLAMA_BUILD_SERVER` - Build the server (ON by default)
- `BUILD_SHARED_LIBS` - Build shared libraries (OFF for static)

See [docs/build.md](docs/build.md) for full details.

## Testing

```bash
# Build and run all tests
cmake -B build -DLLAMA_BUILD_TESTS=ON
cmake --build build
cd build && ctest --output-on-failure

# Run specific test
ctest -R test-tokenizer

# Run backend ops tests (important when modifying ggml)
./build/bin/test-backend-ops

# Run server tests (pytest)
cd tools/server/tests && pip install -r requirements.txt && pytest

# Run full CI locally
mkdir tmp && bash ./ci/run.sh ./tmp/results ./tmp/mnt
```

Test files follow the pattern `tests/test-{feature}.cpp`. Key test categories:
- **Backend ops**: `test-backend-ops.cpp` - ggml operator correctness across backends
- **Grammar/Parsing**: `test-grammar-*.cpp`, `test-peg-parser.cpp`, `test-jinja.cpp`
- **Chat/Templates**: `test-chat.cpp`, `test-chat-template.cpp`, `test-chat-auto-parser.cpp`
- **Tokenization**: `test-tokenizer-*.cpp`
- **Sampling**: `test-sampling.cpp`
- **Quantization**: `test-quantize-*.cpp`
- **Model architectures**: `test-llama-archs.cpp`

## Coding Conventions

### Style

- **Indentation**: 4 spaces (no tabs, except Makefiles)
- **Column limit**: 120
- **Line endings**: LF
- **C++ standard**: C++17
- **Pointer/reference alignment**: Middle (`void * ptr`, `int & a`)
- **Braces**: Same line (Attach style), except after case labels
- **Formatting tool**: `clang-format` (v15+) - run to resolve formatting doubts
- **Static analysis**: `.clang-tidy` configured with bugprone, readability, performance checks

### Naming

- **Functions/variables/types**: `snake_case`
- **Enum values**: `UPPER_SNAKE_CASE` with enum name prefix (e.g., `LLAMA_VOCAB_TYPE_BPE`)
- **C/C++ files**: lowercase with dashes (e.g., `llama-model.cpp`, `llama-kv-cache.h`)
- **Python files**: lowercase with underscores
- **Headers**: `.h` extension; sources: `.c` or `.cpp`

**General naming pattern**: `<class>_<method>` where method is `<action>_<noun>`
```cpp
llama_model_init();           // class: llama_model,  method: init
llama_sampler_chain_remove(); // class: llama_sampler_chain, method: remove
llama_sampler_get_seed();     // class: llama_sampler, method: get_seed
```

**Longest common prefix convention** - optimize for common prefixes:
```cpp
// Preferred                    // Avoid
int number_small;               int small_number;
int number_big;                 int big_number;
```

### API Conventions

- Public API is C-compatible (`llama.h`) - no C++ namespaces in public headers
- Use `int32_t` and other sized integer types in public APIs
- Use `init`/`free` for constructor/destructor actions
- Opaque types use `_t` suffix: `typedef struct llama_context * llama_context_t`
- Omit optional `struct`/`enum` keywords in C++ code
- GGML functions: `ggml_*` prefix; llama functions: `llama_*` prefix; common utils: `common_*` prefix

### General Principles

- Avoid third-party dependencies - minimize extra files and headers
- Avoid fancy STL constructs - use basic `for` loops, avoid templates, keep it simple
- Always consider cross-platform compatibility
- Use vertical alignment for readability and batch editing
- Tensors store data in row-major order (dim 0 = columns, dim 1 = rows, dim 2 = matrices)
- Matrix multiplication is unconventional: `C = ggml_mul_mat(ctx, A, B)` means C^T = A * B^T

## Architecture Overview

### Layered Design

1. **ggml** (tensor library) - Low-level tensor operations, quantization, backend abstraction
2. **llama.cpp** (inference library) - Model loading, tokenization, KV cache, sampling, chat
3. **common/** (shared utilities) - Argument parsing, grammar, chat formatting, downloads
4. **tools/** (applications) - CLI, server, quantize, bench, etc.

### Key Concepts

- **GGUF format**: Binary format for storing model weights and metadata. Handled by `ggml/src/gguf.cpp`
- **Backend system**: Pluggable compute backends. Each backend implements `ggml-backend-impl.h`. Registered in `ggml-backend-reg.cpp`
- **Computation graphs**: Model inference builds a DAG of tensor operations, then executes it. Graph building happens in `src/llama-graph.cpp` and per-model files in `src/models/`
- **KV cache**: Key-value attention cache with multiple variants (standard, ISWA, hybrid, recurrent). See `src/llama-kv-cache.cpp`
- **Sampling**: Token sampling pipeline with chain-able samplers. See `src/llama-sampler.cpp`
- **Grammar**: Grammar-constrained generation using GBNF format. See `src/llama-grammar.cpp` and `common/peg-parser.cpp`

### Adding a New Model

Follow the guide at [docs/development/HOWTO-add-model.md](docs/development/HOWTO-add-model.md):
1. Add a Python converter to produce GGUF files
2. Define the architecture enum in `src/llama-arch.h`
3. Create a graph builder in `src/models/{name}.cpp`
4. Test with: cli, completion, imatrix, quantize, server

### Server Architecture

The server (`tools/server/`) provides an OpenAI-compatible REST API:
- Two modes: Inference (single model) and Router (multiple backends)
- Single-threaded inference loop; HTTP workers handle JSON, tokenization, streaming
- Web UI built with SvelteKit/Svelte 5/TailwindCSS in `tools/server/webui/`
- See [tools/server/README-dev.md](tools/server/README-dev.md) for development details

## Commit Message Format

Maintainers squash-merge PRs with this format:
```
<module> : <commit title> (#<issue_number>)
```
Module reference: https://github.com/ggml-org/llama.cpp/wiki/Modules

## Key Documentation Links

| Topic | Path |
|-------|------|
| Build instructions | [docs/build.md](docs/build.md) |
| Contributing | [CONTRIBUTING.md](CONTRIBUTING.md) |
| AI policy | [AGENTS.md](AGENTS.md) |
| Adding a model | [docs/development/HOWTO-add-model.md](docs/development/HOWTO-add-model.md) |
| Server development | [tools/server/README-dev.md](tools/server/README-dev.md) |
| Function calling | [docs/function-calling.md](docs/function-calling.md) |
| Grammar/Parsing | [docs/development/parsing.md](docs/development/parsing.md) |
| Auto parser | [docs/autoparser.md](docs/autoparser.md) |
| Speculative decoding | [docs/speculative.md](docs/speculative.md) |
| Multimodal | [docs/multimodal.md](docs/multimodal.md) |
| Docker | [docs/docker.md](docs/docker.md) |
| PR template | [.github/pull_request_template.md](.github/pull_request_template.md) |
| CI local run | [ci/README.md](ci/README.md) |
| Jinja engine | [common/jinja/README.md](common/jinja/README.md) |

## Pre-commit and CI

- Pre-commit hooks: trailing whitespace, EOF fixer, YAML check, large file check, flake8 (Python)
- CI runs on all source file changes (`.h`, `.c`, `.cpp`, `.cu`, `.cuh`, `.swift`, `.m`, `.metal`, `.comp`, `.glsl`, `.wgsl`)
- 34 GitHub Actions workflows covering: multi-platform builds, sanitizers, server tests, WebUI, backend-specific builds
- Python linting: `flake8` with `flake8-no-print` plugin
- Install pre-commit hooks: `pip install pre-commit && pre-commit install`

## Important Reminders for AI Assistants

1. **Read AGENTS.md first** - strict rules on what AI agents may and may not do
2. **Do not write PR descriptions, commit messages, or reviewer responses** for the contributor
3. **Do not commit or push without explicit human approval** for each action
4. **Verify contributor understanding** before implementing changes
5. **Test changes**: run `test-backend-ops` for ggml changes; use `llama-perplexity` and `llama-bench` to verify no regressions
6. **CPU-first**: new model/feature PRs should target CPU only initially; GPU backends come in follow-up PRs
7. **Minimize dependencies**: avoid adding third-party libraries
8. **Search existing issues/PRs** before suggesting new ones
9. **Keep PRs focused**: one feature or fix per PR
