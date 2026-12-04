# Automated Regression Testing Framework for Tcl Scripts

**Course:** ECE377 – TCL-TK Shell Scripting (Academic Task: CA2)  
**Group Members:**
- Oorjit Saharan (`12303800`)
- Yuvraaj Yadav (`12304003`)
- Priyanshu Pandey (`12304058`)
- Suyash Raj Tiwari (`12304315`)

## Project Overview
A lightweight, zero-dependency automated regression testing engine written in pure Tcl (8.5+). It isolates test execution using `uplevel #0` and `catch`, supports exact value, glob pattern, and expected-error assertions, and returns standard POSIX exit codes (`0`, `1`, `2`) for CI/CD integration.

## Project Structure
- `regression_framework.tcl`: Core `::regtest` test runner, assertion library, and CLI handler.
- `example_app.tcl`: Sample System Under Test (`add`, `divide`, `factorial`).
- `example_tests.tcl`: Regression test suite demonstrating `test`, `testMatch`, and `testError`.

## How to Run
Ensure Tcl 8.5 or newer (`tclsh`) is installed, then run:
```bash
tclsh regression_framework.tcl example_app.tcl example_tests.tcl
```

## Exit Codes
- `0`: All regression tests passed.
- `1`: One or more regression tests failed.
- `2`: Invalid CLI arguments, missing files, or syntax error while loading scripts.
