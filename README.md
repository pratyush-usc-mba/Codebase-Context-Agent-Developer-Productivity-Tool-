# Codebase Context Agent

This project is a prototype and product specification for an **AI-powered developer tool** designed to reduce context-switching and accelerate debugging. It provides instant, relevant information about code directly within a developer's workflow, allowing them to stay focused and productive.

---

## Table of Contents
- [Problem Statement](#problem-statement)  
- [Solution Overview](#solution-overview)  
- [How It Works](#how-it-works)  
- [No-Code Prototype](#no-code-prototype)  
- [Technology Stack](#technology-stack)  
- [Live Demo & Walkthrough](#live-demo--walkthrough)  
- [Product Management Artifacts](#product-management-artifacts)  
  - [1. Product One-Pager](#1-product-one-pager)  
  - [2. Phased Product Roadmap](#2-phased-product-roadmap)  
  - [3. User Flow Diagram](#3-user-flow-diagram)  
  - [4. Low-Fidelity Wireframes](#4-low-fidelity-wireframes)  

---

## Problem Statement
Software developers spend a significant portion of their day trying to understand existing code. This process involves constant **context-switching** between their IDE, the terminal for Git commands (`git blame`, `git show`), and project management tools like Jira.  

This fragmented workflow:
- Breaks concentration  
- Increases cognitive load  
- Slows down development cycles  

➡️ Ultimately leading to slower bug fixes and feature delivery.

---

## Solution Overview
The **Codebase Context Agent** is an intelligent assistant that lives inside a developer's IDE.  

It automatically fetches and displays crucial context about the code being viewed, including:
- **Who** last changed the code  
- **Why** they changed it (commit message)  
- **What** business task it relates to (via Jira or similar tool)  

This provides instant understanding and eliminates the need for developers to leave their editor, helping them stay in a **state of flow** and be more productive.

---

## How It Works
The ideal implementation is a **native IDE extension** that uses the **Model Context Protocol (MCP)** to securely access the user's local environment.  

- **Local-First and Secure**: Connects to local MCP servers with file system and Git permissions.  
- **No Proprietary Code in the Cloud**: Sensitive code never leaves the local machine. Only minimal context is passed back.  
- **Modular and Extensible**: New tools (Jira MCP, Confluence MCP) can be added without modifying the core app.  

---

## No-Code Prototype
To demonstrate the concept, a **no-code prototype** simulates the user experience using the GitHub API as a proxy for a local codebase.  

It’s a simple web app where users can input a **GitHub file URL** and instantly see commit history and context.

---

## Technology Stack
- **UI/UX Design**: Figma  
- **No-Code App Builder**: Budibase  
- **Data Source**: GitHub REST API  
- **AI Reasoning Engine**: OpenAI API (commit message summarization)  

---

## Live Demo & Walkthrough
👉 *(Add links once available)*  

- **Live Demo Link**: ``  
- **Video Walkthrough**: ``  

**Steps to try the prototype**:
1. Enter the owner of a public GitHub repository (e.g., `facebook`).  
2. Enter the repository name (e.g., `react`).  
3. Enter the path to a file (e.g., `packages/react/index.js`).  
4. Click **Get Context** to see the commit history.  

---

## Product Management Artifacts
This project was defined with **standard product management documents** to ensure clarity and alignment.

---

### 1. Product One-Pager
**Problem**: Developers waste up to 40% of their time context-switching between IDE, terminal, and tools like Jira.  

**Solution**: An intelligent IDE assistant that automatically shows Git history + Jira links without leaving the IDE.  

**Target Audience**: Software developers & engineering teams.  

**Key Features**:
- Automatic context retrieval (`git blame`)  
- AI-powered commit summarization  
- Jira/Linear integration  

**Business Impact**:
- **30% reduction** in bug resolution time  
- Increased developer velocity  

---

### 2. Phased Product Roadmap
**Now (MVP): Establish Core Contextual Awareness**  
- Web-based prototype (Budibase + GitHub API)  
- Display commit info (author, date, message)  

**Next: Deepen Workflow Integration**  
- Jira API integration for ticket linking  
- Confluence documentation surfacing  
- Low-fidelity VS Code extension wireframes  

**Later: Evolve from Context to Action**  
- Agent-driven code summarization (“Explain this function”)  
- AI-powered refactoring suggestions  
- Proactive related code detection  

---

### 3. User Flow Diagram
*(Insert diagram image here – create in Figma/Miro and export as PNG)*  

**Before**:  
Bug ticket → IDE → Terminal (`git blame`, `git show`) → Browser → Jira → Debugging  

**After**:  
Bug ticket → IDE → Agent sidebar shows all context → Debugging  

---

### 4. Low-Fidelity Wireframes
*(Insert wireframe images from Figma here)*  

**IDE Sidebar – Active State Example**:  
- **File Path**: `services/user_service.py:42`  
- **Last Change**: Author: *Jane Doe*, Date: *2025-08-15*, Commit: *a1b2c3d*  
- **Commit Message**: “Feat: Add caching to user endpoint...”  
- **Related Ticket**: “Improve user profile load times”  

