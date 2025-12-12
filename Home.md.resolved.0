# llm-cost
**The command-line tool for LLM Cost Engineering.**

> Calculate, simulate, and prevent cost spikes in your prompts.

## Features
- **Deterministic Estimation**: Accurate token counting (tiktoken) and price calculation.
- **CI/CD Gates**: Block PRs that exceed budget or cost-increase thresholds.
- **Resource IDs**: Cryptographic identification of prompts for FinOps/Focus.
- **Secure**: Verifies pricing database signatures (Minisign).

## Installation

### Mac / Linux
```bash
brew install Rul1an/tap/llm-cost
```
### From Source
```bash
git clone https://github.com/Rul1an/llm-cost
cd llm-cost
zig build -Doptimize=ReleaseSafe
```

## Quick Start
```bash
llm-cost init
llm-cost estimate src/prompts/
```
