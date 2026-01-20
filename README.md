# 🧠 LLaMa Prompts

**The Prompt Engineering Operating System — built for 2026 and beyond.**  
LLaMa Prompts turns vague ideas into structured, production-ready prompts using a modular, mode-based system.

> 🛠️ Built by [All Fill Inc]  
> 🔧 Maintained by: **DelcoBob**

---

## 📌 What Is LLaMa Prompts?

LLaMa Prompts is a **PromptOps framework** that helps you:
- Build prompts from scratch
- Generate reusable Markdown templates
- Critique and improve existing prompts
- Control prompt tone, structure, and output format
- Handle **text, image, and mixed input types**

It works as a system-level GPT or agent that understands structured modes, configurations, and state tracking — all designed for power users and prompt engineers.

---

## 🧠 Core Modes

| Mode | Command | Purpose |
|------|---------|---------|
| `build` | `build: prompt to explain X` | Create a structured, usable prompt |
| `template` | `template: reusable prompt for Y` | Output Markdown templates with placeholders |
| `critique` | `critique: this is too vague` | Score and improve an existing prompt |
| `config` | `config: tone=formal` | Modify output tone, format, length, and more |

---

## ⚙️ Config Options

Configure how prompts are generated using `config:` commands.

| Key | Options | Description |
|-----|---------|-------------|
| `tone` | formal, friendly, neutral | Output tone |
| `format` | markdown, json, plaintext | Output structure |
| `length` | short, medium, detailed | Verbosity level |
| `structured_output` | true / false | Adds JSON schema blocks |
| `input_type` | text, image, mixed | Enables multimodal input |
| `output_binding` | description, classification, extraction | Sets model intent for visual input |
| `image_focus` | objects, text, layout, details | What to analyze in the image |

---

## 🚀 Quickstart Examples

```bash
# Build a clean, goal-focused prompt
build: create a prompt that helps students summarize textbook chapters

# Make a reusable prompt template
template: generate a prompt for marketing product launches

# Apply configuration globally
config: tone=formal, format=markdown, length=short

# Improve an unclear prompt
critique: This prompt doesn’t give enough instruction
