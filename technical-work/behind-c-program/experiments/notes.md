## Experiment 1: Basic Compilation

### Objective
Understand how GCC turns a C source file into an executable.

### Commands

#### 1. Full complilation

```bash
gcc hello.c -o hello
./hello

file hello
ls -lh hello
```

### Observations

#### 1. Full compilation

Compiling the `hello.c` file produced a new file called `hello`. Running `hello` produced the "Hello, World!" output. 

After running `file hello`, we got:  `hello: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=dc1de19ef51ae96843681e8daaa6b56b67078bc2, for GNU/Linux 3.2.0, not stripped`

`ls -lh hello` generated -rwxrwxrwx 1 codespace codespace 16K Dec  5 13:38 hello

### Explanation

#### 1. Full compilation

Looking at the output of `file hello` we can see that the `hello` file that was created after compilation is an ELF 64-bit LSB pie executable.

### Questions
...