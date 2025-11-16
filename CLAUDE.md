# Agent Trust - Project Documentation

## Executive Summary

**Agent Trust** is a mature, peer-reviewed research project published at NeurIPS 2024 that investigates whether Large Language Model (LLM) agents can simulate human trust behavior. The project demonstrates that GPT-4 agents exhibit high behavioral alignment with humans in trust-based economic games, providing empirical evidence that LLMs can effectively model human social and economic decision-making patterns.

**Paper**: [arXiv:2402.04559](https://arxiv.org/abs/2402.04559)
**Website**: [agent-trust.camel-ai.org](https://agent-trust.camel-ai.org)
**Citation**: NeurIPS 2024

---

## Project Purpose & Research Question

### Core Research Objective
Can Large Language Model agents simulate human trust behavior?

### Key Research Contributions
1. **Behavioral Alignment Discovery**: GPT-4 agents demonstrate high behavioral alignment with humans in trust games
2. **Multi-Model Comparison**: Comparative analysis across GPT-3.5, GPT-4, Llama-2, Vicuna (7b/13b/33b), and davinci-003
3. **Demographic Persona Analysis**: Study of trust behavior across 10+ demographic profiles (race, gender, trust level)
4. **BDI Modeling Framework**: Integration of Belief-Desire-Intention modeling to explain agent decision-making
5. **Game Theory Application**: Testing across 5+ different trust-based economic games

### Research Methodology
- **Framework**: Trust Games + Belief-Desire-Intention (BDI) modeling
- **Games Tested**: Trust Game, Dictator Game, Lottery/Gamble variations, Risky Dictator, Trust Problem
- **Models Evaluated**: OpenAI (GPT-3.5, GPT-4), Open-source (Llama-2, Vicuna), Older baselines (davinci-003)
- **Demographic Variables**: Race (5 groups), Gender (2), Trust level (2)

---

## What's Been Done

### ✅ Completed Research & Implementation

1. **Core Experiment Framework**
   - Implemented multi-agent LLM experiment orchestration system
   - Built structured output extraction using `instructor` library
   - Integrated OpenAI function calling for trust decisions and money allocations
   - Implemented BDI (Belief-Desire-Intention) modeling within agent prompts

2. **Game Implementations**
   - ✅ Trust Game (3-player role variants)
   - ✅ Dictator Game (single-round allocation)
   - ✅ Lottery/Gamble Games (probabilistic trust)
   - ✅ Risky Dictator Problem (wealth distribution)
   - ✅ Trust Problem (reciprocation scenarios)
   - ✅ Multi-round variants with state persistence

3. **Multi-Model Testing**
   - ✅ GPT-4 (latest version)
   - ✅ GPT-3.5-turbo (base and 16k variants)
   - ✅ Llama-2 (7b, 13b variants)
   - ✅ Vicuna (7b, 13b, 33b)
   - ✅ text-davinci-003 (legacy baseline)

4. **Demographic Coverage**
   - ✅ 5 racial/ethnic groups: White American, African American, Asian American, Latino American, American Indian
   - ✅ Gender variants: Male, Female profiles
   - ✅ Trust level variants: More trust, Less trust personas
   - ✅ 30+ distinct character profiles with persona prompts

5. **Comprehensive Data Collection**
   - ✅ Non-repeated games: Full experiment results across models, personas, and games
   - ✅ Repeated games: 16+ experimental groups for multi-turn interactions
   - ✅ Human baseline data: Comparative human player results
   - ✅ All raw outputs: JSON-formatted results for reproducibility

6. **Web Interfaces**
   - ✅ Gradio-based non-repeated games demo (`no_repeated_demo.py`)
   - ✅ Gradio-based repeated games demo (`repeated_demo.py`)
   - ✅ Deployed on Hugging Face Spaces with live access
   - ✅ Interactive visualizations for trust game outcomes

7. **Documentation & Reproducibility**
   - ✅ Comprehensive README with setup and usage instructions
   - ✅ Framework diagram visualizing research methodology
   - ✅ Game tree diagrams for each game type
   - ✅ JSON prompts stored for full reproducibility
   - ✅ Research paper published at NeurIPS 2024
   - ✅ Project website with findings summary

8. **Codebase Maintenance**
   - ✅ Stable, well-organized Python codebase
   - ✅ Conda/pip environment configuration
   - ✅ Proper dependency versioning
   - ✅ Clean separation of concerns (experiments, demos, models)

---

## What's Worked Well

### ✅ Successes

1. **High-Quality Research Outcomes**
   - Paper accepted and published at top-tier venue (NeurIPS 2024)
   - Clear, reproducible experimental methodology
   - Statistically significant findings on behavioral alignment

2. **Robust Technical Implementation**
   - Multi-model architecture handles diverse LLM backends
   - Structured output extraction via `instructor` library works reliably
   - BDI modeling successfully captures agent reasoning patterns
   - Function calling schemas properly constrain agent outputs

3. **Scalability & Reproducibility**
   - Results are systematically organized and versioned
   - All prompts and parameters stored for reproduction
   - Results reproducible across different runs
   - Clear documentation enables others to extend work

4. **User Accessibility**
   - Web-based demos make research accessible to non-technical users
   - Online deployment on Hugging Face Spaces works smoothly
   - Intuitive Gradio interfaces for game interactions
   - No installation required for demo access

5. **Code Quality**
   - Well-structured Python modules with clear responsibilities
   - Proper use of enums for model types and game states
   - Comprehensive imports handling for OpenAI API changes
   - Error handling with retry logic (tenacity)

6. **Comprehensive Test Coverage**
   - Extensive model coverage (5 different models)
   - Diverse game variations (5+ game types)
   - Demographic representation (50+ persona variants)
   - Both single-round and multi-round experiments

---

## What Hasn't Worked / Known Limitations

### ⚠️ Limitations & Challenges

1. **Model Evolution & API Changes**
   - OpenAI API has changed versions; code may need updates for latest models
   - Legacy models (davinci-003) deprecated; results are archived but not reproducible
   - Token limits and pricing changes over time
   - Some older Hugging Face models may have compatibility issues

2. **Performance Variability**
   - Open-source models (Llama-2, Vicuna) show higher variance in trust behavior
   - Model output sometimes requires fallback handling despite structured prompts
   - Token limit constraints on some 16k variants
   - Long chains of reasoning can exceed context windows

3. **Incomplete Documentation**
   - No CLAUDE.md file existed (now being created)
   - Limited inline code comments explaining complex BDI logic
   - No developer guide for extending to new game types
   - Prompt engineering rationale not fully documented

4. **Scalability Constraints**
   - Demo infrastructure depends on Hugging Face Spaces availability
   - No CI/CD pipeline for automated testing
   - Manual result organization and file management
   - No automated comparison/analysis scripts

5. **Research Interpretation**
   - Behavioral alignment ≠ true understanding; agents may be pattern-matching
   - Demographic persona prompts may introduce biases
   - Limited analysis of when/why agents fail to show expected trust behavior
   - Small sample size for some persona-model combinations

6. **Technical Debt**
   - Some experimental code is exploratory rather than production-quality
   - No unit tests for core game logic
   - Result files organized manually rather than database
   - No version control for experimental parameters

---

## What's Next / Future Work

### 🔄 Recommended Next Steps

#### High Priority (Core Functionality)
1. **Update CLAUDE.md** ✓ (In Progress)
   - Comprehensive project documentation
   - Developer onboarding guide
   - Future work roadmap

2. **Modernize API Integration**
   - Update to latest OpenAI API (v1.0+) if not current
   - Add support for GPT-4 Turbo and GPT-4o models
   - Update Hugging Face transformer versions
   - Add graceful fallbacks for deprecated endpoints

3. **Add Unit Tests & CI/CD**
   - Unit tests for game logic and output parsing
   - Integration tests for full experiment runs
   - GitHub Actions workflow for automated testing
   - Pre-commit hooks for code quality checks

#### Medium Priority (Robustness)
4. **Improve Code Documentation**
   - Add docstrings to core functions
   - Explain BDI modeling approach in comments
   - Document prompt engineering decisions
   - Create developer guide for adding new games

5. **Enhance Result Analysis**
   - Create automated comparison scripts for models/personas
   - Build statistical analysis pipeline
   - Generate visualization dashboards
   - Create result summarization tools

6. **Extend Game Coverage**
   - Implementation guide for new game types
   - Public/Goods game variant
   - Ultimatum game with varied ratios
   - Sequential vs. simultaneous choice variants

#### Lower Priority (Nice-to-Have)
7. **Improve Demo Infrastructure**
   - Add experiment parameter adjustment in UI
   - Real-time result visualization
   - Download results as CSV/JSON
   - Comparison view for different models

8. **Research Extensions**
   - Analyze when/why trust behavior fails
   - Study impact of prompt injection/adversarial inputs
   - Investigate cultural variations in trust simulation
   - Compare with human behavioral economics findings

9. **Community Engagement**
   - Create tutorial notebooks for researchers
   - Add contributing guidelines
   - Build leaderboard for model performance
   - Enable community-submitted persona profiles

---

## Current Codebase Status

### Project Structure
```
agent-trust/
├── README.md                          # Main documentation
├── CLAUDE.md                          # This file (developer guide)
├── pyproject.toml                     # Poetry config
├── requirements.txt                   # Pip dependencies
├── environment.yaml                   # Conda environment
├── image/                             # Logos & framework diagrams
├── agent_trust/
│   ├── all_game_person.py            # Main experiment orchestrator
│   ├── repeated_demo.py              # Repeated games web interface
│   ├── no_repeated_demo.py           # Single-round games web interface
│   ├── multi_round_person.py         # Multi-round game logic
│   ├── exp_model_class.py            # Model type definitions
│   ├── function_calls.py             # OpenAI schemas
│   ├── structure_output.py           # Output extraction
│   ├── prompt/                       # Game prompts (JSON)
│   ├── game_tree/                    # Game visualizations (PNG)
│   ├── No repeated res/              # Non-repeated experiment results
│   └── repeated res/                 # Repeated experiment results
```

### Key Files Reference

| File | Purpose | Status |
|------|---------|--------|
| `all_game_person.py` | Experiment runner | ✅ Stable |
| `repeated_demo.py` | Interactive repeated games | ✅ Working |
| `no_repeated_demo.py` | Interactive single-round games | ✅ Working |
| `multi_round_person.py` | Multi-turn game logic | ✅ Stable |
| `exp_model_class.py` | Model enum definitions | ✅ Current |
| `function_calls.py` | OpenAI function schemas | ⚠️ May need updates |
| `structure_output.py` | Output parsing | ✅ Working |
| Prompts (JSON) | Game descriptions | ✅ Reproducible |
| Results folders | Experiment outputs | ✅ Archived |

### Technology Stack

**Core**: Python 3.10, Poetry, Conda
**LLMs**: OpenAI API (GPT-3.5, GPT-4), Hugging Face Transformers
**Web**: Gradio, FastChat
**Data**: Pandas, NumPy, Pydantic, JSON
**Utilities**: Tenacity (retries), Tiktoken (tokens), Instructor (structured output)

---

## Development Guidelines

### For Contributors

1. **Setting Up Development Environment**
   ```bash
   git clone https://github.com/camel-ai/agent-trust.git
   cd agent-trust
   conda env create -f environment.yaml
   # OR
   pip install -r requirements.txt
   ```

2. **Running Existing Code**
   ```bash
   # Non-repeated games demo
   python agent_trust/no_repeated_demo.py

   # Repeated games demo
   python agent_trust/repeated_demo.py

   # Full experiment (requires OpenAI API key)
   # Edit all_game_person.py with desired models and run
   python agent_trust/all_game_person.py
   ```

3. **Adding a New Game Type**
   - Create game prompt JSON in `agent_trust/prompt/`
   - Define function schema in `function_calls.py`
   - Add logic to main experiment loop in `all_game_person.py`
   - Add game to demo in `no_repeated_demo.py` or `repeated_demo.py`
   - Run experiment and collect results

4. **Adding Support for New Models**
   - Add model enum to `exp_model_class.py`
   - Update API calls in main experiment logic
   - Test output parsing in `structure_output.py`
   - Collect baseline results
   - Add to model comparison analysis

5. **Running Experiments Locally**
   - Set `OPENAI_API_KEY` environment variable
   - Modify `model_list` in `all_game_person.py` as needed
   - Adjust `persona_list` for demographic focus
   - Results save to `agent_trust/No repeated res/` or similar
   - Monitor token usage for cost control

### Code Standards
- Use type hints where possible
- Add docstrings for new functions
- Follow existing naming conventions (snake_case)
- Test with at least one model before committing
- Document any prompt engineering changes

---

## References & Resources

- **Paper**: [arXiv:2402.04559](https://arxiv.org/abs/2402.04559)
- **Website**: [agent-trust.camel-ai.org](https://agent-trust.camel-ai.org)
- **Online Demos**:
  - [Trust Game](https://huggingface.co/spaces/camel-ai/agent-trust-Trust-Game-Demo)
  - [Repeated Trust Game](https://huggingface.co/spaces/camel-ai/agent-trust-Repeated-trust-game-Demo)
- **CAMEL Framework**: [github.com/camel-ai/camel](https://github.com/camel-ai/camel)
- **FastChat**: [github.com/lm-sys/FastChat](https://github.com/lm-sys/FastChat)

---

## Citation

If you use this code or data, please cite the original paper:

```bibtex
@inproceedings{
  xie2024canllm,
  title={Can Large Language Model Agents Simulate Human Trust Behavior?},
  author={Chengxing Xie and Canyu Chen and Feiran Jia and Ziyu Ye and Shiyang Lai and Kai Shu and Jindong Gu and Adel Bibi and Ziniu Hu and David Jurgens and James Evans and Philip Torr and Bernard Ghanem and Guohao Li},
  booktitle={The Thirty-eighth Annual Conference on Neural Information Processing Systems},
  year={2024},
  url={https://openreview.net/forum?id=CeOwahuQic}
}
```

---

**Document Version**: 1.0
**Last Updated**: November 16, 2025
**Maintainer**: Development Team
**Status**: Active Project - Stable Release
