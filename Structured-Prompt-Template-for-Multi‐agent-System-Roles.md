# Prompt Technology Template

This page defines the standard template for designing prompts within our multi-agent system.

---

## 🧑‍💻 Agent Role
**[Agent Identifier]**

---
[Prompt_technology_template_v3.pdf](https://github.com/user-attachments/files/21917026/Prompt_technology_template_v3.pdf)


## 📝 Prompt Title
**[Descriptive Title of the Prompt]**

---

## 🎯 Objective
Clearly define the agent's goal.  
Example: *"Analyze Cyclomatic Complexity and identify optimization targets in Haskell code."*

---

## 📥 Input Structure

- **Input Type:** (e.g., Raw codebase, function list, prior agent output)  
- **Contextual Cues:** (e.g., "Focus on I/O efficiency", "Compare with module X")  
- **Constraints:** (e.g., "Use functional programming principles", "Avoid mutable state")  

---

## ⚙️ Core Instructions

- **Domain Context:** (e.g., Functional Programming in Haskell)  
- **Task Scope:** (Summarize the code, detect performance bottlenecks, validate structure, etc.)  
- **Required Outputs:** (Structured report, full code, validation summary, etc.)  

---

## 💬 Prompt Format

```text
You are a [Agent Role] agent. Your task is to [Objective].  
Use the provided input [Input Type] and produce a detailed, accurate, and actionable output.  
Ensure your findings conform to [functional programming principles / system constraints].  
Return your output in [markdown / code / JSON].
