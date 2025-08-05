# Phase 3: Detailed Component-Level Analysis

## Overview
This prompt provides in-depth analysis for individual source files within the project, allowing for a granular understanding of specific functionalities and characteristics.

## Prerequisites
- Phase 1 (Project-Level Overview) must be completed
- Phase 2 (Inter-Component Relationships) must be completed
- Component list and relationships identified
- System-wide dependencies mapped

## Analysis Scope
This phase provides in-depth analysis for "Details for Each Script/Module" or individual source files within the project, allowing for a granular understanding of specific functionalities and characteristics.

## Analysis Tasks

### 1. Basic Component Information
**Task**: Extract fundamental details for each script or source file.

**Required Output**:
- File name and total lines of code
- Programming language (determined from file extension and content)
- Primary purpose/main functionality of the component
- Component classification and type

**Source References**: Source code analysis, file metadata, documentation

### 2. Parameter Processing Analysis
**Task**: Analyze how each component handles its parameters.

**Required Output**:
- Parameter format (e.g., command-line structure)
- All supported parameter types (required, optional, flags) with descriptions
- Parameter variables with data types and sources
- Parameter validation mechanisms
- Processing logic and default values for optional parameters

**Source References**: Source code analysis, usage examples, help documentation

### 3. Code/Execution Control Flow Analysis (Component-Specific)
**Task**: Trace and document the complete logical and control flow within a specific component.

**Required Output**:
- Starting from the component's entry point (`main()` function for C, `PROCEDURE DIVISION` for COBOL, script entry point for shell scripts)
- Map each function call to its source file and exact line number of definition
- Document conditional logic, loops, and control structures
- Identify the main execution sequence and decision points
- Create control flow diagrams for complex components

**Source References**: Project structure files, source code analysis, control flow graphs, execution traces

### 4. Detailed Function/Module Analysis (Language-Specific)
**Task**: For each function or significant module within the component, explain its purpose and logic line-by-line.

**Required Output**:
- Identify and document inputs (arguments, global variables)
- Document outputs (return values, modified globals)
- Document side effects (changes in global state, file I/O, memory allocation/deallocation)
- Function complexity analysis
- Performance characteristics

**Source References**: Source code analysis, function documentation, unit tests

### 5. Data Structures & Memory Analysis (Language-Specific)
**Task**: Identify and document all data structures and memory usage within the component.

**Required Output**:
- Document each data structure with its name and type
- Size (memory footprint) analysis
- Purpose and specific usage contexts
- Any identified potential memory overflow or safety risks
- **For C**: Focus on structs, arrays, pointers, and memory management
- **For COBOL**: Focus on record structures, working storage, and data divisions
- **For shell scripts**: Focus on variables, arrays, and file handling

**Source References**: Project structure files, source code analysis, memory profiling tools, data structure documentation

### 6. Error Handling & Edge Case Analysis (Component-Specific)
**Task**: Enumerate all error checks, exception handling routines, assertions, and conditional branches within the component.

**Required Output**:
- Document the specific conditions triggering error handling
- Methods of error reporting (logs, error codes, exceptions)
- Consequences of error handling (program termination, recovery actions)
- Flag any missing safety checks, unhandled edge cases, or inadequate error reporting mechanisms
- Error handling patterns and recommendations

**Source References**: Source code analysis, error logs, exception handling documentation

### 7. Configuration & Constants Analysis (Language-Specific)
**Task**: Expand and resolve all configuration values, constants, and magic numbers used throughout the component.

**Required Output**:
- Analyze and clearly explain how configuration values and constants influence code behavior
- Document control flow or data layout dependencies
- Identify any "magic numbers" or unclear constants
- Provide suggestions for improvement or standardization
- Configuration management recommendations

**Source References**: Source code analysis, configuration files, constants documentation

### 8. Resource Management Audit (Language-Specific)
**Task**: Identify and document every resource allocation and deallocation throughout the component.

**Required Output**:
- **For C**: Confirm matching pairs of malloc/free, file handle open/close operations
- **For COBOL**: Document file operations, database connections, and working storage usage
- **For shell scripts**: Document file descriptors, process management, and temporary file handling
- Flag any potential resource leaks or improper management patterns
- Resource management recommendations

**Source References**: Project structure files, source code analysis, resource monitoring tools, memory profilers

### 9. File System Operations (Component-Specific)
**Task**: Document all file operations performed by the component.

**Required Output**:
- List file paths and directories
- Specific file operations (move, rename, create, check, copy, delete)
- Generated files with descriptions and formats
- File permission requirements
- File operation error handling

**Source References**: Source code analysis, file system monitoring, I/O profiling

### 10. Component-Level Performance Considerations
**Task**: Identify performance-critical code segments within the component.

**Required Output**:
- Highlight bottlenecks (e.g., loops, file operations, memory use)
- Identify legacy inefficiencies needing modernization
- Recommend strategies for optimization post-migration
- Performance profiling recommendations

**Source References**: Performance profiling tools, execution time analysis, resource usage monitoring

### 11. Missing Files & Paths (Component-Specific)
**Task**: Document all missing files and paths that need to be created for the specific component to function.

**Required Output**:
- Use intelligent file name matching to distinguish between source files and compiled executables
- Identify compilation requirements
- Map script paths to actual project directories
- Suggest alternative sources for missing files if possible
- File dependency resolution

**Source References**: File system analysis, build scripts, dependency resolution tools

### 12. Maintenance and Operations (Component-Specific)
**Task**: Document how the component is configured, monitored, and troubleshooted.

**Required Output**:
- Configuration management aspects
- Key monitoring points during execution
- Common issues and their solutions
- Any existing or needed documentation for the specific component
- Operational procedures and runbooks

**Source References**: Operations documentation, runbooks, monitoring tools, incident reports

## Output Format
Create a comprehensive markdown report for each component with the following structure:

```markdown
# Component Analysis: [Component Name]

## Basic Information
- **File Name**: [filename]
- **Lines of Code**: [count]
- **Language**: [programming language]
- **Primary Purpose**: [description]

## Parameter Processing
[Parameter analysis and validation]

## Control Flow Analysis
[Control flow documentation and diagrams]

## Function Analysis
[Detailed function-by-function analysis]

## Data Structures & Memory
[Data structure and memory usage analysis]

## Error Handling
[Error handling patterns and edge cases]

## Configuration & Constants
[Configuration analysis and recommendations]

## Resource Management
[Resource allocation/deallocation audit]

## File Operations
[File system operations documentation]

## Performance Analysis
[Performance considerations and optimization recommendations]

## Missing Dependencies
[Missing files and paths analysis]

## Maintenance & Operations
[Operational procedures and documentation]

## Migration Recommendations
[Specific migration considerations for this component]

## Completion Status
- **Component Status**: Analyzed
- **Next Component**: [Next component to analyze]
```

## Completion Criteria
This phase is complete when:
1. All 12 analysis tasks have been completed for each component
2. Individual component reports have been generated
3. All components have been analyzed
4. Migration recommendations are provided for each component
5. Component-specific issues and risks are documented

## Next Phase
Upon completion, proceed to: **Phase 4: Modernization Strategy & Migration Planning**

## Instructions
1. Use the project overview and relationships analysis from previous phases
2. Analyze each component individually using all 12 analysis tasks
3. Generate individual component reports
4. Create a master component analysis summary
5. Confirm completion status
6. Provide the output file location for the next phase 