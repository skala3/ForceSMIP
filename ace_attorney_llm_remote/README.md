# AI-Powered Ace Attorney Cross-Examination System

![Ace Attorney](ace_attorney_banner.png)

An interactive witness cross-examination game combining the Ace Attorney visual novel style with Large Language Models. Dynamically generated testimonies, natural language questioning, and AI-powered contradiction detection.

## Features

- **Dynamic Testimony Generation**: AI creates witness testimonies with embedded contradictions
- **Natural Language Interaction**: Question witnesses and present evidence using your own words
- **AI Contradiction Detection**: LLM validates your arguments against case facts
- **Multiple Cases**: 4 different scenarios (murder, theft, accident, arson)
- **100% Open Source**: No API keys required, runs entirely on your GPU

## Quick Start

```bash
# Install dependencies
pip install torch transformers

# Run the game
python3 main_local.py

# Or specify a model
python3 main_local.py --model meta-llama/Llama-3.1-8B-Instruct
```

## Gameplay Example

```
============================================================
CASE: The Poisoned Coffee Mystery
============================================================
A murder occurred at the law office. The defendant is
accused of poisoning the victim's coffee.

Victim: Victim Johnson
Defendant: Secretary Smith
Crime: Murder by poisoning

--- TESTIMONY ---
1. I arrived at the crime scene at 9:00 AM as usual.
2. I saw the defendant deliver coffee to the victim at 8:15 AM.
3. The victim appeared healthy when I arrived.
4. I discovered the body at approximately 9:30 AM.

Health: [*****] (5/5)

What would you like to do?
1. Press (ask a question)
2. Present (present evidence against a statement)
3. Review testimony
4. Check evidence

Your choice: 2

Which statement do you want to challenge? 2

Which evidence do you want to present? security_log

Explain the contradiction: The security log shows Secretary
Smith didn't arrive until 9:00 AM, so she couldn't have
delivered coffee at 8:15 AM.

============================================================
OBJECTION SUSTAINED!
============================================================

CORRECT! The security log shows the defendant arrived at
9:00 AM, contradicting the 8:15 AM coffee delivery claim.

YOU WIN! The contradiction has been exposed!
```

## How to Play

1. **Read the case** - Review the crime details and available evidence
2. **Listen to testimony** - The AI witness provides 4-5 statements
3. **Find contradictions** using two actions:
   - **PRESS**: Ask follow-up questions to gather more information
   - **PRESENT**: Show evidence that contradicts a specific statement
4. **Win condition**: Find the correct contradiction before losing all 5 health

## Supported Models

**Small Models** (~6-8GB VRAM):
- `microsoft/phi-2`
- `meta-llama/Llama-3.2-3B-Instruct`

**Medium Models** (~14-16GB VRAM) - Recommended:
- `meta-llama/Llama-3.1-8B-Instruct` (requires HuggingFace auth)
- `mistralai/Mistral-7B-Instruct-v0.3`

**Large Models** (~140GB+ VRAM, multi-GPU):
- `meta-llama/Llama-3.1-70B-Instruct`
- `Qwen/Qwen2.5-72B-Instruct`

## Project Structure

```
ace_attorney_llm/
├── src/
│   ├── game_engine.py        # Game state and flow
│   ├── llm_manager_local.py  # Local LLM integration
│   ├── case_data.py          # Case structures
│   └── case_library.py       # 4 pre-built cases
├── test_simple.py            # Quick setup test
├── test_comprehensive.py     # Full test suite
└── main_local.py            # Game entry point
```

## Testing

```bash
# Quick test (30 seconds)
python3 test_simple.py

# Full test suite (3-5 minutes)
python3 test_comprehensive.py

# Run all tests
./run_all_tests.sh
```

## Technical Details

**Architecture**: Multi-agent LLM system with separate roles for witness, judge, and validator. Uses structured generation with JSON outputs and prompt engineering for reliable gameplay.

**No Fine-Tuning Required**: Uses pre-trained instruction-tuned models (like Llama-3.1-Instruct) that already understand instructions and can follow complex prompts.

**Hardware Requirements**:
- Minimum: 8GB VRAM (small models)
- Recommended: 16GB VRAM (medium models)
- Optimal: 80GB+ VRAM (large models)

## Academic Value

This project demonstrates:
1. Multi-agent LLM systems with distinct roles
2. Structured generation with constrained outputs
3. Natural language understanding for intent parsing
4. State machine design for complex game flow
5. AI evaluation in adversarial scenarios

## License

MIT License - Free for academic and personal use

## Acknowledgments

- Capcom for the Ace Attorney game series
- HuggingFace for transformers library
- Open source LLM community
