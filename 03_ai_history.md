# AI History: Intelligence by Design vs. Intelligence by Learning vs. Intelligence by Evolution

## Executive Summary

This document traces the historical development of artificial intelligence through three distinct methodological epochs: **Intelligence by Design** (human-engineered rules), **Intelligence by Learning** (data-driven neural networks), and the emerging **Intelligence by Evolution** (self-modifying systems). Each moment in AI history is tagged according to which paradigm it represents.

---

## Legend

| Tag | Meaning |
|-----|---------|
| 🔧 **Design** | Intelligence by Design—human-engineered rules, symbols, expert knowledge |
| 📊 **Learning** | Intelligence by Learning—data-driven training, neural networks, statistical learning |
| 🧬 **Evolution** | Intelligence by Evolution—self-modifying systems, evolutionary algorithms |
| 🔄 **Hybrid** | Combination of multiple paradigms |

---

## Part I: Intelligence by Design (1950s–2010s)

### 1950: Turing Test
**Tag**: 🔧 Design
**Event**: Alan Turing proposes the "Imitation Game" in "Computing Machinery and Intelligence"
**Significance**: Established the foundational test for machine intelligence; framed intelligence as behavior模仿 rather than internal mechanism

### 1956: Dartmouth Conference
**Tag**: 🔧 Design
**Event**: Dartmouth Summer Research Project on Artificial Intelligence
**Significance**: Coined the term "Artificial Intelligence"; assembled founding researchers (McCarthy, Minsky, Shannon, Samuel)
**Key outcome**: Optimism that AI could solve any intellectual problem through explicit rules

### 1957: Perceptron (Frank Rosenblatt)
**Tag**: 🔧 Design
**Event**: First perceptron demonstrated
**Significance**: Early attempt at neural-style computation, but fundamentally limited (single layer, no backpropagation)
**Note**: While it used "neural" concepts, it was hardcoded weights—still design paradigm

### 1959: Samuel's Checkers Program
**Tag**: 🔧 Design
**Event**: Arthur Samuel's checkers program published
**Significance**: First self-learning program; used "rote learning" to store board positions
**Key insight**: Demonstrated that machines could learn from experience, but within design-specified bounds

### 1966: ELIZA (Joseph Weizenbaum)
**Tag**: 🔧 Design
**Event**: ELIZA chatbot created at MIT
**Significance**: Demonstrated that simple pattern-matching could create illusion of understanding
**Caution**: Weizenbaum later warned against over-attributing intelligence to such systems

### 1969: Shakey the Robot
**Tag**: 🔧 Design
**Event**: SRI International builds first mobile robot with perception and planning
**Significance**: First integration of perception, planning, and action in a single system

### 1972: PROLOG
**Tag**: 🔧 Design
**Event**: Alain Colmerauer creates PROLOG
**Significance**: Declarative logic programming language for AI; represented knowledge as rules

### 1975: Meta- Dendral
**Tag**: 🔧 Design
**Event**: Expert system for chemical analysis developed at Stanford
**Significance**: First successful knowledge-based AI system; extracted rules from data but still operated within designed framework

### 1980: MYCIN
**Tag**: 🔧 Design
**Event**: Medical diagnosis expert system at Stanford
**Significance**: Demonstrated expert systems could match human performance in narrow domains
**Architecture**: Rule-based with certainty factors—pure design paradigm

### 1986: Backpropagation Popularized
**Tag**: 📊 Learning (hybrid)
**Event**: Rumelhart, Hinton, Williams publish backpropagation learning algorithm
**Significance**: Made multilayer neural networks trainable; bridged design (architecture) with learning (weights)
**Note**: Enabled transition from pure design toward learning paradigm

### 1988: Connectionist Models
**Tag**: 📊 Learning
**Event**: Rumelhart and McClelland's "Parallel Distributed Processing"
**Significance**: Established connectionism as alternative to symbolic AI
**Core idea**: Intelligence emerges from simple units and their connections

### 1991: Deep Blue Defeats Kasparov
**Tag**: 🔧 Design
**Event**: IBM's Deep Blue defeats world chess champion
**Significance**: Demonstrated AI could exceed human champion in defined domain
**Architecture**: Deep blue used brute-force search with handcrafted evaluation functions—no learning from games

### 1995: Support Vector Machines
**Tag**: 📊 Learning
**Event**: Vapnik publishes SVM theory
**Significance**: Provided theoretically grounded classification method; dominated ML through 2000s

### 1997: Long Short-Term Memory (LSTM)
**Tag**: 📊 Learning
**Event**: Hochreiter and Schmidhuber propose LSTM
**Significance**: Solved vanishing gradient problem in RNNs; enabled learning long-range dependencies

### 1998: The Agent Architecture
**Tag**: 🔧 Design
**Event**: Russell and Norvig publish "Artificial Intelligence: A Modern Approach"
**Significance**: Defined agent-based AI architecture (perceive → reason → act)
**Framing**: Still fundamentally design-centric—"intelligent agent" as engineered system

### 2003: Deep Belief Networks
**Tag**: 📊 Learning
**Event**: Hinton introduces greedy layer-wise pretraining
**Significance**: First effective training of deep neural networks
**Bridge**: Connected learning to deeper architectures

---

## Part II: Intelligence by Learning (2010s–Present)

### 2012: AlexNet (ImageNet)
**Tag**: 📊 Learning
**Event**: Krizhevsky, Sutskever, Hinton win ImageNet with deep CNN
**Significance**: Sparked deep learning revolution; 15.3% error vs 26% previous best
**Key insight**: Scale (GPU + data) + architecture + learning = breakthrough

### 2014: Generative Adversarial Networks
**Tag**: 📊 Learning
**Event**: Goodfellow introduces GANs
**Significance**: Novel adversarial training paradigm; enabled realistic image synthesis

### 2014: Sequence-to-Sequence Learning
**Tag**: 📊 Learning
**Event**: Sutskever et al. apply seq2seq to machine translation
**Significance**: Established end-to-end neural approach to sequence tasks

### 2015: Deep Residual Networks
**Tag**: 📊 Learning
**Event**: He et al. introduce ResNet (152 layers)
**Significance**: Solved degradation problem; enabled much deeper networks
**Architecture**: Skip connections—still human-designed, but learned features

### 2016: AlphaGo Defeats Lee Sedol
**Tag**: 🔄 Hybrid (Design + Learning)
**Event**: DeepMind's AlphaGo beats world champion
**Significance**: Combined Monte Carlo tree search (design) with deep learning (learning)
**Key innovation**: Learned from human games + self-play (but within designed framework)

### 2017: Transformer Architecture
**Tag**: 📊 Learning
**Event**: Vaswani et al. introduce "Attention Is All You Need"
**Significance**: Established dominant architecture for NLP; enabled scaling

### 2018: BERT
**Tag**: 📊 Learning
**Event**: Google releases BERT
**Significance**: Pre-training + fine-tuning paradigm; democratized language understanding

### 2019: GPT-2 Release
**Tag**: 📊 Learning
**Event**: OpenAI releases GPT-2 (1.5B parameters)
**Significance**: Demonstrated emergent capabilities at scale; raised questions about risks

### 2020: GPT-3
**Tag**: 📊 Learning
**Event**: OpenAI releases GPT-3 (175B parameters)
**Significance**: First foundation model showing zero-shot and few-shot learning
**Key property**: Capabilities emerged from scale, not explicit design

### 2021: Codex and Code Generation
**Tag**: 📊 Learning
**Event**: OpenAI releases Codex (code-davinci-002)
**Significance**: First large-scale code generation from natural language

### 2022: Diffusion Models Rise
**Tag**: 📊 Learning
**Event**: Stable Diffusion, DALL-E 2, Midjourney democratize image generation
**Significance**: Shifted generative AI from GANs to diffusion; massive cultural impact

### 2023: GPT-4
**Tag**: 📊 Learning
**Event**: OpenAI releases GPT-4 (multimodal)
**Significance**: State-of-the-art across benchmarks; emergent reasoning capabilities

### 2023: LLM Agent Development
**Tag**: 📊 Learning + 🔧 Design
**Event**: AutoGPT, AgentGPT, BabyAGI projects emerge
**Significance**: LLMs combined with tool use and memory systems—precursor to evolution

### 2024: LLMs as Agents
**Tag**: 📊 Learning + 🔧 Design
**Event**: Claude 3, GPT-4o, Gemini Advanced with agentic capabilities
**Significance**: LLMs gain persistent memory, tool use, multi-step planning

---

## Part III: Intelligence by Evolution (Emerging)

### 2023: LLM Self-Improvement via Self-Reward
**Tag**: 🧬 Evolution
**Event**: "Self-Rewarding Language Models" (Yaacov et al.)
**Significance**: Models can generate their own preference data and improve via DPO
**Key**: The model becomes part of its own training loop

### 2024: EvoAgent and Early Self-Evolution
**Tag**: 🧬 Evolution
**Event**: Various papers on agent self-evolution
**Significance**: Agents that modify their own prompts/instructions to improve

### 2024: Darwin Gödel Machine (DGM)
**Tag**: 🧬 Evolution
**Event**: Zhang et al. publish "Darwin Gödel Machine" (arXiv:2505.22954)
**Significance**: First self-improving system that can modify its own code + architecture using open-ended evolution
**Results**: 20% → 50% on SWE-bench, 14% → 31% on Polyglot
**Key innovation**: Replaced theoretical proofs with empirical validation

### 2025: EvolveR (Self-Evolving LLM Agents)
**Tag**: 🧬 Evolution
**Event**: "Evolver: Self-Evolving LLM Agents through Forward Learning from Experience"
**Significance**: Complete closed-loop lifecycle: collect → distill → retrieve → update

### 2025: FLEX (Forward Learning from Experience)
**Tag**: 🧬 Evolution
**Event**: "FLEX: Continuous Agent Evolution via Forward Learning from Experience"
**Significance**: Gradient-free learning from experience library; 23% improvement on AIME25

### 2025: Group-Evolving Agents (GEA)
**Tag**: 🧬 Evolution
**Event**: "Group-Evolving Agents for Open-Ended Self-Improvement"
**Significance**: Population-based evolution achieving 71% on SWE-bench

### 2025: ASI-Evolve (AI Accelerates AI)
**Tag**: 🧬 Evolution
**Event**: "ASI-Evolve: AI Accelerates AI"
**Significance**: AI-driven discovery across architecture, data, and algorithm design

### 2025: ALITA-G (Self-Evolving Agent Generation)
**Tag**: 🧬 Evolution
**Event**: "ALITA-G: Self-Evolving Generative Agent"
**Significance**: Automatically generates task-specific agent architectures

### 2025: Live-Evo (Online Evolution of Agentic Memory)
**Tag**: 🧬 Evolution
**Event**: "Live-Evo: Online Evolution of Agentic Memory from Continuous Feedback"
**Significance**: First online-evolving memory system for real-time continuous task streams

### 2025: MemEvolve (Meta-Evolution of Agent Memory Systems)
**Tag**: 🧬 Evolution
**Event**: "MemEvolve: Meta-Evolution of Agent Memory Systems"
**Significance**: Jointly evolves agents' experiential knowledge AND their memory architecture

### 2026: Evolvable AI (PNAS Paper)
**Tag**: 🧬 Evolution
**Event**: "Evolvable AI: Threats of a new major transition in evolution" (Schmidt, 2026)
**Significance**: First rigorous academic framework for understanding eAI as major evolutionary transition

### 2026: EVA (Evolving Alignment via Asymmetric Self-Play)
**Tag**: 🧬 Evolution
**Event**: "EVA: Evolving Alignment via Asymmetric Self-Play"
**Significance**: Post-training as infinite game—agents create problems, not just solve them
**Note**: Hybrid—still human-designed architecture but evolutionary training dynamics

---

## Timeline Visualization

```
1950────────────────────────────────────────────────────────────────────2026

███████ Intelligence by Design ████████████│││││││││││││││││││││││││││││││││││││││││││││││││
Dartmouth │ ELIZA │ Expert Systems │ Deep Blue │ IBM Watson

                                      ▓▓▓▓▓▓▓ Intelligence by Learning ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
                              AlexNet │ Transformers │ GPT-3/4 │ Claude │ Gemini

                                                                        ▪▪▪▪ Evolution ▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪
                                                                         DGM │ EvolveR │ GEA │ ASI

Legend: █ Design │ ▓ Learning │ ▪ Evolution
```

---

## Key Observations

### 1. Paradigm Shifts Are Not Instantaneous
- Each epoch has overlaps and transitions
- Design elements persist in learning systems (architectures, loss functions)
- Learning elements now appearing in evolutionary systems (fitness functions, selection)

### 2. The Transition from Learning to Evolution

The transition from Intelligence by Learning to Intelligence by Evolution represents a qualitative shift:

| Aspect | Learning | Evolution |
|--------|----------|-----------|
| **What changes** | Model weights | Weights + Architecture + Goals |
| **Who designs** | Human engineers | System (human guides) |
| **Timescale** | Training (fixed) | Continuous (ongoing) |
| **Adaptation** | To distribution | To environment |
| **Control** | Through data/fitness | Through fitness + bounds |

### 3. Accelerating Timeline

- Design paradigm: 60 years to mature
- Learning paradigm: 15 years to dominant
- Evolution paradigm: Already seeing implementations in <5 years from emergence

### 4. The Control Problem Intensifies

As we move right on the timeline:
- Design: Human understands and specifies everything
- Learning: Human specifies data + loss, system learns weights
- Evolution: Human specifies fitness only; system controls everything else

---

## References

- Turing, A. (1950). Computing Machinery and Intelligence
- Rosenblatt, F. (1957). The Perceptron
- Rumelhart, D. (1986). Learning representations by back-propagating errors
- Krizhevsky, A. (2012). ImageNet classification with deep convolutional neural networks
- Vaswani, A. (2017). Attention Is All You Need
- Brown, T. (2020). Language models are few-shot learners
- Schmidt, J. (2026). Evolvable AI: Threats of a new major transition in evolution. PNAS.
- Zhang, J. (2025). Darwin Gödel Machine. arXiv:2505.22954.
- Ye, Z. (2025). Evolver. arXiv:2510.16079.