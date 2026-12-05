# aocrunner

An executable to run and submit advent of code solutions written in python. The output of the python file should be just two numbers for part 1 and part 2.
## Example
```shell
...\2024\6> python3 main.py
1234
5678
```

Using the `raw` argument will not submit and just give stdout on Rust code only.

## Config
Run `aocrunner setup` to run you through adding your Advent of Code cookie and the paths to your code.

Create a config in %APPDATA%/Local/aocrunner/aocrunner.txt on windows or .config/aocrunner/aocrunner.txt on linux.