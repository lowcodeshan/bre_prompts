# Phase 1: Project-Level Overview & Context Analysis

## Overview
This prompt conducts a comprehensive high-level analysis of the legacy project to understand its structure, purpose, and foundational characteristics. This serves as the foundation for all subsequent analysis phases.

## Analysis Scope
This phase focuses on gathering high-level information about the entire project, providing an initial understanding of its structure, purpose, and foundational characteristics.

## Analysis Tasks

### 1. Project Structure Analysis
**Task**: Clearly describe the overall directory and file structure of the project.

**Required Output**:
- Hierarchical directory tree showing all files and folders
- Table listing all files with their types, purposes, and relationships
- Identification of core modules, scripts, executables, configuration files
- Database interactions, dependencies, libraries, and external references

**Source References**: Project structure files, file system analysis, project documentation, build scripts

### 2. Executive Summary / Project Purpose
**Task**: Provide a high-level overview of the system architecture.

**Required Output**:
- Primary function of the script or project
- Key capabilities and features
- Architecture type (simple script, orchestration script, complex pipeline)
- Main integration points with other systems or programs
- Type of project based on its structure (for legacy systems)

**Source References**: README files, documentation, business requirements, user manuals

### 3. Technology Stack & Runtime Environment
**Task**: Document the technologies used within the project.

**Required Output**:
- Programming languages (C, COBOL, shell scripts)
- Compilers/interpreters and their versions
- Operating systems and runtime requirements
- Environment variables and dependencies
- C#/.NET alternatives for migration or modernization efforts

**Source References**: Project structure files, build files, dependency manifests, runtime logs, system documentation

### 4. High-Level Architectural Diagrams
**Task**: Generate visual representations of the overall project structure.

**Required Output**:
- Mermaid diagrams showing overall structure
- Module relationships and major data flows
- External interactions and primary file usage
- System architecture visualization

**Source References**: Architecture documentation, system design documents, code analysis tools

### 5. Overall Risk & Gap Analysis
**Task**: Identify project-wide migration risks and gaps.

**Required Output**:
- Hidden or undocumented dependencies
- Obsolete/deprecated libraries or functions
- Legacy complexities posing migration challenges
- Environmental differences between legacy and target platforms
- Clear, actionable recommendations for mitigating each identified risk

**Source References**: Dependency analysis tools, security scanners, code quality analyzers

### 6. Overall Security Considerations
**Task**: Analyze security-sensitive areas across the project.

**Required Output**:
- File access permissions and handling
- Sensitive data handling (encryption, secure storage)
- Presence of hard-coded credentials or insecure communications
- General input validations and sanitizations
- Current gaps and security best-practices recommendations post-migration

**Source References**: Security audit tools, code scanners, penetration testing reports

### 7. Execution Readiness & Instructions
**Task**: Provide comprehensive execution requirements and detailed instructions for the entire project.

**Required Output**:
- Exact commands for running scripts/modules
- Required operating systems, runtimes, compilers, or interpreters
- Necessary environment variables or pre-execution configurations
- Current execution status (can run successfully or missing dependencies)
- Installation and setup instructions

**Source References**: Installation guides, runbooks, deployment scripts, environment documentation

### 8. Business Impact & Requirements Analysis
**Task**: Assess the business context and impact of migration.

**Required Output**:
- Business criticality and user dependencies
- Compliance requirements and performance expectations
- Cost constraints and stakeholder identification
- Success criteria and acceptance testing requirements
- Business impact assessment of migration

**Source References**: Business requirements documents, stakeholder interviews, compliance frameworks

## Output Format
Create a comprehensive markdown report with the following structure:

```markdown
# Project-Level Overview & Context Analysis

## Executive Summary
[High-level project description and purpose]

## Project Structure
[Directory tree and file analysis]

## Technology Stack
[Programming languages, tools, and runtime environment]

## Architecture Diagrams
[Mermaid diagrams showing system structure]

## Risk Analysis
[Identified risks and mitigation strategies]

## Security Assessment
[Security considerations and recommendations]

## Execution Requirements
[Setup and execution instructions]

## Business Impact
[Business context and migration impact]

## Completion Status
- **Phase Status**: Completed
- **Next Phase**: Inter-Component Relationships & System-Wide Analysis
- **Output File**: `project_overview_analysis.md`
```

## Completion Criteria
This phase is complete when:
1. All 8 analysis tasks have been completed
2. A comprehensive markdown report has been generated
3. All architectural diagrams are included
4. Risk and security assessments are documented
5. Execution requirements are clearly defined

## Next Phase
Upon completion, proceed to: **Phase 2: Inter-Component Relationships & System-Wide Analysis**

## Instructions
1. Analyze the specified project path
2. Complete all 8 analysis tasks
3. Generate the comprehensive markdown report
4. Confirm completion status
5. Provide the output file location for the next phase 