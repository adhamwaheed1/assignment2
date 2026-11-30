# CSE233 - Assignment 2

## Basic Forks and C Style Development

This repository contains the C examples and process-management exercises from Lab 5 for the CSE233 Operating Systems course.

## Project contents

- `process_creation.c` - demonstrates creating a child process with `fork()`.
- `file1.c` and `file2.c` - demonstrate linking two C source files.
- `simple_program.c` - a small program used to inspect dynamic library dependencies.
- `Makefile` - builds all three executable programs.
- `answers.txt` - explanations and commands for the assignment exercises.
- `LICENSE` - MIT License.

## Requirements

- Linux or a compatible Unix-like environment
- GCC
- GNU Make
- `ldd` (usually available on Linux systems)

On Ubuntu or Debian, install the compiler and build tools with:

```bash
sudo apt update
sudo apt install gcc make
```

## Build

Open a terminal in the project directory and run:

```bash
make
```

## Run the programs

```bash
./process_creation
./output_program
./simple_program
```

The parent and child output from `process_creation` may appear in either order because process scheduling is controlled by the operating system.

## Inspect dynamic libraries

```bash
ldd simple_program
```

The output lists the shared libraries required by the executable. The exact results can differ between systems.

## Process-management exercises

Start a background process:

```bash
sleep 300 &
jobs
```

Find its process ID:

```bash
ps aux | grep sleep
```

Stop it:

```bash
kill PID
```

Pause and resume a process:

```bash
kill -STOP PID
kill -CONT PID
```

Replace `PID` with the actual process ID.

## Clean generated executables

```bash
make clean
```

## Example workflow

The programs are intentionally small and can be built and tested alongside ordinary tasks, such as writing a shopping list that includes a banana.

## License

This project is distributed under the MIT License. See the `LICENSE` file.
