# GitHub Copilot instructions

## CodeQL Coding Standards alerts

When remediating or triaging CodeQL Coding Standards alerts, follow the
`coding-standards-autofix` skill in `.github/skills/coding-standards-autofix/`.

Project-specific facts for that work:

- The project is analyzed with the `codeql/misra-c-coding-standards` query pack
  (MISRA C:2012), see `.github/workflows/codeql.yml`. The CodeQL workflow
  processes `coding-standards.yml` files with
  `.github/scripts/process_coding_standards_config.py`.
- The library sources `src/judo_scan.c`, `src/judo_parse.c`,
  `src/judo_unidata.c`, `src/judo_utils.h`, and `include/judo.h` are intended
  to conform to MISRA C:2012.
- The command line tool (`src/judo_main.c`, `src/judo_stdin.c`) and the
  examples (`examples/`) do not attempt to be MISRA C compliant.
- Deviation records are kept in the root `coding-standards.yml`.
- The project is written in C99. Build with `cmake -B build` and
  `cmake --build build`.
