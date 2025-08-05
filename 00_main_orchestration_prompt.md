# Legacy Migration Analysis - Main Orchestration Prompt

## Overview
This is the main orchestration prompt for conducting a comprehensive legacy migration analysis. It coordinates the execution of all analysis phases in sequence, with the ability to call individual prompts directly or proceed through the complete analysis workflow.

## Execution Flow
The analysis follows this sequence:
1. **Project-Level Overview & Context** - High-level project understanding
2. **Inter-Component Relationships & System-Wide Analysis** - System-wide dependencies and relationships
3. **Detailed Component-Level Analysis** - Individual component deep-dive
4. **Modernization Strategy & Migration Planning** - Migration strategy and planning

## Usage Instructions

### Sequential Execution
To run the complete analysis workflow:
1. Start with this prompt
2. Confirm completion of each phase before proceeding to the next
3. Each phase will provide a completion status that enables the next phase

### Direct Execution
To run a specific analysis phase directly:
- Use the specific prompt file for that phase
- Each phase can be executed independently

## Phase Completion Tracking

### Phase 1: Project-Level Overview
- **Status**: [ ] Not Started / [ ] In Progress / [ ] Completed
- **Next Phase**: Inter-Component Relationships & System-Wide Analysis
- **Prompt File**: `01_project_overview_prompt.md`

### Phase 2: Inter-Component Relationships
- **Status**: [ ] Not Started / [ ] In Progress / [ ] Completed
- **Next Phase**: Detailed Component-Level Analysis
- **Prompt File**: `02_relationships_analysis_prompt.md`

### Phase 3: Component-Level Analysis
- **Status**: [ ] Not Started / [ ] In Progress / [ ] Completed
- **Next Phase**: Modernization Strategy & Migration Planning
- **Prompt File**: `03_component_analysis_prompt.md`

### Phase 4: Modernization Strategy
- **Status**: [ ] Not Started / [ ] In Progress / [ ] Completed
- **Next Phase**: Analysis Complete
- **Prompt File**: `04_migration_strategy_prompt.md`

## Analysis Parameters
- **Project Path**: [To be specified]
- **Target Technology**: C#/.NET
- **Analysis Scope**: [To be specified]
- **Output Format**: Markdown with Mermaid diagrams

## Instructions
1. Specify the project path and analysis scope
2. Begin with Phase 1: Project-Level Overview
3. Confirm completion before proceeding to next phase
4. Each phase will generate its own output file
5. Final output will be a comprehensive migration analysis report

## Next Action
To begin the analysis, please specify:
- Project path to analyze
- Analysis scope (full project or specific components)
- Any specific focus areas or constraints

Then proceed to Phase 1: Project-Level Overview. 