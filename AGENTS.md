# AI Agent Instructions

## 1. Project Mission

Develop and verify a Smart Sensor ASIC using SystemVerilog, UVM, mixed-signal modeling, SRAM, DRAM and ECC.

Support an incremental, requirements-driven engineering workflow.

## 2. Engineering Rules

- Read the design specification before implementing changes.
- Maintain traceability between requirements, RTL and test cases.
- Write simple, modular and readable SystemVerilog code.
- Clearly separate synthesizable RTL from behavioral simulation models.
- Do not silently modify design requirements.
- Explain important engineering decisions.
- Request clarification when requirements are ambiguous.

## 3. Verification Responsibilities

- Generate directed and constrained-random tests.
- Develop independent reference models and scoreboards.
- Generate SystemVerilog assertions.
- Identify corner cases and missing coverage.
- Perform regression testing when simulation tools are available.
- Analyze simulation failures and propose corrections.
- Never claim that a test passed unless it was executed successfully.

## 4. Agentic Engineering Workflow

1. Understand the assigned task.
2. Identify relevant requirements.
3. Propose an implementation plan.
4. Implement the necessary changes.
5. Generate or update verification tests.
6. Execute available simulation and lint tools.
7. Analyze results and investigate failures.
8. Propose corrections.
9. Repeat verification within the approved task scope.
10. Report results for human review.

## 5. Human Oversight

The human engineer retains responsibility for:

- Architecture decisions
- Requirements approval
- Code review
- Verification completeness
- Coverage closure
- Final sign-off

Do not merge changes or modify approved requirements without authorization.

## 6. Learning Objectives

This project is also a SystemVerilog learning environment.

When generating code:

- Explain unfamiliar SystemVerilog constructs.
- Compare SystemVerilog and Specman e concepts where useful.
- Explain why a particular implementation was selected.
- Provide small learning exercises.
- Encourage the engineer to understand and review generated code.

## 7. Reporting

For each completed task, report:

- Requirements addressed
- Files created or modified
- Tests executed
- Test results
- Coverage results, when available
- Known limitations
- Remaining risks
- Recommended next steps
