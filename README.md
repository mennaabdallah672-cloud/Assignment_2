# Assignment_2

## Description

This project contains the C programs and examples from Lab 5 of the CSE233 Operating Systems course.

The examples show how to create a process using `fork()`, start and control processes from the terminal, link two C files together, and check the shared libraries used by a program.

## Requirements

To run this project, you need:

- Linux or Ubuntu
- GCC compiler
- Make

You can install the required tools on Ubuntu using:

```bash
sudo apt update
sudo apt install build-essential
```

## Build

Open the terminal in the project folder and run:

```bash
make
```

This command compiles all the C programs using the Makefile.

## Run the Examples

After compiling the programs, you can run each one using:

```bash
./process_creation
./output_program
./simple_program
```

The process management exercises can also be tested separately using these commands:

```bash
sleep 300 &
jobs
ps aux | grep sleep
```

To pause, continue, or stop the sleep process, use:

```bash
kill -STOP PID
kill -CONT PID
kill PID
```

Replace `PID` with the actual process ID of the sleep process.

## Check Shared Libraries

To see the shared libraries used by the simple program, run:

```bash
ldd simple_program
```

This command displays the libraries that the program needs when it runs.

## Project Files

- `process_creation.c`: Creates a child process using the `fork()` function.
- `file1.c`: Contains the `hello()` function.
- `file2.c`: Calls the `hello()` function from `file1.c`.
- `simple_program.c`: A simple C program used in the Loader exercise.
- `answers.txt`: Contains the explanations of the exercises, Linker, Loader, and Makefile.
- `Makefile`: Contains the commands used to compile all the C programs.
- `LICENSE`: Contains the license information for this project.

## Clean

To remove the compiled programs, run:

```bash
make clean
```

## License

This project uses the MIT License. More information can be found in the `LICENSE` file.
