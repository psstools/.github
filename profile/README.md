<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/lockup-light.png">
  <img alt="psstools" src="assets/lockup-light.png" width="420">
</picture>

### Open-source tooling for the Portable Test and Stimulus Standard

[![Website](https://img.shields.io/badge/docs-psstools.github.io-4FB0EE)](https://psstools.github.io/)
[![PSS](https://img.shields.io/badge/Accellera-PSS-A855F7)](https://www.accellera.org/downloads/standards/portable-stimulus)

</div>

---

**psstools** exists to help people adopt the Accellera
[Portable Test and Stimulus Standard](https://www.accellera.org/downloads/standards/portable-stimulus)
(PSS), by making the everyday tools for it free and open. PSS is a language for
describing what a test may do, so that a tool can generate many legal tests from
one model and run them in simulation or on hardware.

**Start at [psstools.github.io](https://psstools.github.io/)**, which has an example to run.

## What you can do today

Each name links to that tool's documentation.

| To | Use | What it does |
|---|---|---|
| Write PSS | [**vscode-pss-support**](https://psstools.github.io/vscode-pss-support/) | VS Code extension and language server: errors as you type, navigation, completion, formatting and activity diagrams. |
|  | [**agent-skills-pss**](https://psstools.github.io/agent-skills-pss/) | Skills that teach AI coding agents to write, review and test PSS. |
| Check and format | [**pssparser**](https://psstools.github.io/pssparser/) | Parser and linter, with Python, C++ and TypeScript APIs for building your own tools. |
|  | [**pssfmt**](https://psstools.github.io/pssfmt/) | Formatter, for the command line, pre-commit hooks and CI. |
| Compile, run and unit-test | [**pssc**](https://psstools.github.io/pssc/) | Compiler: runs PSS models without a simulator, and generates SystemVerilog, C, C++ and Python from them. |
|  | [**pssunit**](https://psstools.github.io/pssunit/) | Unit-test framework for PSS models. *Early stage:* it comes with pssc today, and its own repository has no code yet. |
| Use PSS with UVM | [**psslift**](https://psstools.github.io/psslift/) | Turns a UVM testbench into a PSS model that drives the bench. *Early stage.* |
|  | [**pss-uvm-pkg**](https://psstools.github.io/pss-uvm-pkg/) | Library that lets PSS actions use the sequences, registers, memory and events of a UVM bench. *Early stage.* |
| Generate register models | [**peakrdl-pss**](https://psstools.github.io/peakrdl-pss/) | PeakRDL exporter from SystemRDL to a PSS register package. |
| Document PSS | [**sphinx-pss**](https://psstools.github.io/sphinx-pss/) | Sphinx extension: reference pages and activity diagrams from PSS source. |
|  | [**pygments-pss**](https://psstools.github.io/pygments-pss/) | Syntax highlighting for Sphinx, MkDocs and the terminal. |
| Build PSS tools | [**pss-corpus**](https://psstools.github.io/pss-corpus/) | PSS source files and compliance tests for testing tools. |

## Getting started

```sh
pip install pssparser pssc

# Check a PSS model
pssparser model.pss

# Generate SystemVerilog from it
pssc compile model.pss --target sv -o out/
```

## Contributing

We welcome issues and pull requests across all repositories. Head to the
project you're interested in to file an issue or open a PR.

Before opening a pull request, please read
**[CONTRIBUTING.md](https://github.com/psstools/.github/blob/main/CONTRIBUTING.md)** — it
covers the inbound terms and the two things asked of every contribution:

- **Sign off your commits.** `git commit -s` adds a `Signed-off-by` trailer certifying the
  [DCO](https://github.com/psstools/.github/blob/main/DCO). A CI check enforces it. This is
  not a copyright assignment — projects here carry shared copyright
  (`Copyright <year> Matthew Ballance and Contributors`) and you keep yours.
- **Follow the
  [Code of Conduct](https://github.com/psstools/.github/blob/main/CODE_OF_CONDUCT.md).**

Substantial contributions additionally need a signed
[ICLA](https://github.com/psstools/.github/blob/main/ICLA.md) — or, for work done on company
time, a [CCLA](https://github.com/psstools/.github/blob/main/CCLA.md). The threshold is
published and generous, and most contributions never reach it. Contributions are licensed
under
Apache-2.0 and may be relicensed or contributed to a standards body such as Accellera as
part of long-term stewardship — see the
[relicensing notice](https://github.com/psstools/.github/blob/main/CONTRIBUTING.md#relicensing-notice).
