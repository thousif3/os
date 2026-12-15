# os

Operating-systems lab programs in C and Bash, written for a course in 2023.

## What is in it
- Scheduling: FCFS, SJF (non-preemptive and preemptive).
- Processes and signals: `exec`, `vfork`, zombie and orphan processes, `exit` and `atexit`, `setuid`, signal handling (`SIGINT`, `SIGCHLD`).
- IPC: message queue, mutex.
- Memory and files: contiguous, linked and indexed allocation, paging, segmentation, file-system calls.
- Shell scripts: small exercises such as Armstrong numbers, Fibonacci, factorial, palindrome, prime and base conversion.

## Build one
```bash
gcc FCFS.c -o fcfs && ./fcfs
```
Not tested. These are lab exercises for Linux. [osf](https://github.com/thousif3/osf) holds an earlier, smaller copy of the same programs.
