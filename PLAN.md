# Plan for Constructing the Fortran Compiler Test Suite

## Overview

The goal is to create test coverage for the **Fortran 2018 standard** (ISO/IEC 1539-1:2018), the latest version available in the Fortran Standards MCP server. The plan focuses on **subclause-level granularity** with emphasis on **advanced features**.

## Framework Overview

This test suite uses a YAML-driven framework for testing Fortran compilers. Each test case is a directory containing:

- **config.yml** - The test configuration (required)
- **Source files** - One or more `.f90` Fortran files
- **Other files** - Any additional files the test needs (data files, etc.)

Test directories are organized by category under `tests/`:
- `tests/basic/` - Core language elements
- `tests/conformance/` - Standard compliance
- `tests/control/` - Execution control
- `tests/io/` - Input/output
- `tests/intrinsics/` - Intrinsic procedures
- `tests/interop/` - C interoperability

### Running Tests

```bash
# Run all tests with gfortran (default)
python run_tests.py

# Run with a specific compiler
python run_tests.py -c ifx
python run_tests.py -c flang
python run_tests.py -c nagfor

# Verbose output (increase for more detail: -v, -vv, -vvv, -vvvv)
python run_tests.py -v
```

### Aggregating Results

```bash
# Compare multiple compilers
python aggregate_results.py results/gfortran results/intel --format markdown

# Group by feature
python aggregate_results.py results/gfortran --group-by feature
```

See the [README.md](README.md) for complete documentation on the framework and `config.yml` options.

## Standard Structure (Fortran 2018)

The standard is organized into **19 clauses** covering 8 conceptual areas:

| Area | Clauses | Test Directories |
|------|---------|------------------|
| High/low level concepts | 4, 5, 6 | - |
| Data concepts | 7, 8, 9 | `tests/basic/`, `tests/conformance/` |
| Computations | 10, 16, 17 | `tests/intrinsics/` |
| Execution control | 11 | `tests/control/` |
| Input/output | 12, 13 | `tests/io/` |
| Program units | 14, 15 | `tests/conformance/` |
| Interoperability with C | 18 | `tests/interop/` |
| Scoping/association | 19 | - |

## Recommended Test Directories and Coverage

### 1. `tests/basic/` - Core Language Elements

| Subclause | Topic | Existing Tests | Test Ideas |
|-----------|-------|----------------|------------|
| 5.1-5.3 | Program structure, statement types | `minimal/` | Main program structure, statement ordering, executable vs non-executable |
| 6.1-6.3 | Lexical elements, source form | `source_form/` | Free/fixed form, line structure, continuation |
| 7.1-7.4 | Intrinsic types, kind parameters | `environment/` | INTEGER, REAL, COMPLEX, CHARACTER, LOGICAL types |
| 7.5 | Derived types | - | Type definitions, components, type-bound procedures |
| 8.2-8.5 | Variables, attributes | `arguments/` | ATTRIBUTES: PARAMETER, TARGET, POINTER, ALLOCATABLE, VALUE |
| 9.5-9.7 | Arrays | - | Array declarations, allocatable arrays, pointers, sections |

### 2. `tests/conformance/` - Standard Compliance

| Subclause | Topic | Test Ideas |
|-----------|-------|------------|
| 4.1-4.4 | Syntax rules, constraints | Tests for syntax errors, constraint violations |
| 5.4.7 | Coarrays | Coarray declarations, cosubscripts, synchronization |
| 11.6 | Image control statements | SYNC IMAGES, SYNC ALL, ATOMIC DEFINE/REF |
| 14.2-14.3 | Modules, submodules, block data | Module use association, submodule inheritance |
| 15.4-15.6 | Procedure interfaces | Interface blocks, abstract interfaces, module procedures |

### 3. `tests/control/` - Execution Control

| Subclause | Topic | Existing Tests | Test Ideas |
|-----------|-------|----------------|------------|
| 11.1-11.5 | Constructs | `termination/` | IF, CASE, DO, WHERE, FORALL constructs |
| 11.6 | Image control | `image_execution/` | SYNC statements, atomic subroutines |
| 11.7 | Block construct | - | BLOCK constructs, local variables |

### 4. `tests/io/` - Input/Output

| Subclause | Topic | Existing Tests | Test Ideas |
|-----------|-------|----------------|------------|
| 12.1-12.5 | File operations | `file_connection/` | OPEN, CLOSE, INQUIRE, REWIND, BACKSPACE |
| 12.6-12.7 | Data transfer | `read_statement/` | READ, WRITE, PRINT statements |
| 13.1-13.3 | Format specifications | `write_list_directed/` | FORMAT statement, edit descriptors |
| 13.10 | List-directed I/O | - | List-directed formatting rules |

### 5. `tests/intrinsics/` - Intrinsic Procedures

| Class | Topic | Existing Tests | Test Ideas |
|-------|-------|----------------|------------|
| Inquiry functions | ARRAY_SIZE, LBOUND, UBOUND, etc. | `environment/` | Functions that query entity properties |
| Elemental functions | SIN, COS, EXP, etc. | - | Math and transformation functions |
| Transformational | RESHAPE, TRANSPOSE, SUM, etc. | - | Array transformation functions |
| Atomic/collective | ATOMIC_DEFINE, ATOMIC_REF, etc. | - | Coarray synchronization functions |

### 6. `tests/interop/` - C Interoperability

| Subclause | Topic | Existing Tests | Test Ideas |
|-----------|-------|----------------|------------|
| 18.1-18.4 | ISO_C_BINDING | `c_binding/` | C_PTR, C_FUNPTR, BIND(C) procedures |
| 18.5 | Fortran_binding.h | - | C descriptor manipulation |

## Priority Test Categories (Advanced Features Focus)

Based on the emphasis on advanced features, prioritize:

1. **Derived Types with Type Parameters**
   - Type parameter definition and specification
   - Parameterized derived types
   - Type-bound procedures

2. **Modules and Submodules**
   - USE statement variants
   - Public/private accessibility
   - Module procedure interfaces
   - Submodule inheritance

3. **Coarrays and Parallel Features**
   - Coarray declarations and access
   - SYNC IMAGES/ALL/MEMORY
   - ATOMIC_DEFINE and ATOMIC_REF
   - THIS_IMAGE, IMAGE_INDEX

4. **Pointer Features**
   - Pointer assignment and association
   - Pointer target attributes
   - Pointer subobjects

5. **Allocatable Features**
   - Dynamic allocation/deallocation
   - Allocatable components
   - Allocatable dummy arguments

6. **Interface Blocks**
   - Abstract interfaces
   - Generic interfaces
   - Defined I/O procedures

## Implementation Strategy

The implementation is organized into phases, with each phase targeting specific test directories and complexity levels.

### Phase 1: Foundation (Weeks 1-2)
**Target:** `tests/basic/`, `tests/control/`

- Complete basic type tests (integer, real, complex, character, logical)
- Expression and operator tests
- Control structure tests (IF, DO, CASE, WHERE, FORALL)
- Lexical elements and source form (free/fixed form, continuation)

### Phase 2: Advanced Data (Weeks 3-4)
**Target:** `tests/basic/`, `tests/conformance/`

- Derived types and type parameters
- Array features (sections, dynamic allocation, pointers)
- Variable attributes (PARAMETER, TARGET, POINTER, ALLOCATABLE, VALUE)

### Phase 3: Program Structure (Weeks 5-6)
**Target:** `tests/conformance/`

- Module and submodule tests
- Interface blocks
- Scoping and association
- Program unit structure (clauses 14-15)

### Phase 4: Special Features (Weeks 7-8)
**Target:** `tests/control/`, `tests/conformance/`, `tests/intrinsics/`, `tests/interop/`

- Coarray tests (clauses 5.4.7, 11.6, 18)
- C interoperability (clause 18)
- Intrinsic procedures:
  - Inquiry functions (ARRAY_SIZE, LBOUND, UBOUND, etc.)
  - Elemental functions (SIN, COS, EXP, etc.)
  - Transformational (RESHAPE, TRANSPOSE, SUM, etc.)
  - Atomic/collective (ATOMIC_DEFINE, ATOMIC_REF, etc.)

### Phase 5: I/O Comprehensive (Weeks 9-10)
**Target:** `tests/io/`

- File operations (OPEN, CLOSE, INQUIRE, REWIND, BACKSPACE)
- Data transfer (READ, WRITE, PRINT statements)
- Format specifications and edit descriptors
- List-directed I/O
- Namelists

## Tools for Test Creation

1. **Existing Tests as References**

   Look at existing test cases for patterns:
   - `tests/basic/arguments/config.yml` - Tests command-line arguments
   - `tests/io/file_connection/config.yml` - Tests file I/O with output file verification
   - `tests/io/read_statement/` - Various READ statement tests
   - `tests/io/write_list_directed/` - List-directed WRITE tests

   Each test directory contains a `config.yml` and one or more source files.

2. **Fortran Standards MCP** - Use `mcp__fortran-standards__search` and `mcp__fortran-standards__get_passage` to:
   - Retrieve exact syntax rules (e.g., `R732 type-param-def-stmt`)
   - Find examples in the standard
   - Verify constraint requirements

## Using the MCP Tools

To explore the standard and extract test-relevant information:

```python
# List available standards
mcp__fortran-standards__list_standards()

# Search for a topic
mcp__fortran-standards__search(
    query="definition of allocatable array",
    version_year="2018",
    top_k=10
)

# Get a specific passage by chunk_id
mcp__fortran-standards__get_passage(chunk_id="Fortran 2018 Standard_p98_f9e3c832")
```

### Practical MCP Usage Examples

**Example 1: Finding syntax rules for a feature**
```python
# Search for type bound procedure syntax
mcp__fortran-standards__search(
    query="type bound procedure syntax R1704",
    version_year="2018",
    top_k=5
)
```

**Example 2: Verifying a constraint**
```python
# Get the full text of a constraint to understand its scope
mcp__fortran-standards__get_passage(chunk_id="Fortran 2018 Standard_11_5_7_2_1_4a2b3c4d")
```

**Example 3: Finding examples**
```python
# Search for examples of coarray usage
mcp__fortran-standards__search(
    query="coarray example image_index",
    version_year="2018",
    top_k=5
)
```

## Detailed Process for Creating a Test Case

Before creating a test case, follow this systematic process to ensure accuracy and completeness:

### Step 1: Identify All Features Used in the Test Case

When analyzing a test case, look beyond the primary feature being tested and identify **all** Fortran features used:

| Primary Feature | Hidden Features That May Require Later Revisions |
|-----------------|---------------------------------------------------|
| `OPEN` statement | `NEW_UNIT=` specifier (F2008+), `STATUS=`, `ACCESS=`, `FORM=` clauses |
| `WRITE` statement | `FORMAT=` specifier, `ADVANCE=` specifier (F2008+), `SIZE=` specifier (F2018+) |
| `ALLOCATABLE` attribute | May require F2003+ for arrays with dynamic allocation |
| `POINTER` attribute | Pointer assignment, target association rules |
| `TYPE()` intrinsic | May require F2008+ for polymorphic entities |
| `ASSOCIATE` construct | F2003+ construct for aliasing |
| `BLOCK` construct | F2008+ scoped block |
| Coarray syntax (`[*]`) | F2008+ coarray features |
| `SYNC` statements | F2008+ image synchronization |

**Example:** The `file_connection` test case uses `OPEN` and `WRITE`, but if it uses `NEW_UNIT=`, this requires **Fortran 2008** as the minimum revision, not an earlier standard.

### Step 2: Determine the Minimum Fortran Revision

Use the Fortran Standards MCP to verify which revision introduced each feature:

```python
# Search for a specific feature
mcp__fortran-standards__search(
    query="NEW_UNIT open specifier",
    version_year="2018",
    top_k=5
)

# Compare passages across standards to find when feature was introduced
# First check 2018
mcp__fortran-standards__search(
    query="NEW_UNIT in OPEN statement",
    version_year="2018",
    top_k=3
)

# Then check 2008
mcp__fortran-standards__search(
    query="NEW_UNIT in OPEN statement",
    version_year="2008",
    top_k=3
)

# If not in 2008, check 2003
mcp__fortran-standards__search(
    query="NEW_UNIT in OPEN statement",
    version_year="2003",
    top_k=3
)
```

The minimum revision is the **earliest** standard that contains all features used in the test case.

### Step 3: Extract Feature Sections and Subclauses

Once the revision is determined, identify all relevant sections:

```python
# Get the full text for each relevant section
# Example: For file connection features in F2018
mcp__fortran-standards__get_passage(chunk_id="Fortran 2018 Standard_12_5_6_2_3_6f7c8a1d")
mcp__fortran-standards__get_passage(chunk_id="Fortran 2018 Standard_12_5_6_2_4_3e2f9b2c")

# Search for examples related to your feature
mcp__fortran-standards__search(
    query="example OPEN NEW_UNIT",
    version_year="2018",
    top_k=5
)
```

### Step 4: Populate config.yml Metadata

Use the information gathered to fill in all required fields:

```yaml
description: "Tests file connection using NEW_UNIT= specifier"
requires_revision: "Fortran 2008"  # Based on MCP analysis
feature_sections: ["12.5.6.2"]  # FROM MCP - the specific subclauses used
features: ["file connection", "NEW_UNIT specifier", "OPEN statement", "WRITE statement"]
source_files: ["test.f90"]
expected:
  compile: true
  normal_termination: true
```

### Step 5: Feature Naming Conventions

When populating the `features` array, use consistent naming with existing tests:

**Existing feature names in use:**
| Feature | Test Case |
|---------|-----------|
| `"IO"` | File I/O operations |
| `"write"` | WRITE statement |
| `"list-directed"` | List-directed I/O |
| `"open"` | OPEN statement |
| `"command-line"` | Command-line arguments |
| `"print"` | PRINT statement |
| `"coarray"` | Coarray Fortran features |
| `"error stop"` | ERROR STOP statement |
| `"C-interop"` | C interoperability |
| `"environment-variable"` | Environment variables |
| `"default-output-unit"` | Default output unit |

**Guidelines:**
1. Use **lowercase** with hyphens for multi-word features (e.g., `"list-directed"`, not `"List Directed"`)
2. Use **existing feature names** when they apply - e.g., use `"list-directed"` not `"list directed I/O"` or `"list_directed"`
3. If your test uses a combination, include multiple features (e.g., `["IO", "write", "list-directed", "open"]`)
4. For new features not yet used, create a consistent name and consider if other tests might use it

**Example:** The `file_connection` test uses `["IO", "write", "list-directed", "open"]` - these are the existing feature names that match what the test does.

### Step 6: Verify with Multiple Compilers

After constructing the test case, run it with multiple compilers:

```bash
# Run with gfortran
python run_tests.py -c gfortran

# Run with ifx (Intel Fortran)
python run_tests.py -c ifx

# Run with flang (LLVM)
python run_tests.py -c flang

# Run with nagfor (NAG Fortran)
python run_tests.py -c nagfor
```

**Interpretation:**
- **All compilers pass**: Test case is well-formulated and portable
- **All compilers fail**: Test case likely misunderstands the Fortran standard requirement
- **Some pass, some fail**: Expected - compilers have different feature support levels and bugs

**Important:** A test that fails on all compilers is not necessarily "wrong" - it may be testing a feature that no compiler fully implements. However, if compilers fail in consistent ways, the test case likely misinterprets the standard.

### Common Pitfalls to Avoid

1. **Assuming early revision based on primary feature**: Always check ALL features used in the test case
2. **Missing implied requirements**: e.g., using `ALLOCATABLE` with `ALLOCATE` implicitly requires F2003+
3. **Overlooking specifier requirements**: Some specifiers in statements were added in later revisions
4. **Inconsistent feature naming**: Use existing lowercase-hyphenated names like `"list-directed"` instead of creating new variations
5. **Ignoring the framework's expected behavior options**: Use `compile_only`, `exit_code`, `stdout`, `stderr`, `output_files` appropriately rather than writing custom verification code

## Anatomy of a Good Test Case

A test case should be:
- **Small and focused** - Test a single feature, constraint, or syntax element
- **Self-contained** - All required files are in the test directory
- **Framework-managed** - Use the framework's expected behavior options rather than custom verification

### Test Case Structure

```
tests/
└── <category>/           # basic, io, control, conformance, interop, intrinsics
    └── <test_name>/      # e.g., array_reference
        ├── config.yml    # Required configuration file
        ├── source.f90    # Fortran source files (one or more)
        └── data.txt      # Any other required files
```

### config.yml Requirements

Minimal required content:
```yaml
description: "A brief description of what this test checks"
requires_revision: "Fortran 2003"
feature_sections: ["13.7"]
source_files: ["source.f90"]
expected:
  compile: true
  normal_termination: true
```

Use additional options as needed:
- `features` - Array of language features being tested
- `other_files` - Additional files needed by the test
- `command_line_arguments` - Command-line arguments for the executable
- `standard_input` - Standard input for the program
- `environment_variables` - Environment variables for execution
- `num_images` - Number of images for coarray Fortran
- `compile_only` - Don't run the executable after compiling
- `compiler_error` - Regex patterns for expected compiler errors
- `stdout`, `stderr`, `either_output` - Output pattern matching
- `output_files` - File content verification

### When to Use This Approach

**Use this framework when:**
- Testing specific Fortran features against the standard
- Comparing compiler behavior across multiple compilers
- Validating constraint violations or syntax errors

**Consider alternatives when:**
- Testing compiler-specific extensions (use `uses_extension: true`)
- Testing optional features (use `uses_optional_feature: true`)

## Notes on Test Organization

- Each test should be small and focused on a single feature, constraint, or syntax element
- Tests should be placed in appropriate subdirectories under `tests/`
- Each test requires a `config.yml` file with the appropriate attributes
- The framework supports:
  - Compilation-only tests (`compile_only: true`)
  - Runtime tests with output checking
  - Error message validation for invalid code
  - Command-line arguments, environment variables, and file I/O support
