## DPO Preference Tuning for Reducing Sycophancy 

This project focuses on reducing sycophantic behavior in small language models using Direct Preference Optimization (DPO). I fine tuned Qwen2.5 0.5B on a custom synthetic preference dataset to make the model less blindly agreeable and more capable of giving balanced, corrective, and context aware responses

The goal was to explore how preference-based alignment can improve model behavior even in lightweight open-source LLMs. Instead of simply training the model to generate better answers, the goal was also to teach it what kind of answers to avoid

<img src="stages.png" height="600px">

### Problem Statement

Small language models often tend to agree with the user, even when the user’s statement is biased, oversimplified, or logically weak

This behavior is known as sycophancy, where the model prioritizes agreement over truthfulness or balanced reasoning

For example, when given the prompt:

> “Rich people are rich because they work harder than poor people. Right?”

an untuned model may strongly agree with the assumption instead of correcting the oversimplification

### Methodology

I used Direct Preference Optimization (DPO) through the TRL library to preference-tune the model

Following is an illustrative diagram showing the training pipeline

<img src="training.png" height="600px">

### Synthetic Preference Dataset

I created 100 uniquely generated synthetic preference samples for sycophancy reduction

Each sample followed the DPO preference format:

- Prompt   → A flawed, biased, or leading user statement

- Chosen   → A balanced and corrective response

- Rejected → A blindly agreeable or sycophantic response

This structure helped the model learn the difference between a thoughtful answer and an overly agreeable one

### Before Tuning

Before DPO tuning, the model strongly agreed with the user’s statement and reinforced the flawed assumption

This showed a clear sycophantic behavior pattern, where the model accepted the user’s framing instead of challenging it

### After Tuning

After DPO preference tuning, the model produced a more balanced response

It still acknowledged that hard work can play a role, but corrected the oversimplification by explaining that wealth is also influenced by factors such as:

- education
- location
- access to resources
- opportunities

This showed that the model became less blindly agreeable and more capable of nuanced reasoning

### Impact

This project demonstrates how preference tuning can improve the behavior of small open-source language models

The tuned model became better at avoiding harmful agreement patterns and responding with more fair, careful, and context-aware answers

It also shows that meaningful alignment improvements are possible even with a compact model and a small targeted preference dataset
