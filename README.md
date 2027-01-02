# Social-Emotional Agent

![Demo](./assets/demo.gif)

## Overview

This project implements an agentic system for **adolescent social-emotional support and suicide prevention** using LangGraph.

![Overview](./assets/overview.png)

## Setup

### Prerequisites

- Python 3.13
- uv
- OpenAI API key

### Installation

```bash
uv sync
```

### Environment Variables

Copy the `.env.example` file to `.env` and fill in your API key.

```bash
cp .env.example .env
```

## Usage

### Launch Demo

```bash
uv run --env-file .env streamlit run app.py
```

## Agent

![Agent](./assets/agent.png)

- Extracts suicide risk factors using structured outputs
- Triggers real-time crisis alerts via conditional routing
- Determines whether to continue the conversation after each response

## Workflow

![Workflow](./assets/workflow.png)

- Runs SIQ-JR and BDI-II assessments in parallel
- Estimates SIQ-JR and BDI-II scores from conversations using LLMs
- Generates analytical reports from conversation history and assessment results
