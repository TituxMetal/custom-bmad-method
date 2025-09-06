# Project Brief: Simplified BMAD Method

## Executive Summary

The Simplified BMAD Method replaces 10+ confusing agents with a single orchestrator command that
uses focused sub-agents. Instead of generic suggestions that waste tokens, it analyzes existing
codebase patterns and asks questions when uncertain. Compatible with Claude Code and Cursor Editor,
it follows the proven orchestrator pattern while maintaining cost efficiency through conditional
execution.

**Key Value:** Context-aware development assistance that respects project-specific standards instead
of forcing generic patterns.

## Problem Statement

**Current State and Pain Points:**

The original BMAD Method suffers from fundamental workflow inefficiencies:

- **Agent Proliferation:** 10+ agents create confusion and constant context switching
- **Token Waste:** Each agent loads multiple large files unnecessarily, driving up costs
- **Generic Overcomplication:** Agents generate overly complex documents and solutions that ignore
  project-specific patterns
- **Quality Trade-offs:** Development agent prioritizes speed over code quality
- **Document Inconsistency:** Generated documents don't align with each other or existing codebase
  standards

**Impact of the Problem:**

- Increased development costs due to excessive token usage
- Workflow interruption from switching between multiple agents
- Time wasted rejecting irrelevant suggestions (semicolons when you don't use them, generic patterns
  when you have established conventions)
- Frustration from AI that doesn't learn from your existing codebase

**Why Existing Solutions Fall Short:**

Current AI development tools assume generic patterns work for everyone. They load comprehensive
templates and suggest broad solutions instead of reading what already exists in your project. The
"one-size-fits-all" approach generates more noise than value.

**Urgency:**

Every development session with the current BMAD setup wastes tokens and time on suggestions that
don't match established project patterns.

## Proposed Solution

**Core Concept and Approach:**

Single orchestrator command (`/bmad-flow`) that dynamically deploys specialized sub-agents based on
project context and user intent. The system follows your proven git-flow pattern: one command that
analyzes the current state and activates only the necessary components.

**Architecture:**

- **Intent Parser:** Classifies user requests and project state
- **Context Analyzer:** Reads existing codebase patterns (file structures, coding standards, testing
  frameworks)
- **Conditional Execution:** Activates specific sub-agents only when needed
- **Smart Questioning:** Asks targeted questions when context is insufficient rather than making
  generic assumptions

**Key Differentiators:**

1. **Context-First Approach:** Reads your existing code to understand patterns instead of applying
   generic templates
2. **Conditional Sub-Agent Activation:** Only runs the agents needed for the specific task
3. **"Ask When Unsure" Philosophy:** Direct questioning replaces expensive AI guesswork
4. **Cost Efficiency:** Token usage scales with actual need rather than comprehensive coverage

**Why This Solution Will Succeed:**

- **Proven Foundation:** Based on your successful git-flow orchestrator pattern
- **Addresses Root Cause:** Fixes context ignorance rather than adding more features
- **Practical Over Perfect:** Focuses on reliable questioning instead of impossible mind-reading
- **Respects Existing Patterns:** Works with your established workflows rather than against them

**High-Level Vision:**

A development assistant that feels like it understands your project because it actually reads your
code and asks good questions when uncertain.

## Target Users

**Primary User Segment: Solo Developer**

Developer using Claude Code and Cursor Editor for personal or professional projects who has
established coding standards and patterns within their codebase. Currently frustrated with AI tools
that ignore project-specific conventions and generate irrelevant suggestions.

**Current behaviors and workflows:**

- Uses AI-assisted development tools regularly
- Has consistent coding patterns (specific testing frameworks, file structures, formatting
  preferences)
- Cost-conscious about token usage
- Values efficiency and contextual relevance over comprehensive features

**Specific needs and pain points:**

- AI suggestions that respect existing project patterns
- Reduced token waste from irrelevant suggestions
- Streamlined workflow without agent switching confusion
- Development assistance that adapts to established conventions

**Goals they're trying to achieve:**

- Maintain consistent code quality across projects
- Accelerate development without sacrificing established patterns
- Reduce AI-related costs while maintaining utility
- Keep development workflow focused and interruption-free

## Goals & Success Metrics

**Business Objectives:**

- Replace 10+ agent confusion with single orchestrator command
- Stop wasting tokens on irrelevant suggestions
- Get AI suggestions that actually match project patterns
- Reduce time spent rejecting generic suggestions

**User Success Metrics:**

- Single `/bmad-flow` command works as intended
- Context analyzer reads existing codebase patterns correctly
- Questions are asked only when actually uncertain
- Suggestions respect established project conventions

**Key Performance Indicators (KPIs):**

- **Functional Success:** Command executes and produces relevant output
- **Context Reading:** AI correctly identifies project patterns across the entire codebase
- **Question Quality:** When AI asks questions, they're actually useful questions
- **Pattern Respect:** Generated code/suggestions follow existing project conventions

## MVP Scope

**Core Features (Must Have):**

- **Single Orchestrator Command:** `/bmad-flow` as the primary interface that replaces multiple
  agents
- **Intent Classification:** Determine user goal and project state to activate appropriate
  sub-agents
- **Context Analysis Engine:** Read existing codebase to understand established patterns and
  conventions
- **Smart Question System:** Ask targeted questions when context is insufficient rather than making
  assumptions
- **Conditional Sub-Agent Execution:** Only activate necessary sub-agents based on actual need
- **Claude Code/Cursor Integration:** Compatible with both development environments

**Out of Scope for MVP:**

- Learning from user rejections or feedback
- Complex pattern recognition beyond basic codebase analysis
- Integration with external APIs or services
- Advanced workflow automation beyond core orchestration
- Multi-project pattern sharing or templates
- Extensive configuration or customization options

**MVP Success Criteria:**

MVP is successful when you can run `/bmad-flow` on any project, it correctly identifies the project
state, asks reasonable questions when uncertain, and activates only the sub-agents needed for the
specific task without generating irrelevant suggestions.

## Post-MVP Vision

**Phase 2 Features:**

After MVP proves the core orchestrator pattern works, potential enhancements could include more
sophisticated context analysis, additional sub-agent types for specific development tasks, and
integration with more development environments beyond Claude Code and Cursor Editor.

**Long-term Vision:**

A development assistant that becomes increasingly effective at understanding project-specific
patterns without becoming complex or overwhelming. The system remains focused on the core principle
of asking good questions rather than making assumptions, while expanding its ability to recognize
and respect diverse coding patterns and project structures.

**Expansion Opportunities:**

- Extended pattern recognition for more complex project architectures
- Additional sub-agents for specialized development tasks
- Integration with other AI-assisted development tools
- Enhanced question generation for edge cases and ambiguous contexts

## Technical Considerations

**Platform Requirements:**

- **Target Platforms:** Claude Code and Cursor Editor slash commands
- **File Types:** Markdown files, command files, YAML templates
- **Performance Requirements:** Fast file reading and template processing

**Technology Preferences:**

- **Command Structure:** Single orchestrator command following your git-flow pattern
- **File Organization:** Simple directory structure for agents, templates, tasks
- **Template System:** YAML-driven templates for document generation
- **Agent Files:** Markdown-based agent definitions

**Architecture Considerations:**

- **Repository Structure:** Clean, minimal file organization
- **Command Architecture:** Orchestrator command with modular sub-agent files
- **Integration Requirements:** Claude Code and Cursor Editor compatibility
- **File Processing:** Markdown and YAML parsing for context analysis

## Constraints & Assumptions

**Constraints:**

- **Budget:** Personal project with no budget limitations
- **Timeline:** No external deadlines, development at own pace
- **Resources:** Solo development effort
- **Technical:** Must work with Claude Code and Cursor Editor environments

**Key Assumptions:**

- Context analysis can effectively read most common project patterns
- Single orchestrator pattern will reduce complexity compared to multiple agents
- Targeted questioning is preferable to generic AI suggestions
- File-based approach provides sufficient flexibility for most use cases
- Local execution meets security and privacy requirements

## Risks & Open Questions

**Key Risks:**

- **Context Analysis Failure:** AI might misread project patterns or give conflicting
  interpretations
- **Question Overload:** Too many questions could become more annoying than helpful
- **Sub-Agent Coordination:** Orchestrator might activate wrong agents or create new complexity
- **Integration Brittleness:** Claude Code/Cursor API changes could break functionality
- **Pattern Recognition Limitations:** Some project patterns might be too subtle or complex to
  detect

**Open Questions:**

- Which specific sub-agents provide the most value for the orchestrator pattern?
- How to determine when to ask questions versus when to make reasonable assumptions?
- What's the minimum context needed to avoid completely generic suggestions?
- How to handle projects with inconsistent or mixed patterns?
- What fallback behavior when context analysis completely fails?

**Areas Needing Further Research:**

- Optimal sub-agent architecture and responsibilities
- Question design patterns that feel helpful rather than interrogative
- Context analysis techniques for diverse project types
- Integration patterns with Claude Code and Cursor Editor APIs
