---
name: fortran-compiler-test-suite
description: How to run the Fortran compiler test suite and add new test cases. Use this skill when you want to run tests with any available compiler, aggregate results across compilers, or contribute a new test case. When adding a test case, always run it with all available compilers (gfortran, ifx, flang, nagfor) to verify the test is well-formulated - if no compiler passes but some fail in different ways, the test likely misunderstands the Fortran standard.
---

## Overview

This skill helps you run the Fortran Compiler Test Suite and add new test cases. The framework is designed to make it easy to:

1. Run tests against multiple compilers (gfortran, ifx, flang, nagfor, etc.)
2. Aggregate results across compilers for comparison
3. Add new test cases to extend the suite

## Quick Start

### Adding a new test case

1. Create a directory under `tests/` (e.g., `tests/basic/my_feature/`)
2. Create a `config.yml` file in that directory (see below for full reference)
3. Add your Fortran source files
4. **Run with multiple compilers** to verify the test:

```bash
# Run with gfortran
python run_tests.py -c gfortran

# Run with ifx (Intel Fortran)
python run_tests.py -c ifx

# Run with flang (LLVM)
python run_tests.py -c flang

# Run with nagfor
python run_tests.py -c nagfor
```

**Interpreting results:** A test that fails with one or two compilers isn't necessarily "wrong" - different compilers may have different bugs or incomplete feature support. However if no compiler passes the test case likely misunderstands the Fortran standard requirement and should be revised.

### Running existing tests

```bash
# Run all tests with the default compiler (gfortran)
python run_tests.py

# Run with a specific compiler
python run_tests.py -c ifx

# Run with custom flags
python run_tests.py -f -O2 -g

# Verbose output
python run_tests.py -v      # Show pass/fail
python run_tests.py -vv     # Show failing checks
python run_tests.py -vvv    # Show all checks
python run_tests.py -vvvv   # Show full reports
```

### Aggregating results

```bash
# Compare multiple compilers
python aggregate_results.py results/gfortran results/intel --format markdown

# Group by feature
python aggregate_results.py results/gfortran --group-by feature
```

## Anatomy of a Test Case

A test case is a directory containing:

- **config.yml** - The test configuration (required)
- **Source files** - One or more `.f90` (or other) Fortran files
- **Other files** - Any additional files the test needs (data files, etc.)

### Test Case Directory Structure

```
tests/
└── <category>/           # basic, io, control, etc.
    └── <test_name>/      # e.g., array_reference
        ├── config.yml    # Required configuration file
        ├── source.f90    # Fortran source files
        └── data.txt      # Any other required files
```

## The config.yml File

The `config.yml` file contains YAML-formatted configuration. Here's the minimal required content:

```yaml
description: "A brief description of what this test checks"
requires_revision: "Fortran 2003"  # Or "Fortran 90", "Fortran 2008", etc.
feature_sections: ["13.7"]  # Section numbers from the standard
source_files: ["source.f90"]  # List of source files to compile, in order
expected:
  compile: true  # Should this code compile?
  normal_termination: true  # Should it exit with code 0?
```

### All config.yml Options

| Key | Required | Description |
|-----|----------|-------------|
| `description` | Yes | A string describing the features tested |
| `requires_revision` | Yes | Minimum Fortran revision (e.g., "Fortran 90", "Fortran 2003") |
| `feature_sections` | Yes | Array of section numbers from the standard |
| `features` | No | Array of language features being tested |
| `source_files` | Yes | Source files in compilation order |
| `other_files` | No | Additional files needed by the test |
| `command_line_arguments` | No | Command-line args to pass to the executable |
| `standard_input` | No | Standard input to provide to the program |
| `environment_variables` | No | Environment variables for execution |
| `num_images` | No | Number of images for coarray Fortran |
| `allowed_not_to_detect` | No (default: false) | Allow processor to not detect violations |
| `uses_optional_feature` | No (default: false) | Uses optional language features |
| `uses_extension` | No (default: false) | Uses non-standard extensions |
| `expected` | Yes | Expected behavior configuration |

### Expected Behavior Configuration

The `expected` section defines what the test should do:

| Key | Required (if compile=true) | Description |
|-----|---------------------------|-------------|
| `compile` | Yes | `true` if code should compile, `false` if it should fail |
| `compiler_error` | Only if compile=false | Array of regex patterns for error messages |
| `compile_only` | No (default: false) | Don't run the executable after compiling |
| `normal_termination` | Only if compile=true and compile_only=false | Should exit with code 0? |
| `exit_code` | No (default: 0) | Specific exit code to expect |
| `stdout` | No | Array of regex patterns for stdout |
| `stderr` | No | Array of regex patterns for stderr |
| `either_output` | No | Regex patterns matching either stdout or stderr |
| `output_files` | No | Dict mapping filenames to regex patterns for file contents |

## When to Use This Skill

Use this skill when you want to:

- **Run the test suite** with any compiler or aggregate results across compilers
- **Add a new test case** to the suite - always verify with multiple compilers
- **Understand config.yml structure** and available options
- **Debug test failures** - understand how tests are executed
- **Contribute to the suite** - follow proper conventions

Don't use this skill for:

- General Fortran programming questions
- Compiler-specific flag questions (see compiler_configurations.yml)
- Debugging code that isn't part of the test suite

## Running Tests

### Basic usage

```bash
# Run all tests in the tests/ directory with gfortran
python run_tests.py

# Run tests with a specific compiler
python run_tests.py -c ifx

# Run tests with custom flags
python run_tests.py -f -O2 -g

# View detailed output
python run_tests.py -v      # Show pass/fail for each test
python run_tests.py -vv     # Show failing checks
python run_tests.py -vvv    # Show all checks
python run_tests.py -vvvv   # Show full detailed report
```

### Aggregate results

```bash
# Compare multiple compilers (grouped by directory)
python aggregate_results.py results/gfortran results/intel --format markdown

# Group by feature
python aggregate_results.py results/gfortran --group-by feature

# CSV output
python aggregate_results.py results/gfortran results/flang --format csv
```

## Compiler Configuration

The framework supports multiple compilers via `framework/compiler_configurations.yml`:

- **gfortran** - Default, uses gcc as C compiler
- **ifx** - Intel Fortran, uses icx as C compiler
- **flang** - LLVM flang, uses clang as C compiler
- **nagfor** - NAG Fortran

To add a new compiler, add an entry to `framework/compiler_configurations.yml`:

```yaml
new_compiler:
  c_compiler: "c-compiler-name"
  default_flags: []
  feature_flags:
    coarray:
      flags: ["-flag-for-coarray"]
```

## Verifying Test Cases

When adding a new test case, run it with all available compilers to verify it's well-formulated:

| Scenario | Interpretation |
|----------|----------------|
| Passes on all compilers | Test is well-formulated |
| Fails on all compilers | Test likely misunderstands the Fortran standard |
| Fails on some compilers, passes on others | Normal - compilers have different feature support |

Remember: **A test that no compiler passes is not necessarily "wrong"** - it may be testing a feature that no compiler fully implements. However, if compilers fail in consistent ways, the test case likely misinterprets the standard's requirements.

## Test Case Flowchart

When creating a test case, consider these questions:

1. **Is the code valid?** If no, configure expected compiler errors
2. **Does it need to compile only?** Set `compile_only: true`
3. **Does it need runtime input?** Use `command_line_arguments`, `standard_input`, or `environment_variables`
4. **What outputs should be checked?** Configure `stdout`, `stderr`, `output_files`

See the flowchart in README.md for visual guidance.
