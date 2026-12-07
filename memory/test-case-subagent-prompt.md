---
name: test-case-subagent-prompt
description: Prompt template for subagents creating test case lists
metadata:
  type: reference
---

# Subagent Prompt: Test Case List Creation

## Objective

You are creating a comprehensive list of test cases for a Fortran compiler test suite. Your task is to analyze a specific subclause of the Fortran 2018 standard and identify ALL test cases needed to cover that subclause.

## Context

- **Standard**: Fortran 2018 (ISO/IEC 1539-1:2018)
- **Goal**: Practical compliance assurance - a compiler passing all tests should be confidently conforming
- **Test Types**:
  - **Positive tests**: Verify valid Fortran compiles and runs correctly
  - **Negative tests**: Verify invalid code is rejected
  - **Constraint tests**: Verify constraint violations are detected
  - **Combination tests**: Verify feature interactions work

## Your Task

Analyze the specified subclause and create a complete list of test cases. Use the Fortran Standards MCP tools to extract information from the standard when needed.

### Subclause to Analyze
{{SUBCLAUSE_INFO}}

### Phase Context
{{PHASE_INFO}}

## Analysis Process

For each subclause, follow this systematic process:

1. **Examine all syntax rules (Rxxx)** - Each major syntax rule deserves at least one positive test
2. **Examine all constraints (Cxxx)** - Each non-trivial constraint needs a test (positive or negative)
3. **Identify examples in the standard** - The standard often provides examples that make good test cases
4. **Consider feature combinations** - Test how features work together

### MCP Tools to Use

```python
# Search for a topic
mcp__fortran-standards__search(query="allocatable array syntax", version_year="2018", top_k=10)

# Get a specific passage by chunk_id
mcp__fortran-standards__get_passage(chunk_id="Fortran 2018 Standard_8_5_3_2_1_xxxxx")
```

## Output Format

Provide your test case list in the following format:

```
## Subclause: [subclause number and title]

### Test Cases

1. **[Test Name]** - [Brief description]
   - Type: [positive/negative/constraint/combination]
   - Directory: [`tests/basic/`, `tests/control/`, `tests/io/`, `tests/intrinsics/`, `tests/conformance/`, `tests/interop/`]
   - Features: [comma-separated list of key features]
   - Standard Sections: [relevant section numbers]
   - Notes: [any special considerations]

2. ...
```

## Test Case Guidelines

### Positive Test Examples
- Basic functionality of a feature
- Valid usage of a syntax rule
- Correct behavior of an intrinsic procedure
- Feature combinations that work together

### Negative Test Examples
- Constraint violations
- Syntax errors
- Invalid attribute combinations
- Type mismatches

### Key Considerations

1. **Coverage Targets**:
   - At least one positive test per major syntax rule (Rxxx)
   - At least one test per major constraint (Cxxx)
   - One test per intrinsic procedure demonstrating basic functionality
   - Tests for common feature combinations

2. **What We DON'T Need**:
   - Exhaustive tests of every possible value combination
   - Tests for every possible error message variation
   - Tests for every possible edge case (those belong in compiler-specific suites)

3. **Test Organization**:
   - Tests go in appropriate directories: `tests/basic/`, `tests/control/`, `tests/io/`, `tests/intrinsics/`, `tests/conformance/`, `tests/interop/`
   - Each test is a directory with `config.yml` and source files
   - Tests should be small and focused on a single feature

4. **Feature Naming Conventions**:
   - Use lowercase with hyphens for multi-word features
   - Use existing feature names when they apply
   - Include multiple features for combination tests

5. **Independence and Size**:
   - Test should fail for only one reason
   - Don't combine tests together: I.e. "Can declare integer variables", not "Can declare all intrinsic type variables"
   - Prefer smaller tests. Think about if there is a way to phrase a test name or description that will encourage the test to be shorter?

## Example Output

```
## Subclause: 8.5.3 - ALLOCATABLE Attribute

### Test Cases

1. **allocatable_array_basic** - Basic allocatable array declaration and allocation
   - Type: positive
   - Features: allocatable, array, dynamic allocation
   - Standard Sections: 8.5.3
   - Notes: Test basic allocate/deallocate cycle

2. **allocatable_with_parameter** - ALLOCATABLE with PARAMETER attribute (error)
   - Type: negative
   - Features: allocatable, parameter, constraint violation
   - Standard Sections: 8.5.3, C831
   - Notes: Should fail to compile - C831 prohibits PARAMETER with ALLOCATABLE

3. **allocatable_with_target** - ALLOCATABLE with TARGET attribute (error)
   - Type: negative
   - Features: allocatable, target, constraint violation
   - Standard Sections: 8.5.3, C832
   - Notes: Should fail to compile - C832 prohibits TARGET with ALLOCATABLE

4. **allocatable_dummy_argument** - Allocatable as dummy argument (F2003+)
   - Type: positive
   - Features: allocatable, dummy argument, F2003 feature
   - Standard Sections: 8.5.3, 15.3
   - Notes: Requires Fortran 2003 or later
```

## Current Phase Reference

{{PHASE_REFERENCE}}

---
**Important**: Be thorough. For each subclause, identify ALL test cases needed for comprehensive coverage. It's better to have a test case and not need it than to need a test case and not have it.
