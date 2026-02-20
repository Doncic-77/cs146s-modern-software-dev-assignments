# Week 1: Prompt Engineering Fundamentals

## System Prompt vs User Prompt

| Dimension | System Prompt | User Prompt |
|-----------|---------------|-------------|
| **Purpose** | Defines model's role, capabilities, and rules | Provides specific task/question |
| **Analogy** | Employee training manual | Customer's specific request |
| **Change Frequency** | Designed once, reused long-term | Different for each task |
| **Learning Focus** | ✅ **Core of what we're learning** | Mostly fixed in assignments |

**Key Takeaway**: System Prompt determines "how the model should work", while User Prompt is just "what specific task to do".

## Why Assignments Are Designed This Way

All 6 techniques train **how to design System Prompts**:

| Technique | System Prompt's Role | User Prompt |
|-----------|---------------------|-------------|
| **K-shot** | Provides examples to teach the model | Fixed: "httpstatus" |
| **Chain-of-thought** | Requires step-by-step reasoning | Fixed math problem |
| **Self-consistency** | Guides careful reasoning | Fixed word problem |
| **Tool calling** | Specifies JSON output format | Fixed: "Call the tool now" |
| **RAG** | Instructs to use provided documents | Fixed coding task |
| **Reflexion** | Teaches to reflect on errors | Code generation task |

### Real-World Analogy

- **System Prompt** (write once): "You are a professional customer service agent..."
- **User Prompt** (thousands daily): "My shoes don't fit", "How do I get a refund?"

> Learning to write a good System Prompt = Solving a category of problems

## Prompt Engineering vs Model Training

| | Prompt Engineering | Training the Model |
|---|---|---|
| **What Changes** | Input text (prompt) | Model's weight parameters |
| **Cost** | Free, seconds | Expensive, requires GPU |
| **Effect** | Better performance on specific tasks | Entirely new capabilities |

**What we're doing**: Writing effective instructions (System Prompts) to guide the model's behavior. The model itself doesn't change—only the instructions we give it.

## Standard Chat Completions Format

Modern LLM APIs use this message format:

```json
{
  "model": "gpt-4",
  "messages": [
    {"role": "system", "content": "You are an assistant specialized in xxx"},
    {"role": "user", "content": "Specific task"},
    {"role": "assistant", "content": "Model's response"}
  ]
}
```

**Three Roles**:
- **system**: Defines model's identity, capabilities, constraints
- **user**: User's actual input/question  
- **assistant**: Model's response (for multi-turn conversations)

**Supported APIs**: OpenAI, Kimi, Claude, Wenxin Yiyan, Tongyi Qianwen, etc.
