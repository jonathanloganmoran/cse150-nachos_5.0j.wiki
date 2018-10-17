We will be implementing a thread system using the partially-incomplete `Nachos5.0j`. <br>

## Index
1. [[Task #1: Implement KThread.join() (5%)]]
2. [[Task #2: Implement condition variables (5%)]]
3. [[Task #3: Implement Alarm class (10%)]]
4. [[Task #4: Implement Ada-style rendezvous (20%)]]
5. [[Task #5: Implement PriorityScheduler class (35%)]]
6. [[Task #6: Implement Boat.begin() class (25%)]]
7. [[Design Questions]]
8. [[References]]

## Task #1: Implement KThread.join() (5%)

### Objectives
Our goal is to complete the `nachos.threads` functionality, making sure we address the following synchronization problems:

### Correctness Constraints
**Synchronization**
* _Thread must only call `join()` once_
* _Calling `join()` a second time on the same thread will be undefined_
* _A thread must finish executing normally whether or not it is joined_

### Modifications

### Pseudocode

### Test Cases

## Task #2: Implement condition variables (5%)

### Objectives

### Correctness Constraints
**Condition variables**
* _Handle automicity with interrupt enable and disable commands_
* _Do not use semaphores (locks are OK)_
* _Additionally, implement `nachos.threads.Condition2` class_

### Modifications

### Pseudocode

### Test Cases

## Task #3: Implement Alarm class (10%)

### Objectives

### Correctness Constraints
**Alarm class**
* _Only modify `waitUntil()` and `timer interrupt handler`_
* _`waitUntil()` may be called by multiple threads_
* _Threads do not have to start immediately after waking up_
* _Use `timer interrupt handler` to put woken up threads on `readyQueue`_
* _A thread calls `waitUntil` to suspend its own execution until `t= t0 + x`_

### Modifications

### Pseudocode

### Test Cases

## Task #4: Implement Ada-style rendezvous (20%)

### Objectives
* _Synchronous send and receive of one-word messages_

### Correctness Constraints
**Communicator class**
* _Use condition variables (not semaphores)_
* _Must have `void speak(int word)` and `int listen()` methods_
    * _`speak()` atomically waits until `listen()` is called **on same `Communicator` object**_
    * _`listen()` waits until `speak()` is called, then `listen()` returns the word_
* _Implement a zero-length bounded buffer using only **one lock** per `Communicator` object_

### Modifications

### Pseudocode

### Test Cases

## Task #5: Implement PriorityScheduler class (35%)
_Priority scheduling is a key building block in real-time systems_ <br>

### Objectives
* _Synchronous send and receive of one-word messages_

### Correctness Constraints
**PriorityScheduler class**
* _Use condition variables (not semaphores)_
* _Must have `void speak(int word)` and `int listen()` methods_
    * _`speak()` atomically waits until `listen()` is called **on same `Communicator` object**_
    * _`listen()` waits until `speak()` is called, then `listen()` returns the word_
* _Implement a zero-length bounded buffer using only **one lock** per `Communicator` object_

### Modifications
_NEW `getPriority()` method_

_NEW `getEffectivePriority()` method_

_NEW `setPriority()` method_

_NEW `increasePriorty()` and `decreasePriority()` methods (**optional**)_


### Pseudocode

### Test Cases
_Upon completion of this task, modify `nachos.conf` to specify which scheduler class to use (initially `RoundRobinScheduler`, change to `PriorityScheduler`_