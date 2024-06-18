# Creal-Actions
## name
The name of your runner. Used in printing success, failure, and [verbose](https://github.com/oonamo/creal/wiki/Flags#verbose) statements.
Defaults to the number of runner.
### Example
output:
```
name: my runner
```
## command
> [!NOTE]
> On **Windows**, `cmd /c` is prepended to every command. This is needed to support multiple arguments. Avoid prepending it yourself.

> [!NOTE]
> Every platform appends the string `2>&1`. This allows for capturing of `stderr` in `stdout`, which is what output uses.

The command that is ran.
### Example
```
command: echo hello
```

## output
> [!NOTE]
> Behavior of the comparison between your expected output and the actual output may depend on [flags](https://github.com/oonamo/creal/wiki/Flags#flags)

Output of the command, from both `stdout` and `stderr`. Supports both single and multi line outputs.
### Example
#### Single Line
```
output: Process exited with returncode 1
```
#### Multi line
To use multi line characters, '*wrap*' your output in a pair of `|`.
> [!NOTE]
> The indentation does not matter for the pair of `|`

> [!CAUTION]
> **Nothing** is escaped when in *multi line output mode*. Comments will appear as is. Tabs and newlines will not be removed. This behavior may depend on [flags](https://github.com/oonamo/creal/wiki/Flags) however.
```
output: |
Yesterday all my troubles seemed so far away.
Now it looks as though they're here to stay.
        |
[[! Notice the ending '|' !]]
```

## returncode
The returncode of the command that was run.
Defaults to 0.

> [!WARNING]
> Return codes outputted on Unix are divided by 256. Your return codes will not be divided by 256 however.


### Example
```
returncode: 0 [[! Signifies okay !]]
```
```
returncode: 1 [[! Signifies error !]]
```
