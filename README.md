# PetFinder AI Matchmaker MVP

An interactive, high-performance, and lightweight **Dual-Agent AI Matchmaking Engine** designed to evaluate unstructured owner lifestyle profiles and match them with optimal companion breeds.

https://devkindness01-28864.bubbleapps.io/version-test
---

## Executive Overview

Traditional pet matching relies on rigid, rule-based quizzes that fail to capture the qualitative reality of an owner’s household. This MVP demonstrates a modern alternative: combining an intuitive **no-code frontend (Bubble.io)** with a **high-throughput LLM pipeline (grok AI / OpenAI API)**.

By employing native JSON validation techniques and robust input-sanitization workflows, this architecture outputs structured data directly into the client UI with sub-second latencies—all without relying on heavy, fragile third-party RegEx plugins.

---

## Core Architecture & Data Pipeline

The application processes unstructured text data through a structured pipeline to ensure high API safety, flawless JSON decoding, and rapid UI state rendering:

```
[4-Step UI Wizard] ──> [Bubble Input Sanitization] ──> [Agent 1: Gatekeeper (Validation)]
                                                                  │
                                                        (If Valid Payload)
                                                                  ▼
[Rendered UI Repeating Group] <── [Native JSON Parsing] <── [Agent 2: Matchmaker (GPT-4o)]

```

### 1. Interactive 4-Step UI Wizard

Reduces cognitive load by collecting user information across four distinct vectors:

* **Step 1: Home & Environment** (e.g., house vs. apartment, yard size, other pets)
* **Step 2: Lifestyle & Schedule** (e.g., activity levels, hours home alone, working routines)
* **Step 3: Preferences** (e.g., size preferences, shedding, energy levels)
* **Step 4: Strict Dealbreakers** (e.g., allergies, prey drive, child friendliness)

### 2. Native Input Defense

The "Submit" trigger is visually and functionally deactivated using Bubble’s native properties until all inputs pass basic non-empty validation rules, ensuring no empty or corrupt payloads are dispatched to the model gateway.

### 3. Quote-Scrubbing Workflow Pipeline

> **Engineering Challenge Solved:** Unstructured text fields are prone to user-entered double quotation marks (`"`), which corrupt standard JSON payloads and cause `HTTP 400 Bad Request` unmarshalling failures.
> **Solution:** Designed a Bubble native `:find and replace` workflow pipeline that dynamically scrubs syntax-breaking quotes and backslashes directly at the trigger state before compiling the final API body.

---

## API Configuration & Structured JSON Integration

To bypass the need for external parsing plugins, the API connector is configured to enforce **JSON Mode**. By utilizing strict schema instruction sets inside the system prompt and supplying `"response_format": { "type": "json_object" }`, the system guarantees native structural integrity.

### API Payload Schema Template

```json
{
  "model": "grok-4-3",
  "stream": false,
  "input": [
    {
      "role": "user",
      "content": [
        {
          "type": "input_text",
          "text": "You are Pawfect AI, a pet matchmaker. Home Environment: <step1_text>, Lifestyle/Schedule: <step2_text>, Personal Preference: <step3_text>, Dealbreakers: <step4_text>."
        }
      ]
    }
  ],
  "text": {
    "format": {
      "type": "json_schema",
      "name": "pet_response",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {
          "breed1_name": { "type": "string" },
          "breed1_reason": { "type": "string" },
          "breed1_score": { "type": "string" },
          "breed2_name": { "type": "string" },
          "breed2_reason": { "type": "string" },
          "breed2_score": { "type": "string" },
          "breed3_name": { "type": "string" },
          "breed3_reason": { "type": "string" },
          "breed3_score": { "type": "string" }
        },
        "required": [
          "breed1_name", "breed1_reason", "breed1_score",
          "breed2_name", "breed2_reason", "breed2_score",
          "breed3_name", "breed3_reason", "breed3_score"
        ],
        "additionalProperties": false
      }
    }
  }
}


```

### Direct Bubble UI Mapping

During API initialization, Bubble inspects this payload response structure and dynamically establishes a custom database data type: `'s breeds`.

This eliminates the need for string manipulation plugins. Inside the frontend **Repeating Group**, elements are linked cleanly using native dynamic expressions:

* **Breed Name:** `Current cell's breed's name`
* **Match Score:** `Current cell's breed's score%`
* **Match Reasoning:** `Current cell's breed's reason`

---

## MVP Performance & System Realities

| Component | Current State (MVP) | Operational Constraint |
| --- | --- | --- |
| **Model & Speed** | Sub-second inference latency (350–600ms) utilizing Groq's LPU Llama-3.1-8B model during early prototyping. | 8B parameter models occasionally display reduced reasoning depth and lack comprehensive breed behavioral profiles. |
| **Format Safety** | High structure compliance utilizing system-prompt enforcement and JSON constraint parameters. | Structural parsing crashes can occur if the upstream model violates the output JSON schema during edge cases. |
| **Payload Integrity** | Strips double quotes natively in the client-side Bubble workflow. | Does not block complex prompt injections or multi-line script insertions. |
| **Data Freshness** | Synthesizes matches from the static base training knowledge of the selected model. | Unable to dynamically match prospective owners with live, real-time local shelter inventories. |

---

## Enterprise Scaling Roadmap

To move this system to high-availability production for PawLenx, the following architectural enhancements are planned:

### 1. Transition to High-Parameter Model Architectures (GPT-4o)

Replacing the lightweight Llama prototype models with **OpenAI's GPT-4o**. This transition will significantly improve complex reasoning depth, support multi-modal operations (e.g., verifying home yards through user-uploaded images), and enforce bulletproof JSON schema structures under heavy production loads.

### 2. Semantic Search Integration (RAG Pipeline)

Rather than allowing the LLM to hallucinate matches from pre-trained knowledge, the model will output a set of user lifestyle query vectors. These vectors will trigger a semantic search within a vector database (e.g., **Pinecone** or **Qdrant**) to query live, verified shelter registers and active breeder SQL inventories in real time.
