# xv6

This repository contains code for xv6 labs.

## Team

 | Name | ID |
|--------|----------|
| Abdelrahman Ibrahim | 9409 |
| Adam Ayman  | 9312 |
| Ahmed Al-Sayed | 9268 |
| Ibrahim Hany  | 9256 |



## Repository branches

| Branch | Contents |
|--------|----------|
| main | General instructions |
| fs | Large-file lab |
| pgtbl | Page-table lab |

## Lab goals

### Page tables — branch `pgtbl` (Done)

- Inspect a process's page-table mappings and explain their permissions.
- Provide a read-only shared page containing the process ID.
- Implement vmprint() to display the page-table tree.

### File system — branch `fs` (In progress)

- Extend xv6 to support larger files using doubly-indirect blocks.
- Your implementation must support writing and reading 65,803 data blocks
and correctly free allocated blocks when files are deleted or truncated.




## Build and run

From the assigned lab branch, run these commands in your Linux terminal:
- To install the RISC-V cross-compiler, binutils, QEMU emulator, and debugger
```bash
sudo apt update
sudo apt install gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu qemu-system-misc gdb-multiarch
```
- To run the xv6 kernel
```bash
make clean
make qemu
```

Inside xv6, run the test for your assigned lab:

- `pgtbl` branch: `pgtbltest`
- `fs` branch: `bigfile`


Run the regression tests inside xv6:

```text
usertests -q
```

To exit QEMU, press Ctrl+A, release, then press X.

To run the lab grader, exit QEMU and run this in your Linux terminal:

```bash
make grade
```
For testing block size -> type in xv6 terminal (fs branch)
```bash
bigfile
```


