---
name: bash-design-idioms
description: Defines design idioms for Bash. Use alongside bash-code-style whenever writing, reviewing, refactoring, or fixing any shell script or sourced shell library, and when deciding how a script splits into functions, hands back results, handles failures, logs, parses its options, cleans up after itself, handles lists and files, or locates its own files.
license: MIT
metadata:
  author: cristian.ciortea@syneto.eu
  version: "0.0.7"
---

# Bash Design Idioms Skill

How a Bash script is put together and how it behaves: what a function is responsible for, how it hands back a result, what happens when a command fails, where shared code lives. How the code reads — naming, layout, quoting, comments — is bash-code-style.

Rule numbers and titles are stable identifiers — review agents cite them. Never renumber; add new rules at the end.

## Rules

### 1. One Job per Function (CRITICAL)

A function does one thing and its name says which. A check that asserts one fact is one function; a script that makes five checks has five functions and a `Main` section that reads as the list of steps. When a function needs "and" in its name, split it.

### 2. Data on Stdout, Outcome as Exit Status (CRITICAL)

A function that computes a value writes it with `printf '%s\n' "${value}"`, and the caller captures it with command substitution. `echo` is not used for data: a value made only of `echo`'s option letters (`-n`, `-e`, `-ne`) is taken as options and never printed. A function that answers a question or performs a check returns 0 or 1. Functions do not hand results back through global variables.

Stdout is the return channel, so a function that returns a value writes nothing else there: the commands it calls have their stdout redirected away, and its messages go through the logging helper (Rule 11), which writes to stderr.

Command substitution runs the function in a subshell. An `exit` inside it ends only that subshell and any variable it sets is lost, so a value-returning function reports failure through `return` and the caller acts on the status. Statuses a function defines itself stay between 1 and 125; Bash uses the rest.

### 3. Library Files Define, Entry Scripts Act (HIGH)

Reusable helpers live in a library file that only defines constants and functions; sourcing it has no other effect. An entry script sources the libraries it needs and does the work. Libraries sit in a directory of their own beside the scripts that use them, one library per concern: `tools/shell_library/common_utilities.sh`, `tools/shell_library/progress_bar.sh`.

### 4. Know When Bash Is the Wrong Tool (HIGH)

Bash is for gluing commands together, and for anything that must change the state of the shell that calls it. When a script spends more lines manipulating data than running commands, or needs nested data structures, decimal arithmetic, or parsing that fights word splitting, write it in Python instead. Length alone is not the signal.

### 5. Know Which Bash the Script Runs On (HIGH)

Associative arrays, `mapfile`, `${name,,}` and `${name^^}` need Bash 4, `printf '%(…)T'` needs 4.2, and `inherit_errexit`, `mapfile -d`, `wait "$!"` on a `<( )` and expanding an empty array under `set -u` need 4.4. The Bash that macOS ships is 3.2. A script that must run there either stays within 3.2 — leaving out those features, the `shopt` line of Rule 7 included — or checks `BASH_VERSINFO` above its option lines and stops with a message naming the version it needs, printed with `printf` to stderr because no library is sourced yet.

### 6. Branch per Platform on uname (MEDIUM)

When behaviour has to differ between Linux and macOS, assign the output of `uname -s` to a variable (Rule 9) and branch on it (`Linux`, `Darwin`), and stop with an error on a system the script does not handle.

### 7. Entry Scripts Fail Fast (CRITICAL)

An entry script sets `set -e`, `set -u`, `set -o pipefail` and `shopt -s inherit_errexit`, one per line — deliberately not the combined `set -euo pipefail`. Where they sit is bash-code-style Rule 8. A failed command, an unset variable or a failed pipeline stage then stops the script instead of letting later steps run on a broken state. `inherit_errexit` keeps `set -e` in force inside a `$( )` assigned on a line of its own, which is where value-returning functions run (Rule 2); without it a failure there goes unnoticed.

`set -e` is switched off inside anything run as a condition — after `if`, `while`, `until` or `!`, or on the left of `&&` or `||` — and that reaches into the functions and the `$( )` called there, `inherit_errexit` or not. A function called as `if ! run_the_tests; then` runs to its last command whatever failed on the way. So a function that can be called that way, in an entry script or in a library, checks the commands whose failure matters itself (`build_the_image || return 1`) and reports failure with `return`.

A command that is allowed to fail says so. When the script reacts with more than keeping the status (Rule 8), that is an `if ! command; then` block. When nothing should happen, it is `|| true` with a comment above giving the reason the failure is harmless — `grep --count` exits 1 when nothing matches.

A sourced library never sets shell options: they would change the caller's shell. A library function never ends the script — no `exit` outside a `( … )` subshell (Rule 21) — because the entry script decides whether to stop. The `:?` guard of Rule 14 is the one exception.

### 8. Test the Command, Not `$?` (HIGH)

A command's success is tested by running it as the condition: `if ! run_the_tests; then`, or `if ! output=$(command); then` when its output is also needed. Never run the command and read `$?` on a later line: under `set -e` the script has already exited, and without it any line added in between changes what is tested.

When the status value itself is needed, capture it on the same line: `tests_status=0`, then `run_the_tests || tests_status=$?`.

### 9. Assign a Command Substitution Before Using It (HIGH)

A command substitution is assigned to a variable on a line of its own before the value is used. Written as an argument (`cd "$(get_build_directory)/output"`) or on a `local` or `export` line, its failure is masked, and the outer command runs with an empty or partial value.

### 10. No grep --quiet at the End of a pipefail Pipeline (HIGH)

Under `pipefail`, a pipeline does not end in `grep --quiet`: `grep` stops reading at the first match, a command still writing to it is killed by the closed pipe, and the match is reported as a failure. It happens only when the output is long enough, so a small test passes. The same holds for any last stage that stops reading early, `head` above all. Capture the output first (Rule 9) and feed the last stage with a here-string: `grep --quiet "${pattern}" <<< "${output}"`.

### 11. Log Through One Leveled Helper (HIGH)

Status and error messages go through a logging helper that takes a level (`debug`, `info`, `warning`, `error`) and a message — `log_message info 'Installing dependencies...'` — and prints `<timestamp> [<level>] <message>`, the timestamp being the UTC time in ISO-8601. The helper writes to stderr, formats with `printf` using a single-quoted format and the message passed as an argument, never inside the format, and emits colour codes only when stderr is a terminal (`[[ -t 2 ]]`).

When the project already has an output helper, use it, and do not add a second one beside it.

### 12. Failure Messages Carry the Evidence (HIGH)

When a check fails, the message says what was expected, gives the exact command that produced the result so it can be run again by hand, and shows what was found instead: the keys that were present, the first characters of the output. Values inside a message are delimited (`Cannot enter '${directory}'`), so an empty value shows as `''` instead of vanishing.

A function that validates its arguments reports a wrong call by printing its usage line, an example call, and the arguments it received. Validation is not required of every function: under `set -u` a missing argument already stops the script.

A command's stderr is discarded with `2>/dev/null` only where the script reports that failure itself. Discarded as a habit, it hides the one message that explains what went wrong.

### 13. One Redirection for a Whole Function (MEDIUM)

A function whose every line belongs on stderr carries a single `>&2` after its closing brace instead of one on each line, so a line added later cannot be forgotten. `show_help` serves both `-h` and mistakes, so there the caller redirects: `show_help >&2`.

### 14. Required and Optional Values Through Parameter Expansion (CRITICAL)

A required environment variable is read through `${NAME:?message}`, which stops the script with that message when the value is unset or empty: `BACKUP_DIRECTORY="${BACKUP_DIRECTORY:?Set BACKUP_DIRECTORY to the backup location}"`. A path handed to a recursive `rm` is expanded the same way — `rm --recursive --force "${BUILD_DIRECTORY:?}/output"` — so an empty variable stops the script instead of deleting from `/`. In a script that takes options, the required-variable line sits under `Main` after option parsing, so `-h` works without the variable.

An optional value gets its default where it is copied into its named variable: `local report_count="${1:-10}"`. Under `set -u`, a parameter that may be absent is always read with a default, `"${1:-}"`.

Arguments the user must supply are not guarded this way; they are checked after option parsing (Rule 15).

### 15. Options Through getopts, Help Through show_help (HIGH)

A script that takes options parses them with `getopts` in a `while` loop, with the option string starting with `:` so the script reports mistakes itself. A variable an option sets gets its default in the Default Variables section, so it is never unset when the option is absent. `-h` prints the usage from a `show_help` function and exits 0. An unknown option and an option missing its value each log the mistake, print the usage to stderr, and exit 1.

Positional arguments are read only after the loop and `shift $((OPTIND - 1))`; read earlier, `$1` is still an option. The arguments the user must supply are then checked in one block before any work is done, with the same message, usage and exit 1. What the options and the help text should say is general-cli-design.

```bash
while getopts ':c:h' option; do
	case "${option}" in
		c)
			REPORT_COUNT="${OPTARG}"
			;;
		h)
			show_help
			exit 0
			;;
		\?)
			log_message error "Unknown option: '-${OPTARG}'"
			show_help >&2
			exit 1
			;;
		:)
			log_message error "Option '-${OPTARG}' needs a value"
			show_help >&2
			exit 1
			;;
	esac
done
shift $((OPTIND - 1))

if (( $# != 1 )); then
	log_message error "Expected one report directory, got $# arguments"
	show_help >&2
	exit 1
fi
REPORT_DIRECTORY="$1"
```

### 16. Help Text in a Tab-Indented Here-Document (MEDIUM)

`show_help` prints its text with `cat <<-END_OF_HELP`, not a run of `echo` lines, so the text is edited and re-wrapped as text. `<<-` strips leading tabs, and only tabs, so the body and the closing marker are indented with the code. The usage line names the script as `${0##*/}`, the file name without its directory, so it reads the same however the script was started.

```bash
# Print how the script is called.
function show_help() {
	# ${0##*/} is the script's file name without its directory.
	cat <<-END_OF_HELP
		usage: ${0##*/} [-c <report_count>] [-h] <report_directory>
		  -c  Number of reports to keep (default: 10)
		  -h  Show this help
	END_OF_HELP
}
```

### 17. Check Required Tools Before Use (HIGH)

A script checks for the external tools it needs before it does any work, in a `check_` function: `if ! command -v jq &>/dev/null; then`, followed by an error that names the tool and how to install it, and `return 1`, which stops an entry script that calls the function bare. Use `command -v`, never `which`.

### 18. Resolve Paths From the Script's Location (HIGH)

A script finds its neighbours from its own location, never from the caller's working directory: `SCRIPT_PATH=$(readlink --canonicalize "${BASH_SOURCE[0]}")`, then `SCRIPT_DIRECTORY=$(dirname "${SCRIPT_PATH}")`. `${BASH_SOURCE[0]}` is correct both when the file is run and when it is sourced; `$0` is not. A sourced library that needs its own location stores it under a name of its own (`PROGRESS_BAR_DIRECTORY`), so it does not overwrite the caller's `SCRIPT_DIRECTORY`. macOS has the option only in its short form, `readlink -f`, and only from 12.3.

### 19. Temporary Files Are Removed by an EXIT Trap (HIGH)

Temporary files and directories are created with `mktemp` and removed by a cleanup function registered once: `trap remove_temporary_files EXIT`. The cleanup function removes only what exists: it tests each path with a default (`[[ -d "${TEMPORARY_DIRECTORY:-}" ]]`), because under `set -u` the trap can fire before the path is assigned, and the `rm` inside keeps the `:?` of Rule 14. The trap cannot see a function's `local`, so a function that creates a temporary file of its own (Rule 20) removes it on its failure path before it returns. Where a command only needs a file to read, give it `<(command)` and create no file at all.

Cleanup is trapped on `EXIT` alone. Bash runs the EXIT trap on a normal exit, on a failure under `set -e`, and when the script is interrupted or terminated. Adding `INT` or `TERM` to the list runs the cleanup twice, and in a script without `set -e` it lets the script carry on after Ctrl+C with its files already removed.

### 20. Rewrite a File Through a Temporary File (CRITICAL)

A file is never read and written in the same pipeline: `sed … "${file}" > "${file}"` empties it before `sed` reads it. Write the result to a temporary file created beside the original (`mktemp "${file}.XXXXXX"`), copy the original's mode onto it (`chmod --reference="${file}" "${temporary_file}"`), and `mv` it over the original once the command has succeeded. A `mktemp` file starts with mode 600, and one under `/tmp` can sit on another filesystem, where `mv` is no longer an atomic rename. An edit `sed` can make alone is `sed --in-place`, which does all of this itself. `chmod --reference` and `sed --in-place` are GNU forms; a script that also runs on macOS branches on them (Rule 6).

### 21. Change Directory in a Subshell (HIGH)

Commands that must run in another directory go in a `( … )` subshell whose first line is `cd "${directory}" || exit 1`. The caller's working directory never changes, so there is nothing to save and restore.

`exit` there leaves only the subshell, and the subshell's status is the result: `set -e` acts on it in an entry script, and a library function tests it. Variables assigned inside are gone when the subshell closes.

### 22. Lists and Arguments Live in Arrays (HIGH)

A list is an array, expanded as `"${array[@]}"`: file names, the paths `find` prints (`mapfile -d '' -t report_files < <(find … -print0)`), the arguments of a command being built up (`curl_arguments+=(--silent)`, then `curl "${curl_arguments[@]}"`). Never keep a list in a space-separated string, and never build a command line in a string to expand unquoted: an element with a space in it splits in two.

A function that returns a list prints one element per line. The caller captures the output (Rule 9) and, when it is not empty, loads it with `mapfile -t report_files <<< "${output}"`.

### 23. Array Membership Through a Loop Helper (HIGH)

Whether a value is in an array is answered by a helper that walks the elements and compares each one: `if is_in_array "${model}" "${SUPPORTED_MODELS[@]}"; then`. Do not join the array into a string and match against it: `[[ " ${SUPPORTED_MODELS[*]} " =~ " ${model} " ]]` reports `five` as a member of `('five by five')`, and stops working in any function that changed `IFS`.

### 24. Feed Loops by Redirection, Not a Pipe (HIGH)

A loop that sets variables the script reads afterwards takes its input by redirection: `done < "${file}"` for a file, `done < <(command)` for a command's output. Every stage of a pipeline runs in a subshell, so in `command | while read …` whatever the loop assigned is gone when it ends, with no error. Never loop over `$(command)` either: `for line in $(cat "${file}")` walks words, not lines.

The status of a command inside `<( )` is never seen, by `set -e` or by `pipefail`, here or in a `mapfile` (Rule 22). When its failure matters and the output is lines, capture the output first (Rule 9) and feed the loop or the `mapfile` from the variable (Rule 31), skipping it when the variable is empty, which leaves the array empty: a here-string of an empty value still delivers one empty line. Null-delimited output cannot be captured this way, because a command substitution drops the null bytes; there the status is read on the next line, where `wait "$!"` returns it.

### 25. Read Lines With the Safe read Form (HIGH)

A file is read line by line with `while IFS='' read -r line || [[ -n "${line}" ]]; do … done < "${file}"`. A bare `read line` drops a last line that has no trailing newline, interprets backslashes, and strips leading and trailing whitespace.

### 26. Glob Loops Skip the No-Match Case (HIGH)

A `for` loop over a glob starts with an `if [[ ! -e "${script_file}" ]]` block that `continue`s. A pattern that matches nothing is handed to the loop as the literal pattern, and the body would run once on a file that does not exist. An array filled from a glob gets the same check on its first element, and is emptied when the check fails. `nullglob` is not set: it turns a command whose glob matched nothing into the bare command.

### 27. Globs Start With a Path (HIGH)

A glob handed to a command starts with a path — `rm --force ./*.tmp`, `for report_file in "${REPORT_DIRECTORY}"/*.txt` — so a file named `-rf` is never read as an option.

### 28. Null-Delimit find Into xargs (HIGH)

When `find` can do the work itself (`-delete`), let it, and try the expression with `-print` first. `find` output piped into `xargs` is always null-delimited: `find … -print0 | xargs --null --no-run-if-empty …`. Without the null delimiter, a space or a newline in a file name splits one path into several arguments; without `--no-run-if-empty`, `xargs` runs the command once with no arguments when `find` matches nothing.

### 29. Change IFS for One Command or One Function Only (HIGH)

Never assign `IFS` at script level: every later word split, `read` and `"${array[*]}"` changes behaviour far from the assignment. Set it for a single command by prefixing the command (`IFS=':' read -r user_name password_field user_id`), or for a single function by declaring it there with its value: `local IFS=','`.

### 30. Strings Through Parameter Expansion, Files Through Commands (MEDIUM)

Work on a string that is already in a variable is done with parameter expansion and `[[ ]]` — `${path##*/}`, `${name,,}`, `[[ "${text}" == *"${needle}"* ]]` — not by piping it through `sed`, `cut`, `basename` or `grep`, each of which is a new process per call. External commands are for files, streams, and captured multi-line output that needs a line-oriented tool (Rule 10). `dirname` on the script's own path (Rule 18) is the exception.

### 31. Feed a Variable With a Here-String (MEDIUM)

A value already in a variable reaches a command's stdin through a here-string — `jq --raw-output '.status // empty' <<< "${output}"` — not through `echo "${output}" |`, which adds a process and is not safe for data (Rule 2).

### 32. No eval (HIGH)

Never use `eval`. A command built from parts is an array (Rule 22).
