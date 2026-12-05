# Placement Training

A collection of beginner-friendly Python exercises organized as a placement-training curriculum. The repository progresses from variables and input/output into conditionals, comparison logic, and loops.

## Topics Covered

- Python variables and data types
- Reading input and printing output
- Arithmetic, comparison, and logical operators
- `if`, `elif`, and `else` statements
- Nested conditions
- Even/odd and positivity checks
- Largest-number problems
- Divisibility checks
- Loops with `for` and `range()`
- Printing sequences, sums, and multiplication tables

## Repository Structure

```text
Placement-training/
├── Placement/
│   ├── Day 1/             # Basics: variables, types, input, output
│   ├── Day 2/             # Operators and if/else
│   ├── Day 3/             # elif and number checks
│   ├── Day 4/             # Nested conditions and eligibility examples
│   ├── Day 5/             # Loops and range practice
│   └── Homework Day 4/    # Additional conditional exercises
└── .github/
    ├── scripts/           # README generation automation
    └── workflows/         # Workflow configuration
```

## Example Programs

Representative exercises include:

- printing details and working with variables
- identifying even and odd numbers
- finding the largest of two or three numbers
- testing divisibility by 5 and 11
- checking placement eligibility
- printing numbers from 1 to `n` and from `n` to 1
- calculating sums
- generating multiplication tables

## Running the Exercises

### 1. Clone the repository

```bash
git clone https://github.com/kutty04/Placement-training.git
cd Placement-training
```

### 2. Run a Python file

Use Python 3:

```bash
python "Placement/Day 1/datatypes.py"
python "Placement/Day 3/even_odd.py"
python "Placement/Day 5/table.py"
```

Interactive programs will wait for input in the terminal.

## README Automation

A GitHub Actions workflow scans the `Placement/` directory and runs `.github/scripts/generate_readmes.py` to maintain README files in lesson folders.

## Suggestions for Practice

- Rename files with spaces to snake_case.
- Add equality handling to two-number comparisons.
- Add input validation for invalid strings and out-of-range values.
- Convert repeated examples into functions.
- Add a test script that runs a sample set of exercises non-interactively.

## License

No license is currently declared. Add a `LICENSE` file before redistributing the exercises as reusable course material.
