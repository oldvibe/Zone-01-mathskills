# Math Skills — Zone01

A small Go command-line program for calculating descriptive statistics from numerical data. The exercise separates file parsing and output formatting from reusable statistical functions.

## Supported statistics

| Metric | Calculation |
| --- | --- |
| Average | Sum divided by the number of values |
| Median | Middle value of a sorted copy, or mean of its two middle values |
| Variance | Mean squared deviation from the average (population variance) |
| Standard deviation | Square root of the population variance |

## Run

Requires the Go toolchain (the module declares Go 1.22.3).

```bash
git clone https://github.com/oldvibe/Zone-01-mathskills.git
cd Zone-01-mathskills
go run main.go data.txt
```

Use `main.go` explicitly because the repository also contains a separate entry point in `test.go`.

A simple input file contains one number per line:

```text
1
2
3
4
5
```

Expected output:

```text
Average: 3
Median: 3
Variance: 2
Standard Deviation: 1
```

The CLI accepts whitespace-separated float values, skips invalid tokens, limits processing to the first 1,000 valid numbers and rounds the four computed results to integers. The input must contain at least one valid number.

## Repository structure

- [main.go](main.go): argument handling, file parsing and formatting.
- [functions/](functions/): independent mean, median, variance and standard-deviation functions.
- [data.txt](data.txt): sample input.
- [test.go](test.go): standalone comparison runner for an external exercise evaluator.

## Testing

The original evaluator is supplied separately from this repository. Its `bin/math-skills` command (or the supplied `./run.sh math-skills` wrapper) generates `data.txt` and expected output. Docker Engine may be required by that evaluator. The included runner invokes `go build main.go`, compares generated reference output with the student program, and stops on a mismatch:

```bash
go run test.go
```

Run the comparison runner only after installing the external evaluator at the expected path.

## Attribution

Author credited in the original exercise README: Hasnae Lamrani.
