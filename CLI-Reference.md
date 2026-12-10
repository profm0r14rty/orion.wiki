# CLI reference

Every command, flag and exit code, generated from the built binary.

## Output discipline

Payload formats write only the payload to standard output. Progress, warnings, the optional Argus hint and every error go to standard error, so a pipeline can consume standard output without filtering it. `-o FILE` writes the payload to a file instead and leaves standard output empty. `--quiet` suppresses progress and status messages; `-v` adds diagnostics to standard error.

`scan` is the command that emits a payload; `demo` emits the pretty, JSON or summary payload; `rules list --json` and `rules test --json` emit JSON. The other commands print human-readable text on standard output.

## Exit codes

`0` means success and, when `--fail-on` is set, no finding at or above the threshold. `1` means at least one finding reached `--fail-on`. `2` is a usage or validation error. `3` is a scan, runtime or unexpected error. `130` means the run was interrupted with `Ctrl-C`. The generated table below repeats the contract next to the help text.

### `orion help scan`

```text
$ orion help scan
Scan a directory or an https:// Git repository

Usage: orion scan [OPTIONS] [TARGET]

Arguments:
  [TARGET]
          Directory to scan, or an https:// Git repository URL
          
          [default: .]

Options:
      --git-url
          Treat TARGET as an https:// Git repository to clone and scan

      --no-color
          Disable coloured output

  -f, --format <FORMAT>
          Output format

          Possible values:
          - pretty:   Human-readable terminal report
          - json:     Full scan report as JSON
          - cbom:     CycloneDX 1.6 CBOM
          - sarif:    SARIF 2.1.0 results
          - markdown: Markdown report
          - html:     Self-contained HTML report
          - summary:  Risk rollup summary
          
          [default: pretty]

  -q, --quiet
          Suppress progress and status messages

  -o, --output <FILE>
          Write the payload to FILE instead of standard output

  -v, --verbose...
          Increase diagnostic verbosity (repeatable)

      --fail-on <LEVEL>
          Exit 1 when a finding is at or above LEVEL

          Possible values:
          - critical: Findings at critical risk or above
          - high:     Findings at high risk or above
          - medium:   Findings at medium risk or above
          - low:      Findings at low risk or above

      --no-ast
          Disable abstract-syntax-tree context refinement

      --compat <MODE>
          Legacy CBOM property mirrors (default: ecdat during 0.x)

          Possible values:
          - ecdat: Emit the `ecdat:` property mirrors alongside the `orion:` ones
          - none:  Emit only the `orion:` properties
… (26 more lines)
```

### `orion help demo`

```text
$ orion help demo
Scan the bundled, deliberately insecure sample project

Usage: orion demo [OPTIONS]

Options:
  -f, --format <FORMAT>
          Output format

          Possible values:
          - pretty:  Human-readable terminal report
          - json:    Full scan report as JSON
          - summary: Risk rollup summary
          
          [default: pretty]

      --no-color
          Disable coloured output

      --limit <N>
          Maximum findings shown in the pretty report
          
          [default: 15]

  -q, --quiet
          Suppress progress and status messages

  -v, --verbose...
          Increase diagnostic verbosity (repeatable)

  -h, --help
          Print help (see a summary with '-h')
```

### `orion help tui`

```text
$ orion help tui
Open the interactive terminal dashboard

Usage: orion tui [OPTIONS] [PATH]

Arguments:
  [PATH]
          Directory to scan, or an https:// Git repository URL
          
          [default: .]

Options:
      --demo
          Open straight at the bundled, deliberately insecure demo project

      --no-color
          Disable coloured output

  -q, --quiet
          Suppress progress and status messages

      --theme <THEME>
          Starting colour theme

          Possible values:
          - auto:  Ask the terminal which scheme it uses
          - dark:  The dark brand palette
          - light: The light brand palette
          
          [default: auto]

      --no-motion
          Disable animation and transition effects

  -v, --verbose...
          Increase diagnostic verbosity (repeatable)

  -h, --help
          Print help (see a summary with '-h')
```

### `orion help doctor`

```text
$ orion help doctor
Check the local environment for common problems

Usage: orion doctor [OPTIONS]

Options:
      --no-color    Disable coloured output
  -q, --quiet       Suppress progress and status messages
  -v, --verbose...  Increase diagnostic verbosity (repeatable)
  -h, --help        Print help
```

### `orion help about`

```text
$ orion help about
Show credits, project links and build information

Usage: orion about [OPTIONS]

Options:
      --no-color        Disable coloured output
      --spin <SECONDS>  Seconds to twinkle the constellation (0 disables animation) [default: 3]
      --no-anim         Never animate; print a single static frame
  -q, --quiet           Suppress progress and status messages
  -v, --verbose...      Increase diagnostic verbosity (repeatable)
  -h, --help            Print help
```

### `orion help explain`

```text
$ orion help explain
Explain an algorithm in plain English

Usage: orion explain [OPTIONS] <NAME>

Arguments:
  <NAME>  Algorithm, rule name or family to explain (case-insensitive)

Options:
      --no-color    Disable coloured output
  -q, --quiet       Suppress progress and status messages
  -v, --verbose...  Increase diagnostic verbosity (repeatable)
  -h, --help        Print help
```

### `orion help rules`

```text
$ orion help rules
Browse and test the detection rule packs

Usage: orion rules [OPTIONS] <COMMAND>

Commands:
  list  List the detection rules Orion ships with
  show  Show one rule in detail
  test  Run the positive and negative snippets embedded in the rules
  help  Print this message or the help of the given subcommand(s)

Options:
      --no-color    Disable coloured output
  -q, --quiet       Suppress progress and status messages
  -v, --verbose...  Increase diagnostic verbosity (repeatable)
  -h, --help        Print help
```

### `orion help rules list`

```text
$ orion help rules list
List the detection rules Orion ships with

Usage: orion rules list [OPTIONS] [QUERY]

Arguments:
  [QUERY]  Case-insensitive substring over rule id, name and family

Options:
      --family <FAMILY>      Only rules whose family contains this value
      --no-color             Disable coloured output
      --language <LANGUAGE>  Only rules that detect this language
  -q, --quiet                Suppress progress and status messages
      --json                 Emit the results as JSON on stdout
  -v, --verbose...           Increase diagnostic verbosity (repeatable)
  -h, --help                 Print help
```

### `orion help rules show`

```text
$ orion help rules show
Show one rule in detail

Usage: orion rules show [OPTIONS] <RULE_ID>

Arguments:
  <RULE_ID>  Stable rule identifier, for example `ORION-RSA-001`

Options:
      --no-color    Disable coloured output
  -q, --quiet       Suppress progress and status messages
  -v, --verbose...  Increase diagnostic verbosity (repeatable)
  -h, --help        Print help
```

### `orion help rules test`

```text
$ orion help rules test
Run the positive and negative snippets embedded in the rules

Usage: orion rules test [OPTIONS] [RULE_ID]

Arguments:
  [RULE_ID]  Test only this rule; every rule when omitted

Options:
      --json        Emit the results as JSON on stdout
      --no-color    Disable coloured output
  -q, --quiet       Suppress progress and status messages
  -v, --verbose...  Increase diagnostic verbosity (repeatable)
  -h, --help        Print help
```

### `orion help mosca`

```text
$ orion help mosca
Compute Mosca's inequality for a data lifetime and migration time

Usage: orion mosca [OPTIONS]

Options:
      --no-color            Disable coloured output
  -x, --shelf-life <YEARS>  Y: data lifetime in years (data must stay secret)
  -q, --quiet               Suppress progress and status messages
  -y, --migration <YEARS>   X: migration time in years
  -v, --verbose...          Increase diagnostic verbosity (repeatable)
  -z, --horizon <YEARS>     Z: quantum threat horizon in years [alias: --threat]
  -h, --help                Print help
```

### `orion help version`

```text
$ orion help version
Print version information

Usage: orion version [OPTIONS]

Options:
      --no-color    Disable coloured output
  -q, --quiet       Suppress progress and status messages
  -v, --verbose...  Increase diagnostic verbosity (repeatable)
  -h, --help        Print help
```

### `orion help completions`

```text
$ orion help completions
Generate shell completion scripts

Usage: orion completions [OPTIONS] <SHELL>

Arguments:
  <SHELL>  Shell to generate completions for [possible values: bash, elvish, fish, powershell, zsh]

Options:
      --no-color    Disable coloured output
  -q, --quiet       Suppress progress and status messages
  -v, --verbose...  Increase diagnostic verbosity (repeatable)
  -h, --help        Print help
```

### Exit codes

| Exit code | Meaning |
| ---: | --- |
| `0` | Success, and no finding at or above `--fail-on` when it is set. |
| `1` | At least one finding at or above `--fail-on`. |
| `2` | Usage or validation error. |
| `3` | Scan, runtime or unexpected error. |
| `130` | Interrupted with `Ctrl-C`. |
