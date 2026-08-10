# E1 Bugs

## Folder with real bugs utilised
/samples/

## Rationale
This directory contains the data and source code for **Experiment 1 (E1)**, which evaluates debugging on 10 closed bug reports from Java open-source projects.

## Dataset

The bug reports originate from Apache Camel, Apache Cayenne, Eclipse Mylyn (Gerrit and Reviews), Netflix Hystrix, Netflix NFGraph, and LinkedIn Voldemort. Each report includes a failure description and a code snippet containing the real fault. Snippets range from 2 to 62 lines of code (LOC).

| Project | LOC | Failure description |
|---|---:|---|
| Apache Camel | 62 | Program execution throws `NullPointerException`. |
| Apache Cayenne | 41 | Program execution throws `NullPointerException`. |
| Mylyn Gerrit | 34 | Failure when calling `convertScopeToDescription`. |
| Mylyn Reviews | 24 | A `NullPointerException` occurs when a file version cannot be retrieved. |
| Mylyn Reviews | 7 | Program execution throws `UnsupportedMethodException`. |
| Mylyn Reviews | 6 | Program execution throws `ClassCastException`. |
| Netflix Hystrix | 2 | Program execution throws `NoSuchElementException`. |
| Netflix NFGraph | 8 | The probing algorithm loops indefinitely while searching for a hole in a byte sequence. |
| Netflix NFGraph | 2 | `NegativeArraySizeException` occurs for data larger than `2GB / 3`. |
| LinkedIn Voldemort | 19 | `ClockEntry` throws `IllegalArgumentException` because version `-532` is outside the valid range `(1, 32767)`. |

## Source repository

The original Experiment 1 data and source code are available in the [crowd-debug-firefly repository](https://github.com/christianadriano/crowd-debug-firefly).
