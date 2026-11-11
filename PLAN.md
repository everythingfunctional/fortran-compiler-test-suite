# Plan for Constructing the Fortran Compiler Test Suite

## Overview

The goal is to create test coverage for the **Fortran 2018 standard** (ISO/IEC 1539-1:2018), the latest version available in the Fortran Standards MCP server. The plan focuses on **subclause-level granularity** with emphasis on **advanced features**.

## Coverage Strategy

### What "Full Coverage" Means for This Test Suite

Complete 100% coverage of the Fortran standard is infeasible. Instead, this test suite aims for **practical compliance assurance** - a compiler that passes all tests should be confidently conforming to the standard.

**Coverage targets by category:**

1. **Syntax Rules**: At least one positive test per major syntax rule (Rxxx)
2. **Constraints**: At least one test per major constraint (Cxxx) that can be tested programmatically
3. **Intrinsic Procedures**: One test per intrinsic function/subroutine demonstrating basic functionality
4. **Feature Combinations**: Tests for common combinations of features (e.g., allocatable arrays with pointers)

**What we DON'T need:**
- Exhaustive tests of every possible value combination
- Tests for every possible error message variation
- Tests for every possible edge case (those belong in compiler-specific test suites)

### Test Case Types

| Type | Purpose | Example |
|------|---------|---------|
| **Positive test** | Verify valid Fortran compiles and runs correctly | Test a DO loop executes the expected number of times |
| **Negative test** | Verify invalid code is rejected | Test that a missing END statement is caught |
| **Constraint test** | Verify constraint violations are detected | Test that an allocatable must be a variable |
| **Combination test** | Verify feature interactions work | Test allocatable arrays in modules |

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

| Subclause | Topic | Existing Tests | Priority | Test Ideas (Positive + Negative) |
|-----------|-------|----------------|----------|----------------------------------|
| **5.1-5.3** | Program structure, statement types | `minimal/` | **P1** | Main program structure, statement ordering, executable vs non-executable |
| **6.1-6.3** | Lexical elements, source form | `source_form/` | **P1** | Free/fixed form, line structure, continuation |
| **7.1-7.4** | Intrinsic types, kind parameters | `environment/` | **P1** | INTEGER, REAL, COMPLEX, CHARACTER, LOGICAL types |
| **7.5** | Derived types | - | **P2** | Type definitions, components, type-bound procedures |
| **8.1-8.5** | Variables, attributes | `arguments/` | **P1** | ATTRIBUTES: PARAMETER, TARGET, POINTER, ALLOCATABLE, VALUE |
| **8.6-8.19** | Additional attributes | - | **P2** | ASYNCHRONOUS, CONTIGUOUS, DIMENSION, EXTERNAL, INTENT, INTRINSIC, OPTIONAL, PROTECTED, SAVE, VOLATILE |
| **9.1-9.4** | Data objects, designators | - | **P2** | Variable references, array elements, structure components |
| **9.5-9.7** | Arrays | - | **P1** | Array declarations, allocatable arrays, pointers, sections |

**Notes:**
- **P1** = Priority 1 (must have for basic compliance)
- **P2** = Priority 2 (should have for full confidence)
- Subclauses 7.1-7.4 cover intrinsic types (INTEGER, REAL, COMPLEX, CHARACTER, LOGICAL)
- Subclauses 8.x cover all attribute types
- Subclauses 9.x cover arrays, array sections, and array operations

### 2. `tests/conformance/` - Standard Compliance

| Subclause | Topic | Priority | Test Ideas (Positive + Negative) |
|-----------|-------|----------|----------------------------------|
| **4.1-4.4** | Syntax rules, constraints | **P1** | Tests for syntax errors, constraint violations per Rxxx and Cxxx |
| **4.8** | Program units | **P1** | Main programs, functions, subroutines, modules, block data |
| **5.4.7** | Coarrays | **P3** | Coarray declarations, cosubscripts, synchronization |
| **11.6** | Image control statements | **P3** | SYNC IMAGES, SYNC ALL, ATOMIC DEFINE/REF |
| **14.2** | Modules | **P1** | Module structure, USE statement, access controls, module procedures |
| **14.3** | Submodules | **P2** | Submodule structure, parent module association |
| **14.4** | Block data | **P2** | Named and unnamed block data |
| **15.1-15.3** | Subprogram interfaces | **P2** | Dummy arguments, interfaces, procedure entities |
| **15.4-15.6** | Interface blocks | **P2** | Interface blocks, abstract interfaces, module procedures |
| **19.x** | Scoping and association | **P2** | Name resolution, scope rules, association rules |

**Notes:**
- Clause 4 defines syntax rules (Rxxx) and constraints (Cxxx) - test each major rule
- Clause 14 covers modules which are fundamental to Fortran programs
- Clause 15 covers interfaces which are critical for procedure contracts
- Clause 19 covers scoping which affects name resolution

### 3. `tests/control/` - Execution Control

| Subclause | Topic | Existing Tests | Priority | Test Ideas (Positive + Negative) |
|-----------|-------|----------------|----------|----------------------------------|
| **11.1** | Block constructs | - | **P1** | BLOCK constructs, local variables |
| **11.2** | IF constructs | `termination/` | **P1** | IF-THEN-ELSE, nested IFs, logical expressions |
| **11.3** | CASE constructs | - | **P1** | SELECT CASE with different types and ranges |
| **11.4** | DO constructs | - | **P1** | DO loops, DO CONCURRENT, loop control |
| **11.5** | WHERE constructs | - | **P2** | WHERE, ELSEWHERE, array assignments |
| **11.6** | Image control | `image_execution/` | **P3** | SYNC statements, atomic subroutines |
| **11.7** | Block construct | - | **P2** | BLOCK constructs, local variables |

**Notes:**
- DO loops are fundamental to programming - ensure multiple test variants
- WHERE constructs test array operations
- Image control is for coarray Fortran (parallel) - priority depends on target compiler support

### 4. `tests/io/` - Input/Output

| Subclause | Topic | Existing Tests | Priority | Test Ideas (Positive + Negative) |
|-----------|-------|----------------|----------|----------------------------------|
| **12.1-12.3** | File connection | `file_connection/` | **P1** | OPEN, CLOSE, INQUIRE with various specifiers |
| **12.4** | File positioning | - | **P2** | REWIND, BACKSPACE, ENDFILE |
| **12.5** | File inquiry | - | **P2** | INQUIRE statement for file status |
| **12.6** | Data transfer | `read_statement/` | **P1** | READ, WRITE, PRINT with various formats |
| **12.7** | Namelists | - | **P3** | NAMELIST read/write operations |
| **13.1-13.3** | Format specifications | `write_list_directed/` | **P1** | FORMAT statement, edit descriptors |
| **13.4-13.9** | Edit descriptors | - | **P2** | I, F, E, G, A, L, D edit descriptors |
| **13.10** | List-directed I/O | - | **P2** | List-directed formatting rules |
| **13.11** | Specified output | - | **P2** | WRITE to CHARACTER variables |
| **13.12** | External files | - | **P2** | File operations on external files |

**Notes:**
- I/O is critical for Fortran's scientific computing use case
- FORMAT statements are complex - test various edit descriptors
- Namelists are optional in Fortran 2018 - may be P3 priority

### 5. `tests/intrinsics/` - Intrinsic Procedures

| Class | Topic | Priority | Test Ideas (Positive + Negative) |
|-------|-------|----------|----------------------------------|
| **Array inquiry** | ARRAY_SIZE, LBOUND, UBOUND, SHAPE, SIZE, etc. | **P1** | Functions that query array properties |
| **Numeric inquiry** | EPSILON, PRECISION, RANGE, TINY, etc. | **P1** | Functions that query numeric properties |
| **Type inquiry** | KIND, LEN, TYPE, IS_IOLENGTH | **P1** | Functions that query type properties |
| **Character** | INDEX, SCAN, VERIFY, LEN_TRIM, etc. | **P1** | String manipulation functions |
| **Date and time** | DATE_AND_TIME | **P2** | Date/time functions |
| **Math** | SIN, COS, EXP, LOG, SQRT, etc. | **P1** | Elementary math functions |
| **Transformational** | RESHAPE, TRANSPOSE, PACK, UNPACK | **P1** | Array transformation functions |
| **Numeric** | ABS, MOD, AINT, ANINT, etc. | **P1** | Numeric manipulation functions |
| **Logical** | AND, OR, NOT, XOR, EQV, NEQV | **P1** | Logical operations |
| **Transfer** | TRANSFER, VERIFY | **P2** | Data transfer functions |
| **Pointer** | ASSOCIATED | **P2** | Pointer association status |
| **Atomic** | ATOMIC_DEFINE, ATOMIC_REF | **P3** | Coarray synchronization |
| **Collective** | CO_SUM, CO_BROADCAST, etc. | **P3** | Coarray collective operations |

**Notes:**
- Intrinsics are covered in clause 16 and ISO_C_BINDING module
- Test each intrinsic function with basic usage patterns
- Include both elemental and transformational functions

### 6. `tests/interop/` - C Interoperability

| Subclause | Topic | Existing Tests | Priority | Test Ideas (Positive + Negative) |
|-----------|-------|----------------|----------|----------------------------------|
| **18.1** | ISO_C_BINDING | `c_binding/` | **P2** | C_PTR, C_FUNPTR, C_NULL_PTR, C_NULL_FUNPTR |
| **18.2** | C_INT, C_FLOAT, etc. | - | **P2** | C-interoperable kinds |
| **18.3** | BIND(C) | - | **P2** | BIND(C) procedures and structures |
| **18.4** | C_ASSOCIATED, C_F_POINTER | - | **P2** | Pointer conversion functions |
| **18.5** | C descriptor | - | **P3** | C descriptor manipulation |

**Notes:**
- C interoperability is important for modern Fortran but may not be supported by all compilers
- Priority P2 for compilers that support C interop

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

## Identifying Test Cases for Each Feature

### Process for Extracting Test Cases from the Standard

When analyzing a subclause to create tests, follow this systematic process:

1. **Extract all syntax rules (Rxxx)** - Each major syntax rule deserves at least one positive test
2. **Extract all constraints (Cxxx)** - Each non-trivial constraint needs a test (positive or negative)
3. **Identify examples in the standard** - The standard often provides examples that make good test cases
4. **Consider feature combinations** - Test how features work together

### Example: Extracting Tests from Clause 7 (Data Types)

#### From 7.4 (Intrinsic Types):

**Syntax Rules (examples):**
- R720 `int-literal-constant is digit-string _ kind-param`
- R721 `real-literal-constant is digit-string _ kind-param`
- R722 `char-literal-constant is 'characters'` or `"characters"`
- R723 `logical-literal-constant is .TRUE. _ kind-param` or `.FALSE. _ kind-param`

**Constraints (examples):**
- C724 "A kind parameter shall be a positive integer"
- C725 "A kind parameter shall be a processor-dependent value"

**Test cases to create:**
1. Integer literal with different kind parameters
2. Real literal with exponential notation
3. Character literal with single and double quotes
4. Logical literal with .TRUE. and .FALSE.
5. Invalid kind parameter (negative) - negative test

### Example: Extracting Tests from Clause 8 (Attributes)

#### From 8.5.3 (ALLOCATABLE Attribute):

**Syntax Rules:**
- R834 `allocatable-decl is object-name ( , object-name ) ...`

**Constraints:**
- C830 "An allocatable object shall be a variable"
- C831 "An allocatable object shall not have the PARAMETER attribute"
- C832 "An allocatable object shall not have the TARGET attribute"
- C833 "An allocatable object shall not be a coarray"

**Test cases to create:**
1. Allocatable array declaration and use (positive)
2. Allocatable with PARAMETER attribute - negative test
3. Allocatable with TARGET attribute - negative test
4. Allocatable as coarray - negative test
5. Allocatable dummy argument (F2003+)

### Example: Extracting Tests from 9.5 (Arrays)

**Key concepts to test:**
- Array declarations (explicit-shape, assumed-shape, allocatable, pointer)
- Array sections (subscripts, triplets)
- Array assignment
- Array operations (+, *, etc.)

**Test cases:**
1. Explicit-shape array
2. Assumed-shape array (dummy argument)
3. Allocatable array with allocate/deallocate
4. Pointer array with association
5. Array section with subscript triplet
6. Array assignment with different shapes
7. Conformable array operations

## Implementation Strategy

The implementation is organized into phases, with each phase targeting specific test directories and complexity levels.

### Phase 1: Foundation (Weeks 1-2)
**Target:** `tests/basic/`, `tests/control/`

- **Data Types (7.1-7.4):** INTEGER, REAL, COMPLEX, CHARACTER, LOGICAL types with various kind parameters
- **Expressions (10.x):** Arithmetic, logical, relational, string concatenation
- **Control Structures (11.x):** IF-THEN-ELSE, DO loops, CASE constructs
- **Basic Arrays (9.5):** Simple array declarations and operations
- **Source Form (6.x):** Free/fixed form, continuation lines, statement ordering

**Done when:** All basic type tests pass, all control structures work, I/O basic operations work

### Phase 2: Variables and Attributes (Weeks 2-3)
**Target:** `tests/basic/`

- **Variables (8.1-8.5):** PARAMETER, TARGET, POINTER, ALLOCATABLE, VALUE attributes
- **Additional Attributes (8.6-8.19):** ASYNCHRONOUS, CONTIGUOUS, DIMENSION, EXTERNAL, INTENT, INTRINSIC, OPTIONAL, PROTECTED, SAVE, VOLATILE
- **Array Attributes (8.5.8):** Allocatable arrays, pointer arrays, assumed-shape arrays
- **Derived Types (7.5):** Type definitions, components, access controls

**Done when:** All attribute combinations compile and run correctly, derived types work as expected

### Phase 3: Arrays and Array Operations (Weeks 3-4)
**Target:** `tests/basic/`

- **Array Declarations (9.3):** Explicit-shape, assumed-shape, allocatable, pointer arrays
- **Array Sections (9.5.3):** Subscripts, subscript triplets, array slicing
- **Array Assignment (10.9):** Conformable and non-conformable assignments
- **Array Operations (10.11):** Array-valued expressions, intrinsic operations
- **Array Constructors (7.8):** Array constructors with explicit values

**Done when:** All array operations work correctly including complex array sections

### Phase 4: Program Structure (Weeks 4-5)
**Target:** `tests/conformance/`

- **Program Units (4.8, 14.1):** Main programs, functions, subroutines
- **Modules (14.2):** Module structure, USE statement, PUBLIC/PRIVATE
- **Submodules (14.3):** Submodule structure, parent association
- **Block Data (14.4):** Named and unnamed block data
- **Scoping (19.x):** Name resolution, scope rules

**Done when:** All module and scoping features work correctly across multiple files

### Phase 5: Procedure Interfaces (Weeks 5-6)
**Target:** `tests/conformance/`

- **Dummy Arguments (15.3):** Intent, optional, value attributes
- **Interface Blocks (15.4):** Explicit and abstract interfaces
- **Module Procedures (15.5):** Module procedures and generic interfaces
- **Procedure Entities (15.6):** Procedure pointers, external procedures

**Done when:** All interface features work correctly including generic interfaces

### Phase 6: Execution Control (Weeks 6-7)
**Target:** `tests/control/`

- **Block Constructs (11.7):** BLOCK constructs with local variables
- **WHERE Constructs (11.5):** WHERE, ELSEWHERE with array operations
- **FORALL Constructs (11.5):** FORALL statements and constructs
- **ASSOCIATE Constructs (19.5):** Name association
- **SELECT RANK (19.6):** Rank association (F2018+)
- **SELECT TYPE (19.7):** Type association (F2003+)

**Done when:** All execution control constructs work correctly

### Phase 7: Intrinsic Procedures (Weeks 7-8)
**Target:** `tests/intrinsics/`

- **Array Inquiry (16.9):** LBOUND, UBOUND, SHAPE, SIZE, ARRAY_SIZE
- **Numeric Inquiry (16.9):** EPSILON, PRECISION, RANGE, TINY, HUGE
- **Type Inquiry (16.9):** KIND, LEN, TYPE, IS_IOLENGTH
- **Elemental Functions (16.9):** SIN, COS, EXP, LOG, SQRT, etc.
- **Transformational (16.9):** RESHAPE, TRANSPOSE, SUM, PRODUCT, etc.
- **Character (16.9):** INDEX, SCAN, VERIFY, LEN_TRIM
- **Numeric (16.9):** ABS, MOD, AINT, ANINT, INT, REAL
- **Logical (16.9):** AND, OR, NOT, XOR, EQV, NEQV

**Done when:** All intrinsic procedures work correctly with various argument types

### Phase 8: I/O Comprehensive (Weeks 8-9)
**Target:** `tests/io/`

- **File Operations (12.1-12.3):** OPEN, CLOSE, INQUIRE with various specifiers
- **File Positioning (12.4):** REWIND, BACKSPACE, ENDFILE
- **Data Transfer (12.6-12.7):** READ, WRITE, PRINT with formats
- **Format Specifications (13.1-13.3):** FORMAT statement, edit descriptors
- **List-directed I/O (13.10):** List-directed formatting rules
- **Namelist I/O (12.7):** NAMELIST read/write

**Done when:** All I/O operations work correctly including complex formats

### Phase 9: Advanced Features (Weeks 9-10)
**Target:** `tests/conformance/`, `tests/interop/`, `tests/intrinsics/`

- **Coarrays (5.4.7, 11.6, 18):** Coarray declarations, SYNC statements, atomic operations
- **C Interoperability (18.1-18.4):** ISO_C_BINDING, C_PTR, C_FUNPTR, BIND(C)
- **Type Parameters (7.5.10):** Parameterized derived types
- **Type Bound Procedures (7.5.11):** Type-bound procedures and operators
- **Polymorphism (15.2):** CLASS, SELECT TYPE, dynamic type

**Done when:** All advanced features work correctly

## What "Done" Looks Like

### Minimum Viable Compliance (MVC)

A compiler that passes all MVC tests demonstrates basic Fortran 2018 compliance:

| Category | Test Count | Coverage |
|----------|-----------|----------|
| Data Types | ~30 | All intrinsic types with basic kind parameters |
| Control Structures | ~20 | IF, DO, CASE with basic nesting |
| Arrays | ~25 | Basic declarations, sections, and operations |
| Modules | ~15 | Module structure and USE statement |
| I/O | ~20 | Basic file operations and format statements |
| **MVC Total** | **~110** | **Core language features** |

### Full Compliance

A compiler that passes all full compliance tests demonstrates complete Fortran 2018 compliance:

| Category | Test Count | Coverage |
|----------|-----------|----------|
| Data Types | ~50 | All types, kind parameters, and edge cases |
| Attributes | ~30 | All attribute combinations |
| Control Structures | ~35 | All constructs including WHERE, FORALL |
| Arrays | ~40 | All array types, sections, operations |
| Modules | ~25 | Modules, submodules, block data |
| Interfaces | ~20 | All interface constructs |
| Intrinsics | ~80 | All intrinsic procedures |
| I/O | ~40 | All I/O operations including formats |
| Advanced | ~30 | Coarrays, C interop, polymorphism |
| **Full Total** | **~310** | **All major standard features** |

### Test Coverage Metrics

For each syntax rule Rxxx in the standard:
- At least **1 positive test** demonstrating valid usage
- At least **1 negative test** for major constraint violations

For each constraint Cxxx:
- At least **1 test** (positive or negative) that can be tested programmatically

For each intrinsic procedure:
- At least **1 test** demonstrating basic functionality

**Note:** The actual number of tests may exceed these estimates due to:
- Multiple kind parameters per type
- Multiple feature combinations
- Edge cases for complex features

## Addressing Your Questions

### How to Split Subclauses into Features and Identify Test Cases

**Process:**
1. **Extract syntax rules (Rxxx)** - Each major syntax rule deserves at least one positive test
2. **Extract constraints (Cxxx)** - Each non-trivial constraint needs a test
3. **Identify examples in the standard** - The standard provides examples that make good tests
4. **Consider feature combinations** - Test how features work together

**Example for Clause 7 (Data Types):**
- R720-R723: Literal constants (integer, real, character, logical) - 4 positive tests
- C724-C725: Kind parameter constraints - 2 negative tests
- Examples in 7.4: Use existing examples as test cases

### What "Done" Looks Like for Full Coverage

**Complete 100% coverage is infeasible.** Instead, aim for **practical compliance assurance**:

**Minimum Viable Compliance (MVC):** ~110 tests
- All basic types with basic kind parameters
- All control structures with basic nesting
- Basic array operations
- Module structure and USE statement
- Basic I/O operations

**Full Compliance:** ~310 tests
- All types, kind parameters, and edge cases
- All attribute combinations
- All constructs including WHERE, FORALL
- All array types and operations
- Modules, submodules, block data
- All interface constructs
- All intrinsic procedures
- All I/O operations
- Coarrays, C interop, polymorphism

### Should We Have At Least One Positive and Negative Test per Syntax Rule?

**Yes, but with nuance:**
- **Syntax rules (Rxxx):** 1 positive test per major rule
- **Constraints (Cxxx):** 1 test per major constraint (positive or negative)
- **Minor constraints:** Skip if cannot be tested programmatically

**Examples:**
- R901 (array-decl): Positive test with valid declaration
- C830 (allocatable must be variable): Negative test with invalid usage

### What About Intrinsic Procedures?

**Yes, but focus on utility:**
- Test each intrinsic function with basic usage
- Include both elemental and transformational functions
- Test common use cases, not every possible argument combination

**Estimate:** ~80 intrinsic tests (one per function/subroutine)

### What About Combinations of Features?

**Yes, combinations are important:**
- Allocatable arrays in modules
- Pointer arrays with type-bound procedures
- Derived types with coarrays
- C interoperability with derived types

**Combine features naturally** - don't create artificial test cases just to test combinations.

### Is 100% Complete Coverage Feasible?

**No.** The standard contains:
- ~500+ syntax rules and constraints
- 100+ intrinsic procedures
- Countless feature combinations

**Practical approach:**
1. Target MVC (~100 tests) for basic compliance
2. Expand to full (~300 tests) for confidence
3. Add edge cases as needed for specific compiler bugs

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

## Memory Files

The project maintains the following memory files for tracking:

- `memory/TEST_SUITE_PROGRESS.md` - Overall progress on test suite coverage

## Practical Test Case Examples

### Pattern 1: Positive Test for Syntax Rule

**Goal:** Test a syntax rule (Rxxx) works correctly

```yaml
description: "Test INTEGER with different kind parameters"
requires_revision: "Fortran 95"
feature_sections: ["7.4"]
features: ["integer", "kind parameter"]
source_files: ["test.f90"]
expected:
  compile: true
  normal_termination: true
  stdout: ["123", "456"]
```

```fortran
program test
  implicit none
  integer :: a = 123
  integer(kind=4) :: b = 456
  print *, a, b
end
```

### Pattern 2: Negative Test for Constraint

**Goal:** Verify a constraint violation is caught

```yaml
description: "Test that ALLOCATABLE cannot have PARAMETER attribute"
requires_revision: "Fortran 95"
feature_sections: ["8.5.3"]
features: ["allocatable", "parameter"]
source_files: ["test.f90"]
expected:
  compile: false
  compiler_error: ["ALLOCATABLE", "PARAMETER"]
```

```fortran
program test
  implicit none
  integer, allocatable, parameter :: x = 1  ! Error: PARAMETER with ALLOCATABLE
end
```

### Pattern 3: Feature Combination Test

**Goal:** Test how features work together

```yaml
description: "Test allocatable array in a module"
requires_revision: "Fortran 95"
feature_sections: ["8.5.3", "14.2"]
features: ["allocatable", "array", "module"]
source_files: ["test.f90"]
expected:
  compile: true
  normal_termination: true
  stdout: ["10"]
```

```fortran
module my_module
  implicit none
  integer, allocatable, dimension(:) :: arr
contains
  subroutine init()
    allocate(arr(10))
    arr = 1
  end subroutine
end module

program test
  use my_module
  call init()
  print *, size(arr)
end
```

### Pattern 4: Array Section Test

**Goal:** Test array section operations

```yaml
description: "Test array section extraction"
requires_revision: "Fortran 95"
feature_sections: ["9.5.3"]
features: ["array", "section"]
source_files: ["test.f90"]
expected:
  compile: true
  normal_termination: true
  stdout: ["2 4 6", "1 2 3"]
```

```fortran
program test
  implicit none
  integer, dimension(10) :: a = (/1,2,3,4,5,6,7,8,9,10/)
  integer, dimension(3) :: b
  integer, dimension(3) :: c

  b = a(2:10:2)  ! Even elements
  c = a(1:3)     ! First three elements
  print *, b
  print *, c
end
```

### Pattern 5: Intrinsic Function Test

**Goal:** Test an intrinsic function

```yaml
description: "Test LBOUND and UBOUND intrinsic functions"
requires_revision: "Fortran 95"
feature_sections: ["16.9.112", "16.9.164"]
features: ["intrinsic", "array", "lbound", "ubound"]
source_files: ["test.f90"]
expected:
  compile: true
  normal_termination: true
  stdout: ["5", "10"]
```

```fortran
program test
  implicit none
  integer, dimension(5:10) :: a

  print *, lbound(a, 1)  ! Should be 5
  print *, ubound(a, 1)  ! Should be 10
end
```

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

## Tracking Test Suite Progress

### Memory File

The file `memory/TEST_SUITE_PROGRESS.md` tracks overall progress on test suite completion:

- [[test-suite-progress]] - Overview of test suite coverage by category

### Per-Feature Tracking

For each feature area, maintain a tracking file listing:

1. **Syntax Rules Covered** - List of Rxxx rules tested
2. **Constraints Covered** - List of Cxxx rules tested
3. **Test Cases Created** - Directory structure with test count
4. **Outstanding Work** - Remaining items to complete the feature area

### Example Progress Tracking Format

```markdown
## Array Features (Clause 9)

### Coverage Status: 60%

#### Syntax Rules (12 of 20 covered)
- [x] R901 - array-decl
- [x] R902 - array-spec
- [x] R903 - explicit-shape-spec
- [x] R904 - assumed-size-spec
- [x] R905 - assumed-shape-spec
- [x] R906 - deferred-shape-spec
- [x] R907 - array-element
- [x] R908 - array-section
- [ ] R909 - vector-subscript
- [ ] R910 - section-subscript-list
- [ ] ... (remaining rules)

#### Test Cases Created: 15/25
- tests/basic/arrays/explicit_shape/ (3 tests)
- tests/basic/arrays/assumed_shape/ (2 tests)
- tests/basic/arrays/allocatable/ (3 tests)
- tests/basic/arrays/pointer/ (2 tests)
- tests/basic/arrays/sections/ (5 tests)
- tests/intrinsics/array/lbound_ubound/ (1 test)

#### Outstanding
- Test vector subscripts
- Test array constructors with implied-DO
- Test array assignment with non-conformable arrays
```

### Coverage Metrics

Track overall progress with:

```bash
# Count tests by category
find tests -name "config.yml" -exec dirname {} \; | wc -l

# Count tests by feature
grep -r "^features:" tests/*/config.yml | wc -l

# Count syntax rules covered (manual tracking)
grep -r "feature_sections:" tests/*/config.yml | wc -l
```
