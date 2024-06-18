# Flags
## NONE
Placeholder flag. Internal Usage only.
## STRICT
The Strict flag disallows many instances where undefined behavior may occur, or trying to use something that does not exist.
These undefined behaviors are:
  - Using flags that do not exist.
  - Using actions that do not exist.
  - The number of lines in the actual output is different than what was expected.
  - **stdout** is not defined for a runner in test file.
  - Their is a possible runner at the end of file, but is never terminated with '---'.
### Examples
> [!CAUTION]
> The following examples **will** error
```
#strict
#super_duper_secret_flag
name: does that flag exist?
...
---
```
Non-Existing flag results in error
```
#strict
name: action does not exists
run: not an action
...
---
```
**run** is not action
```
#strict
name: cat a file with 4 lines
command: cat ./my_file.txt
stdout: |
line 1
line 2
line 3
line 4


       |
---
```
When strict is on, empty lines are counted as a difference in output.
```
#strict
name: strict but terminating
command: echo hello
stdout: hello
---
name: strict non terminating
command: echo non terminating
stdout: non terminating
```
This will error when the **STRICT** flag is active, as it is unsure whether this is a valid runner.
## FAIL_UNEXPECTED_NEWLINES
Not in use yet.
## TRIM_COMMAND_OUTPUT
Trims empty spaces before and after command output.
**Highly recommended** to keep enabled.
## VERBOSE
Provides extra information on the runner, what is being tested, and whatever actions **creal** has taken to mitigate errors in your configuration.
Use if your runners do not behave as expected.
## COLOR_OFF
Disables colored output by creal.
> [!NOTE]
> Even with *color_off*, their may be colored output by the program you are testing. This may occur if the program your are testing is printing color to **stdout**.
## DEBUG
Provides informations about the program, generally near places where **creal** could've failed. Use if creating an issue.
## APPEND_RELATIVE
Unused. In the future, may append './' to file paths or an executable.
