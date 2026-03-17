# Open Atypica

> An unofficial open-source persona simulation and synthetic research stack inspired by Atypica.

**Open Atypica** is a community-hacked, unofficial reimagination of a production-style AI research system.

It is built for people who want to run, inspect, fork, and extend a full-stack workflow for:

- persona simulation
- AI interviews
- synthetic research
- agent-based study workflows
- production-style web agent systems

This is **not an official Atypica project**.  
It is an independent open-source project inspired by the idea of making subjective-world modeling, persona simulation, and research workflows more hackable and locally runnable.

---

## Why this exists

Most open-source "AI agent" projects are one of these:

- a prompt demo
- a workflow screenshot
- an orchestration wrapper
- a half-finished chat UI

We wanted something more complete.

**Open Atypica** aims to be a runnable, forkable, production-style stack for building AI-native research systems — not just a demo.

The bundled default use case is **synthetic research with personas**, but the underlying system can be adapted into many other products:

- AI focus groups
- product concept testing
- roleplay simulations
- AI-native social apps
- training simulators
- narrative / character systems

---

## What is included

This project is designed to feel closer to a real product stack than a toy demo.

### Core capabilities

- **Persona simulation framework**  
  Define, load, and run AI personas with distinct profiles, tones, motivations, and viewpoints.

- **Synthetic research workflow**  
  Run structured study flows, persona interviews, and multi-agent research tasks.

- **Agent web framework**  
  A browser-based runtime for multi-step agent workflows.

- **Hot-pluggable Skills**  
  Extend the system with modular tools / skills.

- **Built-in file system layer**  
  Let agents read, write, and operate on files in a product-style environment.

- **Authentication and account system**  
  Sign up, sign in, and manage user sessions.

- **Credits / usage accounting**  
  A production-style credit consumption layer for managing usage.

- **Docker-based local deployment**  
  Bring up the entire stack locally with a single command.

---

## Why it may be interesting

This repo is not just about "doing research with AI".

The more interesting question is:

> What happens when we move from task execution to people simulation?

Search engines model information.  
Many AI agent systems model tasks.  
This project explores infrastructure for modeling **subjective responses**, **human-like perspectives**, and **population-style simulation workflows**.

Whether you are building research products, character systems, or agent-native applications, this repo gives you a starting point that is much closer to a real system.

---

## Quick start

Bring the stack up locally:

```bash
docker-compose up -d