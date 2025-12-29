# Agent Programming Manifesto
## Agent Programming Manifesto

> **Not object-oriented programming, but agent-oriented programming.**

## Languages

- [English](README.md)
- [中文](docs/zh/README.md)
- [Español](docs/es/README.md)
- [Français](docs/fr/README.md)
- [Deutsch](docs/de/README.md)
- [日本語](docs/ja/README.md)

---

## Article 1: Goal-first, not process-first

### Old World (OOP)
- I tell you every step how to do it

### New World (Agent)
- I only tell you "what to do"

**Core Transformation:**
- Process is no longer the core of code
- Goal becomes the first-class citizen
- Code changes from "describing steps" to "constraining space"

> Writing code is no longer writing process, but writing "goal + boundary".

---

## Article 2: Uncertainty is not a Bug, but a system feature

### Old World
- Same input → must same output
- Inconsistency = error

### Agent World
- Same input → possibly different paths
- Output is distribution, not value

**Engineering paradigm changes accordingly:**
- Testing is no longer `assert ==`
- But **whether it satisfies constraints**

> Stability comes from feedback, not certainty.

---

## Article 3: Decision migrates from caller to system internal

### In OOP
```javascript
user.sendEmail()
```

### In Agent System
```
Goal: notify user
Judgment: does it need to send email?
Choice: email / push / do nothing
```

**Key Changes:**
- Methods are no longer "called"
- Behavior is autonomously triggered by Agent
- Control shifts from developer → system

> You no longer command the program, you train a decision-maker.

---

## Article 4: Prompt is the new interface (New API)

In Agent programming:
- **Prompt ≠ copy**
- **Prompt = behavior interface + worldview injection**

### Prompt determines:
- Capability boundaries
- Style consistency
- Decision tendencies

> Prompt is the Agent's "personality + constitution".

---

## Article 5: Tools are not functions, they are "action capabilities"

### Old World
```javascript
fetchData()
```

### Agent World
```
I can search
I can calculate
I can write files
```

### Tool is:
- Agent's "limbs"
- Extension of capabilities
- Can be reasoned, chosen, combined

> Functions are only called, tools are "decided to use".

---

## Article 6: System is loop, not call stack

### Core structure is no longer:
```
call → return
```

### But:
```
Observe → Think → Act → Observe
```

**Features:**
- No "endpoint function"
- Only convergence conditions
- Program thinks while "running"

> Program first has "process awareness".

---

## Article 7: Failure is information, not termination

### In Agent system:
- Call failure ≠ crash
- Poor output ≠ stop

### Failure becomes:
- New observation
- Basis for re-planning

> Errors are consumed by the system, not thrown.

---

## Article 8: Software begins to have "personality"

### When you add to Agent:
- Long-term memory
- Preferences
- Strategies
- Value functions

### You get not a program, but:
**A continuously evolving entity**

That's why:
> Two Agents, even using the same model, behavior will gradually diverge

---

## Article 9: Agent does not replace code, Agent sits on top of code

### Very important article:
- **Agent ≠ omnipotent**
- Deterministic systems are still important
- OOP is still infrastructure

### Agent is:
- Intent layer / Decision layer / Orchestration layer

> Code handles "reliability", Agent handles "intelligence".

---

## Article 10: Future software is multi-agent system

Single Agent is just the beginning.

### The true form is:
- Multi-Agent collaboration
- Clear division of labor
- Mutual verification

### Like:
- One responsible for planning
- One for execution
- One for auditing
- One for error correction

> Software evolves from program to society.

---

## Final Manifesto

### We no longer write execution steps, but design decision spaces.

### Not object-oriented programming, but agent-oriented programming.