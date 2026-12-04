---
name: bash-code-style
description: Defines code style conventions for Bash. Use whenever writing, reviewing, refactoring, or fixing any shell script or sourced shell library — a .sh or .bash file, an extensionless script with a bash shebang, or a container entrypoint.
license: MIT
metadata:
  author: cristian.ciortea@syneto.eu
  version: "0.0.7"
---

# Bash Code Style Skill

House conventions for Bash. Several rules deliberately differ from mainstream shell habits (the `function` keyword, top-level code under a `Main` banner instead of a `main` function, `if`/`elif` ladders instead of `case`, no `readonly`, `source` instead of `.`, tabs) — follow them even when a formatter default or your instinct says otherwise. These rules cover how a script reads; how it hands back results, handles failures and logs is bash-design-idioms.

Rule numbers and titles are stable identifiers — review agents cite them. Never renumber; add new rules at the end.

## Rules

### 1. Descriptive Naming (CRITICAL)

Names reveal intent and are searchable. Never use single-letter names or abbreviations — not for variables, constants, parameters, loop variables, or functions: `command_to_run`, not `cmd`; `SCRIPT_DIRECTORY`, not `SCRIPT_DIR`. A name also says what kind of thing it holds: `report_file` and `report_directory`, never `report` for both. A loop variable is the singular of the collection it walks: `for report_file in "${report_files[@]}"`.

Functions are lower_snake verb phrases whose first word tells the role: `get_` hands back a value, `is_` and `has_` answer yes or no through the exit status, `check_` verifies a prerequisite, `run_` executes something, `log_` writes a message. Another verb is fine where it says more (`count_`, `show_`, `remove_`). A name long enough to read as a sentence is fine: `test_device_table_entries_have_state_field`.

Never name a script or a function after a command that already exists (`test`, `logger`); `type -a name` shows whether one does.

### 2. Bash Shebang (HIGH)

Every script and every sourced library starts with `#!/usr/bin/env bash`. Scripts are Bash, not POSIX sh: do not write for portability to `sh` or `dash`.

The shebang line carries no options: they are lost when the script is started as `bash script.sh`, and on Linux `#!/usr/bin/env bash -e` asks `env` for a program named `bash -e` and fails. Options are set with `set` inside the script.

### 3. Function Keyword Form (HIGH)

Functions are declared `function name() {` — keyword, parentheses, brace on the same line. This is deliberate; do not rewrite it to `name() {`.

### 4. Constants and Local Variables (CRITICAL)

Everything assigned at script level is `UPPER_SNAKE_CASE` and written as a plain assignment, constants and the values computed under `Main` alike. The exceptions are a loop variable and the `getopts` variable, which stay lowercase. Do not add `readonly`; this is deliberate: it makes a library fail when sourced twice, and stops an option from overwriting its default. Uppercase names share a namespace with environment variables and with Bash's own variables, so never pick a name either already defines (`PATH`, `USER`, `HOSTNAME`, `LINES`, `SECONDS`, `UID`, `RANDOM`). In a library, prefix them with the library's domain (`PROGRESS_BAR_WIDTH`), because a sourced file also shares one namespace with its caller.

Inside a function every variable is a lowercase `local`, declared one per line at the top of the function — loop variables included, because an undeclared one overwrites the caller's variable of the same name. Each positional parameter is copied into a named local on the first lines, so the body never reads `$1`. A value that comes from a command substitution is declared at the top and assigned on a line of its own (bash-design-idioms Rule 9 gives the reason). An array is declared empty, `local report_files=()`: under `set -u`, `${#report_files[@]}` on an array that was never assigned stops the script.

A `local` is visible to every function called from the one that declares it, so a helper reads only what it was passed.

### 5. Braced, Quoted Expansion (HIGH)

Variables expand as `"${variable}"` — braces and quotes, every time. Positional and special parameters stay unbraced — `"$1"`, `"$@"`, `$?`, `$#` — unless an expansion operator is applied (`"${1:-}"`). Inside `(( ))` an expansion that needs its `$` is written unquoted: `(( ${#report_files[@]} == 0 ))`.

A command substitution or `$(( ))` on the right of an assignment is written unquoted. Outside `(( ))`, the one variable expanded unquoted is one that holds a pattern or a regex, on the right of `==`, `!=` or `=~` inside `[[ ]]`. Quoted, it is matched as literal text, so text that must match literally inside a pattern stays quoted: `*"${needle}"*`. For `==` and `!=` shellcheck reports SC2053: silence it (Rule 13), never quote the variable to clear it. Words that must stay separate go in an array (bash-design-idioms Rule 22), never in a string expanded unquoted.

### 6. Test Brackets (HIGH)

Both `[ ]` and `[[ ]]` are in use for string and file tests. Do not rewrite a test from one form to the other. `[[ ]]` is required for pattern and regex matching, and for ordering strings with `<` or `>`, which `[ ]` takes as redirections.

Equality is written `==`. An empty or non-empty check says so with `-z` or `-n`, never a bare `[[ "${value}" ]]`. A compound condition is separate brackets joined with `&&` or `||` — `[[ -z "${length}" ]] || [[ "${length}" == 'null' ]]` — never `-a` or `-o` inside one bracket. Numeric comparisons are written in `(( ))` (Rule 16).

### 7. Explicit Conditional Blocks (HIGH)

Branching is an `if` block with `then` on the `if` line, and a function leaves early with `return` as soon as its answer is known. `&&` and `||` join conditions. `||` may also follow one command to leave (`cd "${TOP_DIRECTORY}" || exit 1`, `|| return 1`), to keep its status (bash-design-idioms Rule 8) or to mark a harmless failure (bash-design-idioms Rule 7). Neither replaces an `if` block, so `[[ -f "${file}" ]] && process "${file}"` is written as a block.

Choosing among several values is an `if`/`elif` ladder. `case` appears only where `getopts` hands over an option (bash-design-idioms Rule 15).

### 8. File Layout Under Section Banners (HIGH)

A file opens with these lines in this order, the optional ones only when the file has them: the shebang; the purpose line (Rule 20); a file-wide shellcheck directive (Rule 13); in an entry script, a Bash version check (bash-design-idioms Rule 5), then the option lines (bash-design-idioms Rule 7). The rest is divided by banner comments, each exactly 120 columns wide: `# `, dashes, a space, the title, a space, dashes, ` #`, with the title centred and the extra dash on the right when they do not split evenly. The sections come in this order, and a section with nothing in it is left out:

1. `Default Variables Definition` — values that depend on nothing else: the script's own location, literals.
2. `Dependencies Definition` — the `source` lines.
3. `Configuration Variables Definition` — values that need a sourced file or the environment.
4. `Functions Definitions`
5. `Main` — the code that runs.

The code under `Main` runs at top level. There is no `main` function and no `main "$@"` call; this is deliberate. A sourced library has no `Main` section. Values that come from options or arguments are assigned under `Main`, after option parsing (bash-design-idioms Rule 15).

```bash
#!/usr/bin/env bash
# Report how many report files have passed their retention period.
set -e
set -u
set -o pipefail
shopt -s inherit_errexit

# ------------------------------------------- Default Variables Definition ------------------------------------------- #
SCRIPT_PATH=$(readlink --canonicalize "${BASH_SOURCE[0]}")
SCRIPT_DIRECTORY=$(dirname "${SCRIPT_PATH}")
MAXIMUM_REPORT_AGE_IN_DAYS=30

# --------------------------------------------- Dependencies Definition ---------------------------------------------- #
# shellcheck source=SCRIPTDIR/shell_library/common_utilities.sh
source "${SCRIPT_DIRECTORY}/shell_library/common_utilities.sh"

# ---------------------------------------- Configuration Variables Definition ---------------------------------------- #
REPORT_DIRECTORY="${REPORT_DIRECTORY:-${SCRIPT_DIRECTORY}/reports}"

# ---------------------------------------------- Functions Definitions ----------------------------------------------- #
# Count the report files older than a number of days.
# Arguments:
#   $1 - Directory holding the reports
#   $2 - Age threshold in days
# Output: The number of matching files
function count_expired_reports() {
	local report_directory="$1"
	local maximum_age_in_days="$2"
	local report_count

	report_count=$(find "${report_directory}" -type f -mtime "+${maximum_age_in_days}" | wc --lines) || return 1

	printf '%s\n' "${report_count}"
}

# ------------------------------------------------------- Main ------------------------------------------------------- #
EXPIRED_REPORT_COUNT=$(count_expired_reports "${REPORT_DIRECTORY}" "${MAXIMUM_REPORT_AGE_IN_DAYS}")
log_message info "Expired reports: ${EXPIRED_REPORT_COUNT}"
```

### 9. Function Documentation Block (HIGH)

Every function carries a `#` comment block directly above it: one line saying what the function is for, then `Globals:` naming any script-level variable it reads or sets, `Arguments:` with one line per parameter, `Returns:` when the exit status means more than success or failure, and `Output:` when the function writes a value to stdout. Leave out the lines that do not apply; a function with no parameters and an obvious result needs only the first line. The skeleton in Rule 8 shows the form.

### 10. Comments Label Steps and Carry Reasons (HIGH)

A body with several phases gets a short comment above each phase (`# Gather the arguments`, `# Step 2: Pick a device to test`). Every other comment carries what the code cannot: a reason, a constraint, a domain fact — why a failing check is skipped silently on one platform, which bits of a tool's exit status are fatal and why.

Never restate the command below the comment, with one exception: where Bash's own syntax hides what a line does (a `${name##*/}`-style expansion, an indirect `${!name}`), say what it yields.

### 11. Tab Indentation and Line Wrapping (HIGH)

Indent with tabs, one per level. A line is at most 120 columns, a tab counted as 4. A command that does not fit continues on the next line after a trailing `\`, indented one extra tab. A pipeline that does not fit is written one stage per line, each line ending with `|` and the following stages indented one extra tab.

### 12. Source Libraries by Script-Relative Path (HIGH)

Include another file with `source`, not `.`, by a path built from the script's own directory, with a `# shellcheck source=SCRIPTDIR/<path>` hint on the line above: shellcheck, run with `--external-sources`, then follows the file from whatever directory it is started in. The `Dependencies Definition` section of Rule 8 shows the form.

### 13. Targeted Shellcheck Directives (HIGH)

Scripts pass shellcheck. A construct shellcheck warns about but that is intended is silenced with `# shellcheck disable=SC<code>` on the line directly above the statement. A directive covers the whole command below it, so above a function or an `if` it silences the entire block: put it inside, above the one statement. The exception is a warning in the condition of an `if` or a loop itself, where the directive has to sit above the block.

A directive placed before the first command of a file is file-wide. In a library the first command is usually the first function, so a directive above that function silences the whole file. A file-wide directive is for a construct the whole file is built around — `SC2034` in a library whose constants are read only by the scripts that source it — and sits directly under the purpose line; do not use one to quiet scattered warnings.

### 14. Follow the File You Are Patching (HIGH)

These rules govern files you create and files already written this way. A small change inside a script written in another style follows that script — its function form, its include style, its way of printing messages — instead of restyling it or leaving two styles in one file.

### 15. Explicit Loop Forms (MEDIUM)

A `for` loop always names what it walks — `for argument in "$@"`, never the bare `for argument; do`. A counting loop is `for ((index = 0; index < count; index++))`, not a loop over `$(seq …)`.

A loop that waits for a command to succeed may be written `until command; do`. Any other loop that runs until a condition holds is a `while` with the test negated.

### 16. Arithmetic in Double Parentheses (HIGH)

A numeric comparison is written `(( … ))`, with the ordinary operators and no `$` on plain variable names: `if (( retry_count >= MAXIMUM_RETRY_COUNT )); then`. A computed value is assigned with `$(( … ))`: `retry_count=$((retry_count + 1))`. Do not use `let` or `expr`.

A value that comes from an option, an argument or a file is checked with `[[ "${value}" =~ ^[0-9]+$ ]]` before it enters `(( ))`. Arithmetic evaluation expands what it is given, and a value such as `values[$(command)]` runs the command. A value that may carry a leading zero (a day, a zero-padded counter) enters as `10#${value}`: `08` is otherwise rejected as octal, and `010` read as 8.

Do not write an arithmetic statement on a line of its own — `(( retry_count++ ))`, `(( remaining -= 1 ))`: `(( ))` reports failure whenever the expression evaluates to 0, and under `set -e` that stops the script.

### 17. Single Quotes for Literal Strings (MEDIUM)

A string with nothing to expand is single-quoted; double quotes say an expansion is intended. That covers `printf` formats, whose values are passed as arguments (`printf '%s: %s\n' "${level}" "${message}"`), and here-document markers, where `<<'MARKER'` keeps the body literal. Option names, numbers, paths, and keyword arguments such as a log level or a signal name (`log_message info`, `trap … EXIT`) stay bare; a value that is compared, printed or used as a separator is quoted (`== 'null'`, `IFS=':'`).

### 18. Long Options for External Commands (MEDIUM)

In a script, call a tool with its long options where it has them (`grep --quiet`, `sort --unique`), so the line reads without the manual. Keep the short form where the script must also run on a system whose tools lack the long one (bash-design-idioms Rule 6), and comment an option that stays short and is not obvious.

### 19. Unordered Lists in Alphabetical Order (MEDIUM)

A list whose order carries no meaning — the letters of a `getopts` option string and their `case` branches, packages to install, tools to check, the elements of a constant array — is kept in alphabetical order. A duplicate lands next to its twin, and a new item has exactly one place to go.

### 20. Purpose Line at the Top (MEDIUM)

The first comment in a file says in one line what the file is for: `# Delete reports older than the retention period.` It sits directly under the shebang. Author, date and history belong to version control.
