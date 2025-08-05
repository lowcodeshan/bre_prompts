# Phase 2: Inter-Component Relationships & System-Wide Analysis

## Overview
This prompt focuses on mapping how different files, modules, or programs within the project interact with each other, covering dependencies, data flow, and execution flow across the system.

## Prerequisites
- Phase 1 (Project-Level Overview) must be completed
- Project structure and technology stack identified
- Basic understanding of system architecture established

## Analysis Scope
This phase focuses on "Relationship and Analysis" by mapping how different files, modules, or programs within the project interact with each other, covering dependencies, data flow, and execution flow across the system.

## Analysis Tasks

### 1. Comprehensive Dependency Analysis
**Task**: Identify all internal and external dependencies within the project.

**Required Output**:
- **Internal Dependencies**: List all included headers (`#include`) and external symbols referenced in C/C++ projects, or internal scripts, configuration files, and modules
- **External Dependencies**: List external libraries, third-party software, APIs, binary executables, system commands, environment variables, and external services
- **Dependency Cross-Checking**: Cross-check the provided workspace to identify which dependencies exist, which are missing, and any unresolved or ambiguous dependencies
- **Call Graph (System-Wide)**: Generate a detailed call graph of the entire project, clearly indicating caller and callee function names, source files, and exact line numbers for each call edge. Highlight any unreachable functions or circular dependencies

**Source References**: Static analysis tools, dependency scanners, build system files

### 2. Inter-File/Module Relationship Matrix & Flow
**Task**: Create a table showing how files and modules interact.

**Required Output**:
- Map the source file to its output file(s)
- Identify who consumes these outputs
- Determine the relationship type (direct, indirect, shared)
- Specify the execution order
- Identify program-to-program direct dependencies, shared resource indirect dependencies, and independent programs
- Detect circular dependencies

**Source References**: Build scripts, makefiles, dependency graphs, execution logs

### 3. Shared Resource Analysis
**Task**: Document common resources utilized by multiple programs.

**Required Output**:
- Analyze file naming patterns and conventions
- Document file movement and renaming operations
- Identify shared configuration files or temporary/intermediate files
- Map resource usage across multiple components

**Source References**: File system analysis, configuration management tools, resource monitoring

### 4. Comprehensive Input/Output & Data Flow Analysis
**Task**: Document all system-wide inputs and outputs and analyze data transformations.

**Required Output**:
- **Inputs/Outputs**: Include details such as input parameters (files, arguments, environment variables), output files or generated data, datatypes for inputs and outputs, descriptions, and relationships with other files/modules
- **Data Flow Transformations**: Trace how data transforms as it passes through programs or processing stages, including input data formats, processing transformations, and output data types
- **Database Interactions**: Identify and document any database interactions, including reads, writes, queries, stored procedures, current database technology, the necessity for database migration, and recommended database solutions post-migration
- **Input File Impact & Validation**: Analyze the impact of migration on existing file formats, encoding, and paths. Highlight required transformations or adjustments, suggest compatible formats/encoding standards, and cross-validate script-identified input files with actual available files in the workspace, indicating availability or absence and suggesting alternative sources

**Source References**: Data flow diagrams, ETL documentation, database schemas, file format specifications

### 5. Execution Flow Analysis (System-Wide)
**Task**: Document the sequential execution order and dependencies across the entire project.

**Required Output**:
- Identify timing and dependency analysis
- Document parallel execution opportunities
- Identify critical path identification across programs or modules
- Document communication methods (file-based vs. memory-based)
- Analyze scalability considerations

**Source References**: Process flow diagrams, execution logs, performance monitoring data

## Output Format
Create a comprehensive markdown report with the following structure:

```markdown
# Inter-Component Relationships & System-Wide Analysis

## Dependency Analysis
### Internal Dependencies
[Detailed list of internal dependencies]

### External Dependencies
[Detailed list of external dependencies]

### Dependency Cross-Check Results
[Analysis of existing vs. missing dependencies]

### System-Wide Call Graph
[Mermaid diagram showing function call relationships]

## Inter-File/Module Relationship Matrix
[Table showing file/module interactions and dependencies]

## Shared Resource Analysis
[Documentation of common resources and their usage]

## Data Flow Analysis
### Input/Output Mapping
[Comprehensive I/O analysis]

### Data Transformations
[Data flow transformation documentation]

### Database Interactions
[Database interaction analysis and migration recommendations]

### File Impact Analysis
[Input file validation and migration impact assessment]

## Execution Flow Analysis
### Sequential Execution Order
[Documentation of execution sequence]

### Parallel Execution Opportunities
[Identification of parallel processing capabilities]

### Critical Path Analysis
[Critical path identification and analysis]

### Communication Methods
[Analysis of inter-process communication]

## Completion Status
- **Phase Status**: Completed
- **Next Phase**: Detailed Component-Level Analysis
- **Output File**: `relationships_analysis.md`
```

## Completion Criteria
This phase is complete when:
1. All 5 analysis tasks have been completed
2. A comprehensive dependency analysis has been performed
3. Inter-file/module relationships have been mapped
4. Data flow analysis is complete
5. Execution flow has been documented
6. All relationships are visualized with appropriate diagrams

## Next Phase
Upon completion, proceed to: **Phase 3: Detailed Component-Level Analysis**

## Instructions
1. Use the project overview analysis from Phase 1 as input
2. Complete all 5 analysis tasks
3. Generate the comprehensive markdown report
4. Confirm completion status
5. Provide the output file location for the next phase 