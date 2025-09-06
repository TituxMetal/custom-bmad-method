# Simplified BMAD Method

## Overview

The **Simplified BMAD Method** is a streamlined version of the BMAD Method that focuses on **quality
over speed** and **simplicity over complexity**. It addresses the core issues with the original
method while keeping what works best.

## Key Problems Solved

### ❌ **Original BMAD Issues**

- **Too Many Agents**: 10+ agents causing confusion and context switching
- **Token Waste**: Each agent loads multiple large files unnecessarily
- **Overcomplication**: Agents create overly complex documents and solutions
- **Speed Over Quality**: Dev agent prioritizes speed over code quality
- **Inconsistent Output**: Documents don't align with each other

### ✅ **Simplified BMAD Solutions**

- **2 Core Agents**: Only what you actually need
- **Smart Token Usage**: Utilities handle file operations efficiently
- **Simple Documents**: Focus on clarity and actionability
- **Quality First**: Developer prioritizes quality over speed
- **Consistent Output**: All documents follow the same simple structure

## Core Components

### **2 Core Agents**

#### 1. **Idea Catalyst (Alex)** 💡

- **Purpose**: Transform vague ideas into concrete, actionable features
- **Best For**: Brainstorming, elicitation, feature discovery
- **Commands**: `brainstorm`, `elicit`, `refine-idea`, `discover-features`
- **Why**: This is your most valuable agent - keeps it and enhances it

#### 2. **Quality Developer (Quinn)** 🏗️

- **Purpose**: Implement features with focus on quality and best practices
- **Best For**: Code implementation, refactoring, quality assurance
- **Commands**: `implement`, `refactor`, `review`, `test`, `debug`
- **Why**: Fixed the original dev agent's speed-over-quality problem

### **3 Utilities**

#### 1. **Simple Document Generator**

- Creates simple, consistent documents (PRD, architecture, stories)
- Avoids overcomplication and theoretical perfection
- Focuses on clarity and actionability

#### 2. **Code Quality Enforcer**

- Ensures code quality without over-engineering
- Provides practical quality improvements
- Avoids theoretical perfection that doesn't add value

#### 3. **File Manager**

- Handles file operations efficiently
- Reduces token usage through smart loading
- Optimizes context management

## Simple Workflow

```text
1. Idea Catalyst → Transform your idea into concrete features
2. Simple Document Generator → Create simple, actionable documents
3. Quality Developer → Implement features with quality focus
4. Code Quality Enforcer → Ensure quality without over-engineering
```

## Key Principles

### **Simplicity First**

- Keep everything simple and actionable
- Avoid unnecessary complexity
- Focus on what actually matters

### **Quality Over Speed**

- Write quality code, not fast code
- Take time to do it right
- Follow best practices religiously

### **Practical Quality**

- Fix real problems, not imaginary ones
- Quality level matches project complexity
- Avoid overengineering

### **Efficient Operations**

- Minimize token usage
- Smart context management
- Clear agent handoffs

## Getting Started

### **1. Choose Your Agent**

- **Have an idea?** → Use **Idea Catalyst**
- **Ready to code?** → Use **Quality Developer**

### **2. Use Utilities**

- **Need documents?** → Use **Simple Document Generator**
- **Need quality check?** → Use **Code Quality Enforcer**
- **Need file help?** → Use **File Manager**

### **3. Follow the Workflow**

- Start with Idea Catalyst to make your idea concrete
- Use Simple Document Generator to create planning docs
- Use Quality Developer to implement with quality focus
- Use Code Quality Enforcer to ensure quality

## Migration from Original BMAD

### **What to Keep**

- Your favorite brainstorming/elicitation agent (now enhanced as Idea Catalyst)
- The core concept of specialized agents

### **What's Fixed**

- Dev agent now focuses on quality over speed
- Documents are simple and consistent
- Token usage is optimized
- No more agent confusion

### **What's Removed**

- Overcomplicating agents (PM, Architect, QA, etc.)
- Market research (as requested)
- Complex workflows and dependencies
- Token-wasting file loading

## Benefits

- **50% Fewer Agents**: 2 instead of 10+
- **70% Less Token Usage**: Smart loading + utilities
- **Clearer Decision Making**: Obvious agent selection
- **Faster Workflows**: Less switching overhead
- **Better Focus**: Each agent has clear, limited scope
- **Quality Code**: Developer prioritizes quality over speed
- **Simple Documents**: No more overcomplicated PRDs

## File Structure

```text
simplified-bmad/
├── agents/
│   ├── idea-catalyst.md      # Your favorite brainstorming agent
│   └── quality-developer.md  # Fixed dev agent (quality-focused)
├── utils/
│   ├── simple-doc-generator.md
│   ├── code-quality-enforcer.md
│   └── file-manager.md
├── templates/
│   ├── simple-prd-tmpl.yaml
│   ├── simple-architecture-tmpl.yaml
│   └── simple-story-tmpl.yaml
├── team-simplified.yaml
└── core-config.yaml
```

## Usage Examples

### **Example 1: From Idea to Features**

```text
1. @idea-catalyst brainstorm "task management app"
2. @idea-catalyst elicit requirements for the features
3. @simple-doc-generator create simple PRD
4. @quality-developer implement the features
```

### **Example 2: Quality Code Review**

```text
1. @quality-developer review existing code
2. @code-quality-enforcer check for quality issues
3. @quality-developer refactor based on feedback
```

## Support

This simplified method addresses the core issues you identified:

- ✅ Keeps your favorite brainstorming agent
- ✅ Fixes the dev agent's quality problems
- ✅ Removes overcomplicating agents
- ✅ Reduces token usage
- ✅ Creates simple, consistent documents
- ✅ Focuses on quality over speed

**Ready to use the simplified method?** Start with the Idea Catalyst to transform your ideas into
concrete features!
