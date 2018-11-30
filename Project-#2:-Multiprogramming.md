We will be implementing a multiprogramming system using the `MIPS R3000` simulated chip and the partially-incomplete `Nachos 5.0j`. <br>

## Index
1. [Task #1: Implement the file system calls (30%)](TBA)
2. [Task #2: Implement support for multiprogramming (25%)](TBA)
3. [Task #3: Implement `syscall.h` (30%)](TBA)
4. [Task #4: Implement the `LotteryScheduler` class (15%)](TBA)
5. [Design Questions]()
6. [References](TBA)

## Task #1: Implement the file system calls (30%)

### Objectives
Our goal is to complete the `UserProcess.java` class, giving user processes the ability to access a file system (previously implemented)

### Correctness Constraints
**File system calls**
* _Users must only make *valid* kernel calls, except for `halt()`_
   * i.e. attempting to access unmapped memory or jumping to bad addresses
   * user-generated errors should return `-1` or appropriate value from `test/syscall.h`
* _`halt()` can only be invoked by the `root` process_
   * all other attempts should be ignored and return immediately
* _Maximum length for strings passed as `syscall` arguments is `256 bytes`_
* _Minimum of 16 open file files per process (including `stdin` and `stdout`)_
   * each file should have a unique `file descriptor` (non-negative integer)

### Modifications
#### _Completed N/A, commit: [TBA]()_
* _NEW ``_

* _NEW ``_

#### _Completed N/A, commit: [TBA]()_
* _NEW ``_

* _NEW ``_

* _NEW ``_

### Pseudocode
_NEW ``_
* TBA
>   
    TBA

_NEW ``_
* TBA
    * NULL
    * NULL

_NEW ``_
* TBA
    * N/A

_NEW _
* TBA
> 
    N/A

### Test Cases
`TBA` N/A: _from PDF #2_ <br>
`TBA` N/A: _from PDF #2_

## Task #2: Implement support for multiprogramming (25%)

### Objectives
Our goal is to complete the `UserKernel.java` classes for reading/writing to the `UserProcess.VritualMemory` space.

### Correctness Constraints
**Allocating physical memory** <br>
* _Allocate a fixed number of pages for the process's stack_
   * 8 pages should be sufficient
   * `UserProcess.loadSections()` should allocated number of pages needed for size of user program
* _Store a global linked-list of free physical pages in `UserKernel` class_
   * Allocate pages in **non-contiguous** manner, making use of "gaps" in the free memory pool

**Freeing user memory** <br>
* _Ensure that **ALL** of a process's memory has been freed on exit_
   * Can be freed on syscall `exit()` or from an illegal execution
* _Minimum of 16 open file files per process (including `stdin` and `stdout`)_

**Maintaining pageTable entries** <br>
* _Map the user's virtual addresses to physical addresses for each process_
   * The `TranslationEntry` class represents a single virtual-to-physical address translation
   * The `TranslationEntry.readOnly` flag should be `true` if page returned from `COFF = read only`
   * Methods should **not** throw exceptions, instead return the num of bytes transferred

### Modifications
#### _Completed N/A, commit: [TBA]()_
* _NEW ``_

* _NEW ``_

#### _Completed N/A, commit: [TBA]()_
* _NEW ``_

* _NEW ``_

* _NEW ``_

### Pseudocode
_NEW ``_
* TBA
>   
    TBA

_NEW ``_
* TBA
    * NULL
    * NULL

_NEW ``_
* TBA
    * N/A

_NEW _
* TBA
> 
    N/A

### Test Cases
`TBA` N/A: _from PDF #2_ <br>
`TBA` N/A: _from PDF #2_
