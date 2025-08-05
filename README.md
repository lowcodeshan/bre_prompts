# Legacy Migration Analysis Prompt System

## Overview
This directory contains a comprehensive set of prompts for conducting legacy migration analysis. The system is designed to break down the complex analysis process into manageable phases, with each phase building upon the previous one.

## Prompt Structure

### Main Orchestration Prompt
- **File**: `00_main_orchestration_prompt.md`
- **Purpose**: Coordinates the execution of all analysis phases
- **Usage**: Start here for sequential execution or to understand the overall workflow

### Phase 1: Project Overview
- **File**: `01_project_overview_prompt.md`
- **Purpose**: High-level project understanding and structure analysis
- **Prerequisites**: None
- **Output**: Project structure, technology stack, architecture diagrams

### Phase 2: Relationships Analysis
- **File**: `02_relationships_analysis_prompt.md`
- **Purpose**: System-wide dependencies and component relationships
- **Prerequisites**: Phase 1 completion
- **Output**: Dependency analysis, data flow mapping, execution flow

### Phase 3: Component Analysis
- **File**: `03_component_analysis_prompt.md`
- **Purpose**: Detailed analysis of individual components
- **Prerequisites**: Phases 1 and 2 completion
- **Output**: Individual component reports with detailed analysis

### Phase 4: Migration Strategy
- **File**: `04_migration_strategy_prompt.md`
- **Purpose**: Migration planning and strategy development
- **Prerequisites**: All previous phases completion
- **Output**: Migration strategy, implementation plan, testing approach

### Progress Tracking
- **File**: `completion_tracker.md`
- **Purpose**: Track progress across all phases
- **Usage**: Update status as phases are completed

## Usage Instructions

### Sequential Execution (Recommended)
1. Start with `00_main_orchestration_prompt.md`
2. Specify project path and analysis scope
3. Execute Phase 1: Project Overview
4. Confirm completion and proceed to Phase 2
5. Continue through all phases in sequence
6. Use `completion_tracker.md` to monitor progress

### Direct Phase Execution
- Each phase can be executed independently
- Ensure prerequisites are met before executing a phase
- Use the specific prompt file for the desired phase

### Input Requirements
For each phase, you'll need to specify:
- **Project Path**: Path to the legacy project to analyze
- **Analysis Scope**: Full project or specific components
- **Target Technology**: C#/.NET (default)
- **Focus Areas**: Any specific areas of concern

### Output Format
Each phase generates:
- Comprehensive markdown reports
- Mermaid diagrams for visual representation
- Specific analysis outputs as defined in each prompt
- Completion status for next phase progression

## Phase Dependencies

```
Phase 1 (Project Overview)
    ↓
Phase 2 (Relationships Analysis)
    ↓
Phase 3 (Component Analysis)
    ↓
Phase 4 (Migration Strategy)
```

## Final Deliverables
Upon completion of all phases, you'll have:
1. **Project Overview Analysis** - High-level system understanding
2. **Relationships Analysis** - System-wide dependencies and data flow
3. **Component Analysis Reports** - Detailed analysis of each component
4. **Migration Strategy Plan** - Comprehensive migration planning
5. **Master Analysis Report** - Combined comprehensive report

## Best Practices

### Before Starting
1. Ensure you have access to the complete legacy codebase
2. Identify key stakeholders and business requirements
3. Define success criteria for the migration
4. Set up appropriate analysis environment

### During Execution
1. Update the completion tracker after each phase
2. Document any issues or blockers encountered
3. Validate outputs before proceeding to next phase
4. Maintain consistent naming conventions for output files

### After Completion
1. Review all deliverables for completeness
2. Validate migration strategy against business requirements
3. Share results with stakeholders
4. Plan next steps based on analysis findings

## Troubleshooting

### Common Issues
- **Missing Dependencies**: Document in completion tracker and proceed if possible
- **Incomplete Analysis**: Re-run specific phase with additional focus areas
- **Output File Issues**: Check file permissions and directory structure

### Getting Help
- Review the specific prompt file for detailed instructions
- Check completion tracker for current status
- Ensure all prerequisites are met before proceeding

## File Structure
```
bre_prompts/
├── 00_main_orchestration_prompt.md
├── 01_project_overview_prompt.md
├── 02_relationships_analysis_prompt.md
├── 03_component_analysis_prompt.md
├── 04_migration_strategy_prompt.md
├── completion_tracker.md
└── README.md
```

## Next Steps
1. Choose your execution approach (sequential or direct)
2. Start with the main orchestration prompt or specific phase prompt
3. Follow the instructions in each prompt file
4. Update progress in the completion tracker
5. Generate final deliverables for migration planning 