We will be implementing a thread system using the partially-incomplete `Nachos5.0j`. <br>

## Index
1. [Task #1: Implement KThread.join() (5%)](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/wiki/Project-%231:-Building-a-Thread-System#task-1-implement-kthreadjoin-5)
2. [Task #2: Implement condition variables (5%)](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/wiki/Project-%231%3A-Building-a-Thread-System/_edit#task-2-implement-condition-variables-5)
3. [Task #3: Implement Alarm class (10%)](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/wiki/Project-%231%3A-Building-a-Thread-System/_edit#task-3-implement-alarm-class-10)
4. [Task #4: Implement Ada-style rendezvous (20%)](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/wiki/Project-%231%3A-Building-a-Thread-System/_edit#task-4-implement-ada-style-rendezvous-20)
5. [Task #5: Implement PriorityScheduler class (35%)](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/wiki/Project-%231%3A-Building-a-Thread-System/_edit#task-5-implement-priorityscheduler-class-35)
6. [Task #6: Implement Boat class (25%)](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/wiki/Project-%231%3A-Building-a-Thread-System/_edit#task-6-implement-boat-class-25-)
7. [Design Questions]()
8. [References](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/wiki/Project-%231%3A-Building-a-Thread-System/_edit#references)

## Task #1: Implement KThread.join() (5%)

### Objectives
Our goal is to complete the `nachos.threads` functionality, making sure we address the following synchronization problems:

### Correctness Constraints
**Synchronization**
* _Thread must only call `join()` once_
* _Calling `join()` a second time on the same thread will be undefined_
* _A thread must finish executing normally whether or not it is joined_

### Modifications
#### _Updated 10/30, [PR #2](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/pull/2)_
* _NEW `join()` conditions_

* _NEW `finish()` condition_

#### _Completed 10/12, commit: [7a85a45](https://goo.gl/F9o7ap)_
* _NEW `join()` conditions_

* _NEW `join()` lock_

* _NEW `joinQueue`_

### Pseudocode
_NEW `finish()` condition_
* init `ThreadQueue thisJoinQueue` pointer
>   
    check if remaining threads exist on the `currentThread.joinQueue` instance
    while remaining threads exist
       call `ready()` to flag and run remaining threads
       get next thread

_NEW `join()` conditions_
* `KThread.join()` will "join" `this` and `current thread` if:
    * thread is not currently joined (`currentThread != this`)
    * thread is not finished running (`status != statusFinished`)

_NEW `join()` lock_
* `bool intStatus` is a `machine.interrupt()` lock
    * parent thread can only call `join()` on child threads 

_NEW `joinQueue`_
* stores all valid threads to be joined
> 
    /* initialize new queue */
    private ThreadQueue joinQueue = null;
    
    /* wire to `newThreadQueue` class
     * where transferPriority flag == true */
    ThreadedKernel.scheduler.newThreadQueue(true)

### Test Cases
`ThreadGrader3.b` succeeds: _Tries a join on thread x before x actually runs_ <br>
`ThreadGrader3.a` succeeds _Tries a join on thread x after x has completed_


## Task #2: Implement condition variables (5%)

### Objectives

### Correctness Constraints
**Condition variables**
* _`Condition.java`: must use semaphore implementation_
* _`Condition2.java`: use condition variables (not semaphores)_
* _Handle automicity with interrupt enable and disable commands_
* _Do not use semaphores (locks are OK)_
* _Additionally, implement `nachos.threads.Condition2` class_

### Modifications
#### _Completed 10/24, commit: [147ad6e](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/commit/1387a198148807e6afc0e6ef36666382e147ad6e)_
* _NEW `sleep()` conditions_

* _NEW `wake()` conditions_

* _NEW `waitQueue`_

* _NEW `wakeAll()` conditions_


### Pseudocode
_In `Condition2.java`_:

* _NEW `sleep()` conditions_
>
    /* disable interrupts using lock */

    /* add current thread to waitQueue */

    /* release lock before going to sleep */

    /* put thread to sleep then restore lock */
    
* _NEW `wake()` conditions_
>
    /* Disable interrupts */

    /* while waitQueue is not empty */

    /* remove first thread and put on ready queue */

    /* restore lock */

* _NEW `waitQueue`_
>   
    /* uses LinkedList to store KThread objects */
    import java.util.LinkedList;
    initialize `waitQueue` LinkedList instance

* _NEW `wakeAll()` conditions_


### Test Cases
`ThreadGrader1.a` succeeds: _Tests your condition variables using a few threads _ <br>
`ThreadGrader1.b` succeeds: _Tests your condition variables using many threads_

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
#### _Completed 11/4: [31a1396](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/commit/7a85a4552b279d9184839b4aa7b11bb4c31a1396)_
* _NEW thread state queue_

* _NEW `AlarmThread` container class_


#### _Completed 10/24: [3ab5790](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/commit/3ab579031bacad5952906aeab4c770791a3678e2)_
* _NEW thread management system_

* _NEW `interrupt()` handler: `Alarm` class_

* _NEW `timer().interrupt` callback_

* _NEW suspended threads `waitingQueue`_


### Pseudocode
* _NEW thread state queue_
>
    /* init new LinkedList to store AlarmThread instances */

* _NEW AlarmThread container class_
>
    /* create an AlarmThread container class {
     *   init AlarmThread constructor with KThread and long instances
     *
     *   extend the Long compareTo method     // allocate priority with sleepUntil
     *     return Long(this thread's due time ?= alarmThread's due time) {
     *       > if due time (this > alarmThread) { due before, put front }
     *       > if due time (this < alarmThread) { due after, put back   }
     *   
     */

_NEW thread management system_
* `waitUntil(long x)` triggers a thread suspension with a delay of `x` clock ticks 
>   
    /* handle thread suspension request */

    /* store input `x` as `waitTime` */

    /* record `waitStartTime` on callback */

    /* suspend threads that call to waitUntil() */


_NEW `timerInterrupt()` handler: `Alarm` class_
* will move the a `AlarmThread` instance on `waitingQueue` to `ready()`
>   
    /* disable interrupts */

    /* while (waitingQueue is not empty && nextThread is due) {
     *     pull AlarmThread off waitingQueue
     *     flag thread as ready()
     */

    /* restore interrupts */ 


_NEW suspended threads `waitingQueue`_
* place threads into queue and prevent forking
> 
    /* check if AlarmThread in `waitingQueue` is ready to execute */

    /* flag ready threads into `readyQueue` */


_NEW `timer().interrupt` callback: `run()`_
* threads will execute when `interrupt` handler is called
>  
    /* wire `this.timerInterrupt` to invoke `Interrupt.handler.run()` */

    /* check if thread is ready to execute */


### Test Cases
 * `ThreadGrader4.a` SUCCEEDS: tests `waitUntil(long x)` to ensure it waits at least min amount of time <br>
  -> thread will `sleepUntil` `now + x` <br>
  -> threads pulled off queue every `500 ticks`

 * `ThreadGrader4.b` FAILS: tests whether `waitUntil(long x)` actually wakes up at *correct time* <br>
  -> `ThreadState` needs `effectivePriority` assignment <br>
  -> threads will be reordered on cache miss

## Task #4: Implement Ada-style rendezvous (20%)

### Objectives
* _Synchronous send and receive of one-word messages_

### Correctness Constraints
**Communicator class**
* Allows the exchange of 32-bit messages between threads
* Allows for multiple "speaker" and "listener" threads, but not at the same time
* _Must have `void speak(int word)` and `int listen()` methods_
    * _`speak()` atomically waits until `listen()` is called **on same `Communicator` object**_
    * _`listen()` waits until `speak()` is called, then `listen()` returns the word_
* _Implement a zero-length bounded buffer using only **one lock** per `Communicator` object_

### Modifications
#### _Completed 11/4: [ff86695](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/commit/ff86695007fd3a35b67d5d6de7baad304437e504)_
* _NEW `Condition2` lock instances_

* _UPDATED `Communicator` variables_

* _UPDATED `speakerCount/listenerCount` inner class get/set methods_

#### _Completed 11/2: [d6534e7](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/commit/d6534e76f7651a63c3365b2664dcbc1d878df2f3)_
* _NEW `speaker` and `listener` objects_

* _NEW recorded `word` -> `noise` Integers_

* _NEW `speakerCount` and `listenerCount` semaphores_

#### _Completed 10/31: [0429b4d](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/commit/0429b4dbfa033f51977a28fe5de8566f8aa77657)_
* _NEW `Communicator` class_

* _NEW `speak(int word)` method_

* _NEW `int listen()` method_

### Pseudocode

_NEW `Communicator` class_
>
    
    int noise = 0;		// Initialize sound variable to no noise
    [lock] = new Lock		// Create new lock
    int speaker			// Create speaker from Condition2
    int listener		// Create listener from Condition2

_NEW `public void speak(int word)` method_
>
    (new Lock).acquire()	// Acquire the lock for the speaker
    if (other threads speaking) {
        speaker.sleep();
    }
    noise = word;		// Spoken word is the stored int
    listener.wakeAll()		// Wake all listeners
    (new Lock).release();	// Release the lock

_NEW `public int listen()` method_
>
    Int (listened word);	// Create a variable to hold the spoken word
    (new Lock).acquire()	// Acquire the lock for the listener
    if (no speakers talking) {
        listener.sleep();	// Listeners sleep while no speakers talking
    }
    (listened word) = noise;	// Stores the spoken word in the variable
    noise = 0;			// Removes any spoken word for other listeners
    speaker.wakeAll()		// Wake all speakers
    (new Lock).release()	// Release the lock
    return (listened word);	// Returns the spoken word


_UPDATED `Communicator` variables_
>
    /* Declare new private int for each counter under public class Communicator(),
     * increase the count after each lock acquired, decrease before releasing locks */

_NEW `Condition2` lock instances_
>
    /* Change from int to private Condition2 listener, speaker so the locks are used
     * more natively with these functions */

_NEW `noise` Integer_
>
    /* Used for functionality in public int listen(). When storing the word, we can use
     * (listened word) = noise.intValue() to store the spoken word easier */

_UPDATED `speakerCount/listenerCount` inner class get/set methods_
>
    /* added public int getSpeakerCount(), getListenerCount(), as well as 
     * public void setSpeakerCount(), setListenerCount() to increment counters for
     * speakers and listeners. Removed old int counters */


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
#### _Started 11/2: [e4a50a0](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/commit/e4a50a06962fdcf855c6e264f7fb19b19b3be642)_
_NEW `getPriority()` method_

_NEW `getEffectivePriority()` method_

_NEW `setPriority()` method_

_NEW `increasePriorty()` and `decreasePriority()` methods (**optional**)_


### Pseudocode

### Test Cases
_Upon completion of this task, modify `nachos.conf` to specify which scheduler class to use (initially `RoundRobinScheduler`, change to `PriorityScheduler`_


## Task #6: Implement Boat class (25%) <br>
_Consider the following scenario from Prof. Wan Du's Project #1 handout_:
>
    A number of Hawaiian adults and children are trying to get from Oahu to Molokai. 
    Unfortunately, they have only one boat which can carry maximally two children or one adult (but not one child and one adult). 
    The boat can be rowed back to Oahu, but it requires a pilot to do so. 

### Objectives

Implement a way of efficiently transporting _all children and adults_ from Oahu to Molokai using only **one boat**, and the threaded system we've implemented in the previous Tasks.

### Correctness Constraints
**Boat class**
* _Only 1 boat instance can be created_
* _Only 2 children can ride the boat at the same time_
* _Only 1 adult can occupy the boat at any given time_


### Modifications
#### _Completed 11/5: [ff86695](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/commit/ff86695007fd3a35b67d5d6de7baad304437e504)_
* _NEW `begin()` method_

* _NEW `AdultItinerary()` method_

#### _Started 11/2: [5f5320c](https://github.com/jonathanloganmoran/cse150-nachos_5.0j/commit/5f5320c0f5f9df71f9f29776787274080d996f80)_
* _NEW `ChildItinerary()` method_


### Pseudocode

_NEW `begin()` method_
>
    Begin() {
        while(child > 0)
	    run new childItinerary
	    start a new kthred of childItinerary
	    child--;
	    childCnt++;
        }
        while(adult > 0 ){
	    run new adultItinerary
	    start a new kthred of adultItinerary
	    adult--;
	    adultCnt++;
        }
    }

* _NEW `ChildItinerary()` method_
>
    childItinerary(){
	acquire lock
	if(location = Oahu){
		if(adults = 0 && children = 1){
			child row(pilot) to Molokai     //should be last condition
			update Child Location           //This would be childOahu ChildMolokai and depending if child rows -> boatLocatiom		
		}
                else if(children > 1){                  // more than 1 child in Oahu
			if(numPassenger = 1) {	
				child rides to Molokai
				update Child Location
                        }
			else if(numPassenger = 2) {
				child rows to Molokai
				update Child Location
                        }
		}
	}
        else{                                          // child is in Molokai
	    while(boat not in Molokai) {
	        sleep child lock		
            }
	                                              // once boat in Molokai
	    Child row to Molokai
	    update child location
	}
	release lock
    }

### Test Cases
_Upon completion of this task, modify `nachos.conf` to specify which scheduler class to use (initially `RoundRobinScheduler`, change to `PriorityScheduler`_

## Design Questions

#### _Why is it fortunate that we did not ask you to implement priority donation for semaphores?_

Because we can track if a lock `isHeldByCurrentThread()`, we can also determine when a *priority donation* is necessary. If we had to use a semaphore approach, we would *not* be able to donate priority for non-binary semaphores. Instead, we would have to store each "acquired" semaphore *and* thread instance in a queue. We would also have to check if any thread needs to be re-ordered by priority, and determine which threads would have the "lowest" priority, needing to be donated to.

#### _A student proposes to solve the boats problem by use of a counter, AdultsOnOahu. Since this number isn't known initially, it will be started at zero, and incremented by each adult thread before they do anything else. Is this solution likely to work? Why or why not?_

A counting semaphore for Adults is not necessary, because there must be `*only one adult* transporting all children from the boat to island. A boat *must* have an adult, and an adult *cannot leave the children*. Therefore, a counting semaphore would not ensure that the above conditions hold.



## References

#### Task 1
* _Laurentian University's [Nachos Phase 1 Hints](http://www.cs.laurentian.ca/kpassi/cosc3407/phase1-code-hints.ppt)_

#### Task 2
* _Intro to Thread Systems in Nachos [Presentation](https://acm.sjtu.edu.cn/w/images/7/7a/Nachos-p1-tlp.pdf)_
   * references for `Condition` mutex lock behavior

* _P() and V() implementation in Prof. Wan Du's lecture_

#### Task 3
* _UC Berkeley's CS162 Nachos overview [Alarm class](https://people.eecs.berkeley.edu/~kubitron/courses/cs162-F05/Nachos/doc/nachos/threads/Alarm.html)_
   * very useful for handling `ThreadState` and `compareTo` existing objects/methods <br>

#### Task 4 
* _Ada Style Rendezvous [Paper](https://users.dcc.uchile.cl/~lmateu/pub/mateu-piquer-leon-rendezvous.pdf)_

#### Building a proper design doc
* _UC Berekeley [Example Design Document](http://inst.eecs.berkeley.edu/~cs162/fa12/Nachos/elevator.html)_
