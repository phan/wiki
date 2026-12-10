# Using Phan From the Command Line

Complete reference for Phan v6 command-line flags, options, and usage patterns.

## Quick Reference

```bash
# Basic analysis
phan

# Analysis with config file
phan --config-file .phan/config.php

# No config file (analyze provided files only)
phan -n file1.php file2.php

# Incremental analysis (faster re-runs)
phan --incremental

# Force full re-analysis
phan --force-full-analysis

# Save baseline for issue tracking
phan --save-baseline .phan/.baseline.php

# Analyze against baseline
phan --load-baseline .phan/.baseline.php
```

## Core Flags

### Configuration

#### `--config-file <FILE>` / `-c`
Specify the configuration file to use.

```bash
phan --config-file .phan/config.php
phan -c custom-config.php
```

#### `-n` / `--no-config-file`
**New in V6**: When used with file arguments, limits analysis to just the provided files (ignores the rest of the project).

```bash
# Quick analysis of specific files
phan -n src/User.php src/Product.php

# Without -n, would analyze entire configured project
phan src/User.php  # Analyzes entire project
```

This is useful for:
- Quick checks during development
- IDE integration
- Focused analysis of specific modules

#### `--project-root-directory <DIR>`
Override the project root directory.

```bash
phan --project-root-directory /path/to/project
```

---

## Incremental Analysis (V6)

Dramatically speeds up re-runs by only analyzing changed files.

### `--incremental` / `-i`
Enable incremental analysis mode.

```bash
# First run - full analysis
phan --incremental
# Creates .phan/.phan-incremental.php manifest

# Subsequent runs - only changed files
phan --incremental
# Much faster!
```

**New in V6**: Previously `-i` was an alias for `--ignore-undeclared`. Now it's for `--incremental`.

### `--no-incremental` / `-N`
Disable incremental analysis (useful if enabled in config).

```bash
phan --no-incremental
```

### `--force-full-analysis`
Force a complete re-analysis, ignoring the incremental manifest.

```bash
# After major changes or dependency updates
phan --force-full-analysis
```

### `--subdirectory-only`
**New in V6**: Analyze only the current subdirectory with better performance.

```bash
cd src/Module/A
phan --subdirectory-only
```

Benefits:
- Faster focused analysis
- Still loads dependency information from full project
- Useful for large monorepos

---

## Baseline Management (V6)

Track issues over time without suppressing them in code.

### `--save-baseline <FILE>`
Generate or update a baseline file.

```bash
# Create baseline
phan --save-baseline .phan/.baseline.php

# Update baseline after fixes
phan --save-baseline .phan/.baseline.php
```

The baseline records all current issues. On subsequent runs:
- Only NEW issues are reported
- Known issues are suppressed automatically
- Allows gradual improvement over time

### `--load-baseline <FILE>`
Use a previously saved baseline.

```bash
phan --load-baseline .phan/.baseline.php
```

Typically configured in `config.php`:

```php
return [
    'load_baseline' => '.phan/.baseline.php',
];
```

### `--save-baseline-in-missing-files-only`
Only save suppressions for files not yet analyzed.

```bash
phan --save-baseline-in-missing-files-only .phan/.baseline.php
```

---

## Performance Tuning (V6)

### `--ast-trim-max-elements-per-level <N>`
Limit array elements per level before summarization.

```bash
# Default: 256
phan --ast-trim-max-elements-per-level 512
```

Lower values = less memory, fewer accurate types
Higher values = more memory, better accuracy

### `--ast-trim-max-total-elements <N>`
Limit total elements in nested arrays.

```bash
# Default: 512
phan --ast-trim-max-total-elements 1024
```

### `--max-union-type-set-size <N>`
Limit union type combinations.

```bash
# Default: 1024
phan --max-union-type-set-size 2048
```

When exceeded, types are intelligently merged to prevent runaway growth.

### `--dump-phase-timings`
Print a report of where a run spent its time to stderr when Phan exits.

```bash
phan --dump-phase-timings 2> timings.txt
```

Each line is prefixed with `phan-timings`. The report shows, for every phase
(config, parse, class/function/method analysis, ordering, fork, waiting on
workers, result collection, dead code, finalize, display), the wall clock time,
user and system CPU time, RSS, high-water mark and Zend peak memory. It also
prints per-file parse and analysis time percentiles, the 25 slowest files,
totals per top-level directory, and counts of user classes, functions,
declared methods and inherited method clones.

With `--processes N` each worker reports its own analysis, finalize and emit
times, its private memory (`Private_Dirty`/`Pss`) and how long its teardown
took; the parent adds the load imbalance between workers, the serial fraction
of the run and the worker efficiency.

Collection is off by default, costs nothing when off and does not change
analysis results. While enabled, `$GLOBALS['__phase']` holds the current phase
name so that sampling profilers can attribute samples to phases
(e.g. `phpspy -g globals.__phase`).

### `--phase-timings-json <path>`
Write the same measurements as `--dump-phase-timings` to `<path>` as JSON
(schema `phan-phase-timings/1`), for benchmark scripts and dashboards.

```bash
phan --phase-timings-json timings.json
# Both at once
phan --dump-phase-timings --phase-timings-json timings.json
```

Relative paths are resolved against the working directory (after
`--project-root-directory` is applied). Durations are seconds (`*_s`) and
memory is megabytes (`*_mb`); `phases` is a list in execution order.

---

## Output and Reporting

### `-j` / `--processes <NUM>`
Number of parallel analysis processes.

```bash
# Use 4 processes
phan -j 4

# Use optimal for your CPU
phan -j $(nproc)
```

Default: number of CPU cores

### `-o` / `--output-mode <MODE>`
Specify output format.

```bash
phan -o text           # Human-readable (default)
phan -o json           # JSON output
phan -o csv            # CSV format
phan -o checkstyle     # Checkstyle format (for CI)
```

### `-f` / `--output-file <FILE>`
Write output to file instead of stdout.

```bash
phan -f analysis-results.txt
phan -o json -f results.json
```

### `--color`
Enable colored output.

```bash
phan --color
```

### `--no-color`
Disable colored output.

```bash
phan --no-color
```

### `-q` / `--quiet`
Only show errors, no summary.

```bash
phan -q
```

---

## Issue Control

### `--issue-handlers <HANDLERS>`
Specify how to handle specific issue types.

```bash
# Suppress specific issues
phan --issue-handlers PhanUnreferencedPublicMethod:suppress

# Warn on others
phan --issue-handlers PhanDeprecatedFunction:warn
```

### `--suppress-issue-type <TYPE>`
Suppress a specific issue type globally.

```bash
phan --suppress-issue-type PhanUnreferencedPublicMethod
```

### `--show-suggestions`
Show suggested fixes (if available).

```bash
phan --show-suggestions
```

---

## Analysis Scope

### `--analyze-twice`
Run analysis twice to catch more issues.

```bash
phan --analyze-twice
```

Slower but more thorough. Useful for complex codebases.

### `--skip-phpstan-baseline`
Don't use phpstan baseline (if configured).

```bash
phan --skip-phpstan-baseline
```

---

## PHP Version and Compatibility

### `--target-php-version <VERSION>`
Set the PHP version to analyze for.

```bash
phan --target-php-version 8.2
phan --target-php-version 7.4
```

Default: version from config or current PHP version

### `--minimum-target-php-version <VERSION>`
**Phan v6**: Specify minimum target version.

```bash
phan --minimum-target-php-version 8.0
```

---

## Project Initialization

### `--init`

Generate a `.phan/config.php` interactively, based on your project's `composer.json` and directory structure.

```bash
./vendor/bin/phan --init
```

Related flags for non-interactive initialization:

| Flag | Description |
|------|-------------|
| `--init-level <1-5>` | Strictness level: 1 = strictest, 5 = least strict. Default: 3 |
| `--init-analyze-dir <DIR>` | Directory to analyze (in addition to those from `composer.json`) |
| `--init-analyze-file <FILE>` | Individual file to analyze |
| `--init-no-composer` | Don't use `composer.json` to detect directories |
| `--init-overwrite` | Overwrite an existing `.phan/config.php` |

#### What `--init` generates (Phan 6.1.0+)

Run `phan --init` (or `vendor/bin/phan --init`) in the root of the project. It writes `.phan/config.php` and prints what it found:

```
$ vendor/bin/phan --init
Found laravel/framework in the "require" section of composer.json; adding LaravelPlugin to plugins
Successfully initialized '/path/to/project/.phan/config.php'
Summary:
- First-party code (analyzed): 5 directories and 2 files with 1,276 PHP files
- Composer packages (parsed, not analyzed): 228 (43 required directly by "require", 185 others, also of require-dev)
- Plugins: AlwaysReturnPlugin, PregRegexCheckerPlugin, UnreachableCodePlugin, LaravelPlugin (LaravelPlugin because laravel/framework is required)
- PHP versions: minimum_target_php_version 8.3, target_php_version 8.5
Next: run 'vendor/bin/phan' in this directory (...)
```

`phan --init` reads `composer.json`, `vendor/composer/installed.json` and the directory tree. It never runs code of the project and doesn't invoke `composer`; run `composer install` first so that the dependencies are there (without a vendor directory, it warns and lists no packages).

What it puts in the config:

- **`directory_list` / `file_list`, first-party code** (analyzed):
  - the `autoload` paths of composer.json (`psr-4`, `psr-0`, `classmap`, `files`), also outside of the project directory (`"App\\": "../src/"` becomes `../src`), and the files that a file of `autoload.files` includes with a path known without running it (`require __DIR__ . '/helpers.php'`), or the directory of a `glob(__DIR__ . '/helpers/*.php')` whose files it includes;
  - the `autoload` paths of packages installed from a path repository inside the project (e.g. Drupal's `core/`);
  - Laravel (`laravel/framework` in `require`): `config/`, `routes/`, `bootstrap/` (without `bootstrap/cache/`), `database/`, `artisan`, `public/index.php`; Symfony (`symfony/framework-bundle`): `config/`, `migrations/`, `public/index.php`, `bin/console`; and the PHP scripts of composer.json's `bin`;
  - when composer.json has no `autoload` paths that exist, when there is no composer.json, or when the `autoload` paths of an application (not a `"type": "library"`) have less than two thirds of its PHP files or leave out 500 or more of them, the **top-level directories with PHP files** and the PHP files at the top level, except for tests, `vendor-bin`, `build`, `doc(s)`, generated files (`cache`, `log(s)`, `storage`, `temp`, `tmp`, `var`) and translations/resources (`lang`, `language(s)`, `locale(s)`, `resources`, `translations`, `i18n`);
  - `--init-analyze-dir` and `--init-analyze-file`.
- **`directory_list` / `file_list`, Composer packages** (parsed, so that their classes and functions are known; the vendor directory is in `exclude_analysis_directory_list`): **every installed package** (from `installed.json`, also those of `require-dev`, which tests, factories and Behat contexts in the analyzed code use), with its autoload directories and files (and the files that a `files` entry includes in its package). Not listed: metapackages, packages from a path repository inside the project (first-party code), and packages symlinked from the vendor directory to first-party code. Without `installed.json`, the packages of `require` and `require-dev` in the vendor directory.
  - Of a package that is only required indirectly and has more than 5,000 PHP files (e.g. google/apiclient-services), only the namespaces that the parsed code refers to are listed; the summary and a comment name the package and the parts (add more of its directories to `directory_list` if Phan reports undeclared classes of it).
  - A file of `autoload.files` whose extension is not in `analyzed_file_extensions` (e.g. `src/functions.inc`) stays in `file_list`, where Phan parses it whatever its extension.
- **Packages that Composer installs in the project outside of the vendor directory** (composer/installers, e.g. `web/modules/contrib/token`): parsed and added to `exclude_analysis_directory_list`, like the other packages.
- **`exclude_file_regex`**: the tests of the packages (`vendor/*/tests/`), the project's tests (directories named `tests`/`Tests`, `test`/`spec` directories with test files, `autoload-dev` directories about tests), the patterns of composer.json's `exclude-from-classmap` that name a directory of tests, fixtures or dependencies (e.g. Magento's `**/Test/Unit/**`, CodeIgniter's `system/ThirdParty/`; patterns of files are not used, since Composer still autoloads the files of a psr-4 root), `*.tpl.php` templates and `bootstrap/cache/`. Each part is on its own line, with a comment. No part ever excludes a directory that `autoload` maps or that `--init-analyze-dir` requests (a file of `autoload.files` in an excluded directory is kept in `file_list`). To analyze the tests, remove their part.
- **`exclude_analysis_directory_list`**: the vendor directory, the packages installed elsewhere in the project, and copies of other projects inside the project's directories: nested Composer `vendor` directories, `3rdparty`/`third_party`, directories with the composer.json of another vendor's package, directories listed in Moodle's `thirdpartylibs.xml`, well-known libraries (e.g. `lib/tcpdf`, `tools/smarty`), and directories with a license file and a README in `lib`/`libs`/`libraries`/`tools`/`ext`/`external`/`contrib`. `phan --init` prints what it classified this way; move entries if they are wrong.
- **`internal_access_ignored_directory_list`**: the directory of `phpunit/phpunit` (e.g. `vendor/phpunit/phpunit/`) when the package is installed, at every `--init-level`, so that calls in tests to methods that PHPUnit marks `@internal`, such as `$this->addToAssertionCount()`, are not reported. Remove the entry to have them reported.
- **`minimum_target_php_version` / `target_php_version`**: the oldest version that composer.json's `"php"` requirement allows, and the newest one up to the PHP version that runs `phan --init`.
- **`analyzed_file_extensions`**: `php`, plus `inc`, `module`, `install`, `profile`, `theme`, `engine` and `phtml` if the analyzed directories have PHP files with these extensions.
- **`enable_class_alias_support`**: set when the analyzed code calls `class_alias()` with literal class names.
- **`plugins`** depend on `--init-level`; `LaravelPlugin` is added for Laravel applications.
- **`processes`**: 4 for 1,000 or more PHP files when the `pcntl` extension is loaded, otherwise 1.

Symlinked directories inside the project are not looked at by `--init` (Phan itself follows the ones that the config lists).

Options (see `phan --extended-help`): `--init-level=1..5` (strictest to weakest), `--init-analyze-dir=dir` and `--init-analyze-file=file` (added to what is found; with `--init-analyze-dir`, no directories are discovered), `--init-no-composer` (don't use composer.json's autoload or the packages; the top-level directories are used, and the `"php"` requirement is still read), `--init-overwrite`.

The generated file is a starting point: look at the comments in it, then run Phan and see [[Tutorial for Analyzing a Large Sloppy Code Base]].

If the analyzed directories contain PHP files with the extensions `.inc`, `.module`, `.install`, `.profile`, `.theme` or `.engine`, `--init` adds them to `analyzed_file_extensions`.

Example for a project without Composer:

```bash
phan --init --init-no-composer --init-analyze-dir src --init-level 3
```

---

## Automatic Fixes

### `--automatic-fix`

Automatically apply fixes for issues that support it. Currently supported by several built-in plugins including `PHPDocRedundantPlugin`, `PHPDocToRealTypesPlugin`, and `WhitespacePlugin`.

```bash
phan --automatic-fix --force-polyfill-parser
```

Requires `--force-polyfill-parser` (or `--force-polyfill-parser-with-original-tokens`) because the polyfill parser provides the token-level source location information needed to compute byte offsets for edits.

> **Note:** Make a backup or commit your code before running `--automatic-fix`. Review the changes with `git diff` before committing.

### `--force-polyfill-parser`

Force use of the `microsoft/tolerant-php-parser` fallback instead of the `php-ast` extension. Required for `--automatic-fix`.

```bash
phan --force-polyfill-parser --automatic-fix
```

### `--force-polyfill-parser-with-original-tokens`

Like `--force-polyfill-parser`, but also preserves original token stream for more precise source location. Required by some `--automatic-fix` plugins.

### `--allow-polyfill-parser`

Use the polyfill parser only if the `php-ast` extension is not available. Useful for environments where `php-ast` may or may not be installed.

---

## Plugin Management

### `--load-plugins <PLUGINS>`
Load specific plugins.

```bash
phan --load-plugins PregRegexPlugin,PHPDocPlugin
```

Multiple plugins separated by comma.

### `-i` changed in V6
**Breaking Change**: The `-i` flag is now `--incremental` (not `--ignore-undeclared`).

```bash
# Old (v5)
phan -i  # Ignored undeclared variables

# New (v6)
phan -i  # Enables incremental analysis
```

---

## Daemon Mode

### `--daemon`
Run Phan in daemon mode.

```bash
# Start daemon
phan --daemon

# Request analysis
phan --daemon-request
```

For long-running processes with faster subsequent requests.

See [[Using-Phan-Daemon-Mode]] for details.

---

## Version and Help

### `--version` / `-v`
Display Phan version.

```bash
phan --version
```

### `--help` / `-h`
Display help message.

```bash
phan --help
```

### `--extended-help`
Display extended help with all options.

```bash
phan --extended-help
```

---

## Common Usage Patterns

### Pattern 1: Quick File Check

```bash
# Analyze specific file(s) without full project analysis
phan -n src/User.php
```

### Pattern 2: IDE Integration

```bash
# Fast analysis for IDE/editor
phan -n "$FILE_PATH" --output-mode json
```

### Pattern 3: CI/CD Pipeline

```bash
# Incremental analysis in CI
phan --incremental \
     --output-mode checkstyle \
     --output-file reports/phan.xml
```

### Pattern 4: Baseline Improvement

```bash
# Create baseline
phan --save-baseline .phan/.baseline.php

# Run with baseline (only NEW issues reported)
phan --load-baseline .phan/.baseline.php

# Fix some issues, then update baseline
phan --save-baseline .phan/.baseline.php
```

### Pattern 5: Performance Tuning

```bash
# For large codebases
phan --incremental \
     --processes 8 \
     --ast-trim-max-elements-per-level 512 \
     --max-union-type-set-size 2048
```

### Pattern 6: Parallel Processing

```bash
# Use all CPU cores
phan -j $(nproc)

# Specific number of processes
phan -j 4
```

---

## Exit Codes

```bash
# 0 - Analysis successful, no issues
phan; echo $?  # 0

# 1 - Analysis found issues
phan; echo $?  # 1

# 2 - Error during analysis
phan; echo $?  # 2
```

Use in scripts:

```bash
#!/bin/bash
phan
if [ $? -eq 0 ]; then
    echo "Analysis passed"
else
    echo "Analysis found issues"
    exit 1
fi
```

---

## Environment Variables

### `PHAN_ALLOW_MISSING_PARAM_TYPE`
Allow missing parameter type hints (v5 behavior).

```bash
PHAN_ALLOW_MISSING_PARAM_TYPE=1 phan
```

### `PHAN_DISABLE_XDEBUG`
Disable XDebug for performance.

```bash
PHAN_DISABLE_XDEBUG=1 phan
```

### `PHAN_DISABLE_FAST_EXIT`
Since 6.0.8, the analysis workers of `--processes N` terminate without running PHP's shutdown sequence once they have sent their results to the parent, which avoids copying the memory pages they share with the parent. Set this to keep the regular `exit()`, e.g. when debugging workers. It is also kept when a profiler, xdebug or pcov is active.

```bash
PHAN_DISABLE_FAST_EXIT=1 phan -j 4
```

### `PHAN_ANALYZE_EXCLUDED_METHODS`
Since 6.0.8, the checks that only emit issues about the declaration of a function or method are skipped when it is declared in a file excluded from analysis (such as `vendor/`), because those issues are discarded anyway. Set this to run them regardless (the previous behavior).

```bash
PHAN_ANALYZE_EXCLUDED_METHODS=1 phan
```

### `PHAN_DISABLE_CLONE_REPLAY`
Since 6.0.8, the declaration analysis of a method that a class inherits is replayed from the analysis of the method it was copied from, instead of being repeated. Set this to analyze every inherited method.

```bash
PHAN_DISABLE_CLONE_REPLAY=1 phan
```

### `PHAN_VERIFY_SKIPPED_CHECKS`
For developing Phan. Runs the checks that `PHAN_ANALYZE_EXCLUDED_METHODS` and `PHAN_DISABLE_CLONE_REPLAY` would restore, and the inherited `@phan-mandatory-param` and `@throws` lookups that are skipped when they cannot find anything, and exits with an error if any of them would have changed the result.

```bash
PHAN_VERIFY_SKIPPED_CHECKS=1 phan
```

### `PHAN_DUMP_METHOD_STATE_DIGEST`
For developing Phan. Writes the types and flags of every user-defined function and method to the given path when the analysis phase starts, to compare runs with and without the variables above.

```bash
PHAN_DUMP_METHOD_STATE_DIGEST=/tmp/digest.txt phan
```

---

## Performance Monitoring

### Check Memory Usage

```bash
# Monitor peak memory
/usr/bin/time -v phan
```

### Measure Analysis Time

```bash
# Time the analysis
time phan
```

### Profile with Different Settings

```bash
#!/bin/bash
echo "Performance comparison"
echo "====================="

echo -e "\nStandard analysis:"
time phan

echo -e "\nIncremental analysis:"
time phan --incremental

echo -e "\nParallel (8 processes):"
time phan -j 8
```

---

## Troubleshooting

### "Configuration file not found"

```bash
# Specify config file explicitly
phan --config-file .phan/config.php

# Or use no config
phan -n file.php
```

### "Too many issues to display"

```bash
# Output to file instead
phan -f output.txt

# Or use quiet mode
phan -q
```

### "Analysis is slow"

```bash
# Use incremental analysis
phan --incremental

# Use parallel processing
phan -j 8

# Reduce memory/accuracy tradeoff
phan --ast-trim-max-elements-per-level 128
```

### "Inconsistent issues on different runs"

```bash
# Force full analysis
phan --force-full-analysis
```

---

## Complete Example: CI/CD Pipeline

```bash
#!/bin/bash
set -e

echo "=== Phan Static Analysis ==="

# Install dependencies
composer install

# Create baseline on first run
if [ ! -f .phan/.baseline.php ]; then
    echo "Creating baseline..."
    phan --save-baseline .phan/.baseline.php
fi

# Run analysis
echo "Running analysis..."
phan \
    --load-baseline .phan/.baseline.php \
    --incremental \
    --processes 8 \
    --output-mode checkstyle \
    --output-file reports/phan.xml

# Check results
if [ $? -eq 0 ]; then
    echo "✓ Analysis passed"
else
    echo "✗ Analysis found issues"
    exit 1
fi
```

---

## See Also

- [[Phan-Config-Settings]] - Configuration file reference
- [[Migrating-to-Phan-V6]] - V6 breaking changes
- [[Incremental-Analysis]] - Detailed incremental analysis guide
- [[Memory-and-Performance-Optimizations]] - Performance tuning
- [[Using-Phan-Daemon-Mode]] - Daemon mode details
