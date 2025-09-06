# Simplified BMAD Method Product Requirements Document (PRD)

## Goals and Background Context

### Goals

- Replace 10+ agent confusion with single orchestrator command
- Stop wasting tokens on irrelevant suggestions
- Get AI suggestions that actually match project patterns
- Reduce time spent rejecting generic suggestions
- Create cost-efficient development assistance through conditional sub-agent execution
- Build context-aware system that reads existing codebase patterns

### Background Context

The Simplified BMAD Method addresses critical inefficiencies in AI-assisted development workflows
identified through the original BMAD Method experience. Current AI development tools suffer from
agent proliferation (10+ agents causing confusion), token waste through unnecessary file loading,
and generic suggestions that ignore project-specific patterns. This solution implements a single
orchestrator command based on a proven git-flow pattern, using focused sub-agents that activate
conditionally based on actual need rather than comprehensive coverage.

The core insight driving this solution is the "when unsure, ask - don't guess" philosophy, replacing
expensive AI mind-reading attempts with practical, targeted questioning when context is
insufficient.

### Change Log

| Date       | Version | Description                                 | Author                  |
| ---------- | ------- | ------------------------------------------- | ----------------------- |
| 2025-09-06 | v1.0    | Initial PRD creation based on Project Brief | Mary (Business Analyst) |

## Requirements

### Functional

1. **FR1:** The system provides a single `/bmad-flow` command that serves as the primary interface
   replacing multiple agents
2. **FR2:** The system classifies user intent and project state to determine which sub-agents to
   activate
3. **FR3:** The system analyzes existing codebase to understand established patterns and conventions
4. **FR4:** The system asks targeted questions when context is insufficient rather than making
   generic assumptions
5. **FR5:** The system activates only necessary sub-agents based on actual task requirements
6. **FR6:** The system integrates with both Claude Code and Cursor Editor environments
7. **FR7:** The system reads project patterns including but not limited to programming languages,
   coding standards, testing frameworks, and file structures
8. **FR8:** The system provides contextual suggestions that respect established project conventions
9. **FR9:** The system handles empty projects by asking goal-oriented questions with useful default
   suggestions
10. **FR10:** The system handles non-empty projects by analyzing existing state and suggesting
    appropriate actions (planning, documenting, implementing)

### Non Functional

1. **NFR1:** The system executes locally without external API dependencies beyond Claude Code/Cursor
   integration
2. **NFR2:** Sub-agent activation overhead must not exceed token usage of single-agent execution
3. **NFR3:** Context analysis must complete within 5 seconds for typical project sizes
4. **NFR4:** The system uses file-based storage for configuration and context without requiring
   database setup
5. **NFR5:** Question prompts must be specific and actionable rather than generic or overwhelming
6. **NFR6:** The system maintains compatibility with standard markdown, YAML, and command file
   formats

## Technical Assumptions

### Repository Structure: Monorepo

Single repository containing all orchestrator components, sub-agent definitions, templates, and
configuration files in a clean, minimal structure.

### Service Architecture

File-based orchestration system with markdown-defined sub-agents and YAML-driven templates. No
backend services required - operates as command-line tool integrated with IDE environments.

### Testing Requirements

Unit testing for core orchestration logic and context analysis functions. Integration testing with
sample projects to validate pattern recognition and question generation.

### Additional Technical Assumptions and Requests

- Command implementation follows proven git-flow orchestrator pattern
- Sub-agent definitions stored as markdown files for easy modification
- Template system uses YAML for structured document generation
- Context analysis operates on local file system scanning
- No external API calls required for core functionality
- Cross-platform compatibility through CLI interface

## Epic List

### Epic 1: Foundation & Core Orchestrator

Establish the basic `/bmad-flow` command structure, intent classification, and sub-agent activation
system that can handle simple project analysis and question generation.

### Epic 2: Context Analysis Engine

Build sophisticated codebase pattern recognition system that can accurately identify programming
languages, coding conventions, testing frameworks, and project structures.

### Epic 3: Smart Question Framework

Implement targeted questioning system for uncertain scenarios, with contextual question generation
and useful default suggestions for empty projects.

### Epic 4: Sub-Agent Integration

Create and integrate essential sub-agents (Intent Parser, Context Analyzer, Document Generator,
Quality Checker) with conditional activation based on project needs.

## Epic 1: Foundation & Core Orchestrator

Establish the foundational `/bmad-flow` command that can parse basic project state and demonstrate
the orchestrator pattern, providing immediate value through simplified agent interface while
building the framework for advanced features.

### Story 1.1: Basic Command Structure

As a developer using Claude Code or Cursor Editor, I want to run `/bmad-flow` and receive a working
response, so that I can verify the orchestrator is functional and replaces multiple agent confusion.

#### Acceptance Criteria

1. `/bmad-flow` command executes without errors in Claude Code and Cursor Editor
2. Command displays basic project information (project type, folder structure overview)
3. Command provides simple help text explaining available functionality
4. Command responds within 3 seconds for typical projects
5. Error handling provides clear messages for unsupported environments

### Story 1.2: Intent Classification System

As a developer, I want the orchestrator to understand my basic intent, so that it can determine what
type of assistance I need without asking unnecessary questions.

#### Acceptance Criteria

1. System detects empty vs non-empty projects accurately
2. System identifies basic project goals: brainstorming, planning, documenting, implementing
3. System provides appropriate suggestions based on project state
4. System asks clarifying questions only when intent cannot be determined from context
5. Intent classification completes in under 2 seconds

### Story 1.3: Sub-Agent Architecture Framework

As a developer, I want the orchestrator to use sub-agents efficiently, so that I get relevant
assistance without token waste or unnecessary complexity.

#### Acceptance Criteria

1. Orchestrator can load and activate individual sub-agents based on need
2. Sub-agents are defined in markdown files for easy modification
3. Only required sub-agents activate for each specific task
4. Sub-agent activation is logged for transparency
5. Failed sub-agent activation doesn't crash the main orchestrator

## Epic 2: Context Analysis Engine

Build intelligent codebase analysis capabilities that can accurately read and understand
project-specific patterns, enabling the orchestrator to provide contextual suggestions that respect
established conventions.

### Story 2.1: Programming Language Detection

As a developer, I want the system to correctly identify my project's programming languages, so that
suggestions use appropriate syntax and patterns.

#### Acceptance Criteria

1. System accurately detects primary programming language(s) from file extensions
2. System identifies mixed-language projects and handles appropriately
3. System reads package.json, requirements.txt, or equivalent to understand dependencies
4. System provides language-appropriate code examples and suggestions
5. Detection works for at least TypeScript, JavaScript, Python, and common web frameworks

### Story 2.2: Coding Standards Recognition

As a developer, I want the system to understand my established coding patterns, so that suggestions
match my existing conventions rather than generic defaults.

#### Acceptance Criteria

1. System detects semicolon usage patterns and respects them in suggestions
2. System identifies indentation style (tabs vs spaces) and maintains consistency
3. System recognizes function declaration patterns (arrow functions vs traditional)
4. System detects import/export styles and follows project conventions
5. System reads linter configuration files when available

### Story 2.3: Project Structure Analysis

As a developer, I want the system to understand my project's organization, so that file suggestions
use appropriate directories and naming conventions.

#### Acceptance Criteria

1. System maps project directory structure and identifies common patterns
2. System detects framework-specific structures (Next.js, React, etc.)
3. System identifies test file locations and naming conventions
4. System recognizes configuration file patterns and locations
5. System suggests file placements that match existing structure

## Epic 3: Smart Question Framework

Create an intelligent questioning system that asks targeted, useful questions when context is
insufficient, while avoiding question overload and maintaining a helpful rather than interrogative
experience.

### Story 3.1: Contextual Question Generation

As a developer, I want the system to ask specific, actionable questions when uncertain, so that I
get relevant help without answering irrelevant queries.

#### Acceptance Criteria

1. Questions are specific to the actual uncertainty rather than generic
2. Questions include context about why the information is needed
3. Questions provide multiple-choice options when appropriate
4. Question phrasing is helpful rather than interrogative
5. System limits questions to maximum 3 per interaction to avoid overwhelm

### Story 3.2: Empty Project Handling

As a developer starting a new project, I want useful suggestions for getting started, so that I can
begin development without generic boilerplate suggestions.

#### Acceptance Criteria

1. System detects completely empty projects accurately
2. System asks goal-oriented questions (brainstorming, setup, documentation)
3. System provides useful default suggestions based on common project types
4. System can suggest analyzing existing GitHub repos for inspiration
5. System avoids overwhelming empty project scenarios with complex suggestions

### Story 3.3: Question Quality Assurance

As a developer, I want questions to actually help me accomplish my goals, so that interactions feel
productive rather than obstructive.

#### Acceptance Criteria

1. Questions are phrased to gather actionable information
2. Questions avoid asking for information already available in the project
3. Question responses lead to concrete next steps or suggestions
4. System remembers answers within the same session to avoid repetition
5. Users can skip questions that aren't relevant to their immediate needs

## Epic 4: Sub-Agent Integration

Implement and integrate the core sub-agents that provide specialized functionality while maintaining
the efficiency and context-awareness principles of the orchestrator pattern.

### Story 4.1: Intent Parser Sub-Agent

As a developer, I want my requests to be understood and routed appropriately, so that I get
assistance relevant to my actual needs.

#### Acceptance Criteria

1. Intent Parser accurately classifies common development requests
2. Parser distinguishes between brainstorming, planning, documenting, and implementing tasks
3. Parser handles ambiguous requests by asking clarifying questions
4. Parser routes requests to appropriate sub-agents based on classification
5. Parser provides confidence levels for intent classification when uncertain

### Story 4.2: Context Analyzer Sub-Agent

As a developer, I want my project patterns to be understood automatically, so that suggestions
respect my established conventions.

#### Acceptance Criteria

1. Context Analyzer reads and interprets project-specific patterns accurately
2. Analyzer provides summary of detected patterns for user verification
3. Analyzer handles conflicting patterns by asking for clarification
4. Analyzer updates pattern understanding based on user feedback
5. Analyzer operates efficiently on projects of varying sizes

### Story 4.3: Document Generator Sub-Agent

As a developer, I want generated documents to match my project's style and needs, so that
documentation feels consistent with my existing work.

#### Acceptance Criteria

1. Document Generator uses project-appropriate templates and formatting
2. Generator respects existing documentation patterns and style
3. Generator creates documents that align with detected project structure
4. Generator provides multiple template options when appropriate
5. Generated content integrates seamlessly with existing documentation

### Story 4.4: Quality Checker Sub-Agent

As a developer, I want suggestions to meet my project's quality standards, so that I don't need to
manually verify every AI-generated output.

#### Acceptance Criteria

1. Quality Checker validates suggestions against project coding standards
2. Checker identifies potential inconsistencies with existing patterns
3. Checker provides specific feedback on quality issues found
4. Checker suggests improvements when quality standards aren't met
5. Checker operates without significantly impacting response time

## Next Steps

### UX Expert Prompt

The PRD is complete with detailed functional requirements, epics, and user stories. Please review
the UI/UX implications of the smart questioning framework and context analysis features to ensure
the user experience remains intuitive and non-overwhelming.

### Architect Prompt

This PRD provides comprehensive requirements for the Simplified BMAD Method. Please enter
architecture creation mode using this document as input to design the technical implementation that
achieves the orchestrator pattern while maintaining the efficiency and context-awareness goals
outlined in the requirements.
