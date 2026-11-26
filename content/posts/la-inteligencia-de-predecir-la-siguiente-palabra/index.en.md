---
title: "The intelligence of predicting the next word"
date: 2026-11-26
draft: true
math: true
tags:
  - "LLMs"
---

How can a machine that does nothing more than predict the next token solve mathematical problems, write programs, or direct an agent that uses tools? The emergence of reasoning models and agentic systems has revived the objection that intelligence may have shifted from the language model to the software surrounding it.

The central argument of this article is that **language models are still language models. What has changed is the meaning and consequences of the tokens they generate.** The same computational mechanism runs through early LLMs, reasoning models, and many of today's agentic systems.

## 1. Predicting the next word is harder than it sounds

A common criticism of LLMs is that they “just predict the next word.” Tools, reasoning mechanisms, and *harnesses* (the infrastructure that organizes and executes a model's actions) have prompted a further criticism: that the intelligence of these systems really comes from all the software surrounding the LLM.

Yet in many of these systems, the LLM itself decides what to do by generating the tokens that trigger actions. To understand why this matters, we can return to the most basic thing a language model does: generate a sentence.

## 2. A simple example: building a sentence

Imagine that a language model is generating a short story and has written the following:

> To reach the other side of the river without getting wet, Ana decided to…

The model has to choose the next word.

Here are some possible continuations:

Each opening word is grammatically correct. Some, however, are better suited to building a story that stays consistent with the stated goal.

![Choosing a coherent continuation](diagram-01.svg)

To assign a high probability to a word like *look* and a low probability to *swim*, it helps if the model has learned concepts such as water, the physical properties of objects, causal relationships, human goals, and the possible consequences of an action.

Here is the central idea: **the quality of the next-word choice also depends on the possibilities that word opens up for the rest of the sentence, which has yet to be generated.**

This does not mean the model already knows the full sentence or explicitly explores every possible continuation. During training, it can learn internal representations that allow it to anticipate those consequences implicitly. A conventional LLM learns its next-token distribution from observed continuations, without explicitly searching for the best future sentence.

The example makes no claim that the model has a perfect physical representation of the world. It illustrates why learning to predict language well can require picking up regularities that go far beyond grammar.

## 3. The shared mechanism: autoregressive generation

An LLM computes a probability distribution over the next token given the available prefix. In mathematical notation:

$$
P_{\theta}\bigl(t_{n+1} \mid t_1, \ldots, t_n\bigr)
$$

The selected token is appended to the context, and the process repeats. A token need not be a whole word.

Here, θ denotes the neural network's parameters, t₁,…,tₙ the available context, and tₙ₊₁ the next token. The network assigns probabilities to items in its vocabulary, and a decoding procedure selects one of them. Among other options, the procedure can select the most probable token or sample from the distribution.

By the chain rule, the probability of a complete sequence of N tokens decomposes as follows:

$$
P_\theta(t_1,\ldots,t_N)=\prod_{i=1}^{N}P_\theta(t_i\mid t_{<i})
$$

This factorization shows how a series of local decisions defines a distribution over complete sequences. It does not imply that always choosing the most probable token maximizes the probability of the complete sequence, or that maximizing probability amounts to solving a problem correctly.

Autoregressive generation remains fundamental to conventional LLMs, reasoning models, and many agentic systems. What has evolved is what they learn during training, the kinds of sequences they generate, the objective they pursue, and how their outputs are interpreted. The same mechanism can produce an answer, reasoning steps, or a structured tool call.

![The same generative mechanism](diagram-02.svg)

## 4. Reasoning models: from words to solution steps

Suppose a model is solving an equation and reaches a point where it has divided by an expression that might be zero. It can continue the derivation or generate something like “Wait, we need to consider separately the case where the denominator is zero.” The second continuation changes the course of the calculation and can prevent an incorrect solution.

For example, consider the equation:

$$
x(x-2)=0
$$

Dividing both sides by x yields x = 2 but loses the solution x = 0. If the model generates an observation that leads it to reconsider the division, it can recover both cases. Here a linguistic choice has a computational consequence: it changes the strategy for solving the problem.

### Working memory of variable duration

Each generated step expands the context for the next one. The sequence of tokens acts as a workspace, allowing the model to carry out chains of operations of varying length. More tokens can provide more capacity for computation, although they do not guarantee better results.

Each generated token becomes part of the context from which the next one is computed. The model can thus use its own outputs as intermediate information as it continues computing. In a sense, a sequence of neural network inferences becomes a computational process of variable duration, without requiring a separate symbolic reasoning engine.

![Reasoning as working memory](diagram-03.svg)

### Experimental evidence: o1 and DeepSeek-R1-Zero

In September 2024, OpenAI published [Learning to reason with LLMs](https://openai.com/index/learning-to-reason-with-llms/), explaining how o1 learns reasoning and problem-solving strategies through reinforcement learning.

[DeepSeek-R1-Zero](https://arxiv.org/abs/2501.12948) is a particularly interesting case. Starting from a base model, its authors observed behaviors during reinforcement learning such as revisiting lines of reasoning, exploring alternatives, correcting errors, and using more tokens to deliberate. They documented an example in which the word *wait* appears spontaneously as the model reconsiders a solution. It illustrates how a continuation can alter the course of reasoning, without showing that every occurrence of the word is useful.

**Choosing a token can change the course of a line of reasoning.** An external program need not have prescribed each of those steps.

## 5. The fundamental distinction: the generation mechanism and the training objective

Conventional pretraining minimizes the loss for predicting the observed next token:

$$
\mathcal{L}(\theta)=-\sum_{i=1}^{N}\log P_\theta(t_i\mid t_{<i})
$$

The expression gives the negative log-likelihood of the observed tokens in a training sequence. Training supplies the actual prefix and adjusts the parameters to increase the probability of the token that follows it. In practice, the loss is averaged across tokens and examples in the corpus.

In reinforcement learning, we can write the objective in simplified form as:

$$
J(\theta)=\mathbb{E}_{\tau\sim\pi_\theta}[R(\tau)]
$$

Here, τ is a trajectory generated by following the model's policy πθ (a sequence of tokens and, when tools are available, decisions and interactions with the environment), and R(τ) is its reward. The policy over tokens can be expressed using the same autoregressive distribution:

$$
\pi_\theta(t_{n+1}\mid t_{\leq n})=P_\theta(t_{n+1}\mid t_{\leq n})
$$

The reward can depend on the final outcome, such as whether a mathematical solution is correct or a program passes its tests. The learning algorithm must assign some of the credit or blame to earlier decisions. This can reinforce useful intermediate strategies even if nobody provided a human demonstration of those steps.

| Feature | Pretraining | RL for reasoning |
| --- | --- | --- |
| Generation at inference time | Token by token | Token by token |
| Objective | Predict observed text | Maximize expected reward |
| Learning signal | Expected token | Reward |
| Intermediate strategies | Learned from data | Can be discovered and reinforced during training |

These are schematic formulations. Real systems can combine pretraining, supervised fine-tuning, RL, and regularization terms. The inference procedure and the objective used to train the parameters are distinct.

So the model continues to generate the next token, but it is no longer trained solely to reproduce continuations found in human-written text. It can learn to generate sequences that help it reach an objective. **Next-token prediction and optimization over an entire trajectory are compatible.**

## 6. Agentic systems: from generating words to generating actions

Now imagine that instead of writing a story about Ana, the model actually has to help her cross the river and has several tools at its disposal.

> Ana needs to reach the other side without getting wet. She does not know whether there is a bridge nearby.

In this context, checking a map is more relevant than checking the weather or using a calculator. Instead of generating the word *look*, the model can generate a sequence of tokens representing a tool call:

```python
search_map(type="bridge", location=current_position)
```

![From token generation to action](diagram-04.svg)

The *harness* interprets and validates the call, runs the tool, and returns the result to the model's context. If the map shows a bridge nearby, the LLM can generate directions to it. If there is no bridge, it can choose another strategy.

A call usually consists of several tokens arranged in a validated structure. A single magic word would not suffice. When the LLM determines which tool to use, with which parameters, and what to do afterward, part of the control logic resides in the policy the model has learned.

## 7. The LLM as a process controller

From a computational standpoint, the LLM becomes a kind of **general-purpose controller** whose function is to select the next action based on the available context. In a conventional program, a developer can specify the flow in advance with conditionals, loops, and function calls. In an agent, some of these decisions are delegated to the model at runtime.

In [Building effective agents](https://www.anthropic.com/research/building-effective-agents) (December 2024), Anthropic distinguishes between *workflows*, where conventional code defines the flow and the calls to LLMs, and *agents*, where LLMs dynamically direct their own processes and tool use. The distinction is fundamental from a software engineering perspective.

The *harness* provides the execution loop and the infrastructure, while the strategy for solving a particular problem can come from elsewhere. The model still generates tokens, but those tokens can form part of a sentence, a line of reasoning, a programming instruction, or a call that changes the environment.

![An agent's control loop](diagram-05.svg)

The *harness* also contributes functionality. It manages context, memory, permissions, limits, and tools, and it can impose particular sequences of actions. Some control may reside outside the model. When the LLM selects the actions, however, the abilities it needs to choose them well must be encoded at least in part in its parameters, in interaction with the available context.

It would be inaccurate to say that all the intelligence resides exclusively in the LLM. External search, verifiers, memory, and orchestration can substantially contribute to a system's capabilities. We also do not know all the implementation details of current proprietary models. The argument concerns systems with an autoregressive LLM at the center of their decision-making and makes no assumption that every future architecture must follow this paradigm.

## 8. The broader point

We can trace a conceptual continuity across four levels of activity:

- **Generating a sentence** requires choosing words that allow for a coherent continuation.

- **Solving a problem** requires choosing steps that can lead to a solution.

- **Using tools** requires choosing actions that can obtain information or change the environment.

- **Acting as an agent** requires chaining those decisions together to achieve an objective.

The underlying generative mechanism can be the same in every case. What changes is the training, the context, the objective, and what the generated tokens do.

The emergence of reasoning models and AI agents need not mean abandoning the next-token generation paradigm. It expands what that paradigm can compute. Tokens can now represent reasoning steps, decisions, strategies, and actions in the world as well as pieces of text. The model learns to generate them so that the resulting sequence can achieve an objective.

**Predicting the next token and deciding on the next step in a line of reasoning can rely on the same computational mechanism.**

The paradox at the heart of this article is that, to learn to predict the next word correctly in a sufficiently wide range of situations, a model may need to learn far more than language: **how the world works and what consequences our decisions have.**
