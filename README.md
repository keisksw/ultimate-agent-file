# Ultimate Agent File (System Prompt Compression Framework)

A high-density, computer-science-driven system prompt framework (Agent File) designed to completely eradicate silent truncation and "agent amnesia" in LLM coding assistants like Antigravity, Cursor, and Cline.

## The Problem: The 10KB Wall and Truncation
As you work with an AI agent, you naturally accumulate rules: "Don't use `&&` in bash," "Always double check variables," "Never fake data." Before you know it, your central `GEMINI.md` or `.cursorrules` file blows past 10,000 to 30,000 bytes. 

LLM context windows are large, but their **attention span over system instructions is fragile**. When system prompts get too long or too chatty, agents begin to suffer from **Silent Truncation**: they selectively tune out the rules at the bottom of the file (often the critical technical constraints like Wait Limits).

## The Solution: Minimal Information Transfer
This repository contains a boilerplate (`GEMINI.md`) that condenses what would normally be 30KB+ of natural language rules into a **clean ~5KB framework** based on two principles:

### 1. Absolute Behavioral Control via "Axioms"
LLMs excel at following logic. Instead of politely explaining *why* an agent shouldn't do something, we encode behavior as immutable **Axioms**.
*   **Bad**: "I'm busy, so please don't make me do the same thing twice. Try to fix constraints so they don't happen again."
*   **Axiom**: `Axiom: Never propose solutions requiring the user to act again for the same issue. The user repeating an instruction is agent negligence.`

### 2. High-Density Tables for Technical Constants
Language models natively parse Markdown tables as highly dense, structural tokens, significantly reducing the token count while increasing instruction obedience.
Instead of using lists or paragraphs to explain your environments and macOS specific constraints, we use strict markdown tables for:
*   OS/Shell Constraints (e.g., `flock`, `sed` behaviors).
*   Strict Command Wait Limits to prevent infinite loop bleeding.
*   Cross-device SSH setups.

## How to use
1. Copy the `GEMINI.md` file to your root workspace (or your agent's central brain directory).
2. Replace dummy variables in the tables (like `Dev-1` or `ssh target-1`) with your exact local environment setup.
3. Observe how your agent becomes ruthlessly precise, strictly adhering to constraints without forgetting them mid-session.
