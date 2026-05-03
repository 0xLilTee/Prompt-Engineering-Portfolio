# Model Output Examples (Multi-Domain)

## 1. Technical Reasoning (Smart Contract Analysis)

### Prompt (Engineered)

Analyze the Solidity contract below.
Identify only **provable vulnerabilities**, explain the reasoning step-by-step, and assign a confidence level.
If uncertain, explicitly state it.

### Output

* Vulnerability: Reentrancy
* Location: withdraw(uint256 amount)
* Reasoning:

  1. Function sends ETH using `.call()`
  2. External call occurs before state update
  3. Attacker can recursively re-enter withdraw()
* Confidence: High
* Mitigation: Apply Checks-Effects-Interactions pattern

---

## 2. Educational (Adaptive Teaching)

### Prompt (Engineered)

Explain blockchain to:

* a 10-year-old
* a university student
* a software engineer

Keep each explanation under 80 words and adjust depth accordingly.

### Output

**For a 10-year-old:**
A blockchain is like a shared notebook that everyone can see. Once something is written, no one can secretly erase it, so it stays honest.

**For a university student:**
Blockchain is a distributed ledger where transactions are recorded across multiple nodes, ensuring transparency and immutability without a central authority.

**For a software engineer:**
Blockchain is a decentralized append-only data structure secured via cryptographic hashing and consensus mechanisms, ensuring tamper resistance and trustless verification.

---

## 3. Structured Output + Constraints

### Prompt (Engineered)

Extract key insights from the text below and return output in strict JSON format:

* summary (max 30 words)
* key_points (exactly 3 items)
* confidence (Low/Medium/High)

Do not include any text outside JSON.

### Output

{
"summary": "AI improves efficiency and decision-making across industries.",
"key_points": [
"Automates repetitive tasks",
"Enhances data-driven decisions",
"Scales operations efficiently"
],
"confidence": "High"
}

---

## 4. Ambiguity Handling (Critical Thinking)

### Prompt (Engineered)

A user asks: "Why is my code not working?"

Respond by:

1. Identifying missing context
2. Asking clarifying questions
3. Providing possible general causes

### Output

* Missing Context:
  The question lacks code, error messages, and environment details.

* Clarifying Questions:

  * What language are you using?
  * What error message are you seeing?
  * What is the expected vs actual behavior?

* Possible Causes:

  * Syntax errors
  * Incorrect logic
  * Dependency/configuration issues

---

## 5. Prompt Optimization (Meta Skill)

### Prompt (Engineered)

Improve the following weak prompt and explain your reasoning as a skilled prompt engineer:

"Write something about AI"

### Output

* Issues Identified:

  * Too vague
  * No audience
  * No structure or constraints

* Improved Prompt:
  "Write a 150-word explanation of artificial intelligence for beginners, including one real-world example and avoiding technical jargon."

* Reasoning:
  Adds clarity, audience targeting, and constraints, resulting in more useful and predictable output.

---

## Key Insight

These examples demonstrate:

* Multi-step reasoning
* Controlled output structure
* Adaptability across domains
* Handling ambiguity and incomplete inputs
* Ability to **teach prompt improvement**, not just use prompts
