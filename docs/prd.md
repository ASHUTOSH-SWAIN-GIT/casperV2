# State Layer PRD

## Overview

The State Layer is the foundational component of the Infra Harness.

It acts as the single source of truth for the agent during task execution.

Every component in the harness interacts with the State Layer either by reading information from it or writing information to it.

The State Layer is responsible for maintaining the agent's current mission, discovered knowledge, executed actions, and understanding of the environment.

---

# Problem Statement

Agent systems often rely heavily on conversation history as their primary memory mechanism.

As tasks become longer and more complex, this approach leads to:

* Loss of context
* Repeated actions
* Poor decision making
* Increased token usage
* Difficult debugging

The Infra Harness requires a structured state management system that can persist information across multiple execution steps while remaining independent of the underlying model.

---

# Goals

The State Layer must:

* Maintain the current mission of the agent.
* Store knowledge discovered during execution.
* Track all actions performed by the agent.
* Maintain a representation of the current environment.
* Provide a structured interface for other layers.
* Serve as the source of truth for context generation.
* Support future extensions such as memory, planning, and evaluation.

---

# Non Goals

The State Layer will not:

* Perform planning.
* Execute tools.
* Generate prompts.
* Communicate with language models.
* Store embeddings.
* Implement long-term memory.
* Handle permissions or security decisions.

---

# Core Responsibilities

The State Layer is responsible for answering four questions:

## 1. What am I trying to accomplish?

Mission Management

## 2. What do I currently know?

Knowledge Management

## 3. What have I already done?

Activity Tracking

## 4. What does the environment currently look like?

Environment Representation

---

# Architecture

```text
                    STATE
                       │
     ┌─────────────────┼─────────────────┐
     │                 │                 │
     ▼                 ▼                 ▼

  Mission         Knowledge         Activity
                       │
                       ▼
                 Environment
```

---

# Mission Domain

Mission represents the objective currently being pursued by the agent.

Examples:

* Investigate checkout outage
* Diagnose high latency
* Analyze failed deployment

Responsibilities:

* Store current goal
* Store current task
* Store execution status
* Track overall progress

---

# Knowledge Domain

Knowledge contains facts learned during execution.

Examples:

* Checkout pod is unhealthy
* Database connection timeout detected
* CPU utilization is normal

Characteristics:

* Derived from observations
* Derived from tool outputs
* Derived from user input
* Continuously updated

Knowledge is the most important part of the State Layer.

---

# Activity Domain

Activity represents actions performed by the agent.

Examples:

* Retrieved pod status
* Collected logs
* Queried Prometheus metrics

Responsibilities:

* Track execution history
* Prevent duplicate actions
* Provide auditability
* Support future debugging workflows

---

# Environment Domain

Environment represents the agent's understanding of the infrastructure landscape.

Examples:

* Cluster information
* Namespace information
* Service information
* Deployment information

Responsibilities:

* Store infrastructure snapshots
* Provide environmental context
* Support infrastructure reasoning

Environment differs from Knowledge.

Environment describes the world.

Knowledge describes conclusions about the world.

---

# State Ownership Rules

The State Layer owns all execution data.

No other layer should maintain independent copies of:

* Goals
* Observations
* Actions
* Environment information

All components must interact through the State Layer.

---

# Data Flow

```text
User Input
     │
     ▼
 Mission Updated

Tool Execution
     │
     ▼
 Activity Updated

Tool Result
     │
     ▼
 Knowledge Updated

Environment Scan
     │
     ▼
 Environment Updated
```

---

# Dependencies

The State Layer has no dependencies on:

* Models
* Tool systems
* Memory systems
* Planning systems
* RAG systems

The State Layer should remain independent and reusable.

---

# Success Criteria

The State Layer is considered complete when it can:

* Store and retrieve mission information.
* Store discovered knowledge.
* Track agent activities.
* Represent environment state.
* Act as the single source of truth for the harness.
* Support future integration with planning, memory, and evaluation layers.

---

# Future Extensions

Future versions may add:

* Event sourcing
* State snapshots
* State persistence
* State versioning
* Distributed state synchronization
* Knowledge graph integration
* Incident memory integration

These features are outside the scope of V1.

---

# Guiding Principle

The State Layer is not a memory system.

The State Layer is the agent's current operational reality.

Everything the agent knows about its mission, actions, discoveries, and environment must exist inside the State Layer.
