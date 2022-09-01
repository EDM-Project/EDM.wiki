EDM Project - Technion

1. [What Is EDM?](#what-is-edm)
2. [What should I use EDM for?](#what-should-i-use-edm-for)
3. [How Does EDM Accomplish Its Goals?](#how-does-edm-accomplish-its-goals)
4. [How to use EDM?](#how-to-use-edm)
## What Is EDM?
 TODO

## What should I use EDM for?
TODO
EDM is aimed to solve the challenge of promptly migrating a complex stateful application where copying the entire state to a “safe haven” could not be possible.

## How Does EDM Accomplish Its Goals?

![image](https://user-images.githubusercontent.com/62066172/187897575-dd38a1ba-b342-4a49-afcc-7c776c936ed4.png)

## How to use EDM?
**Structure:**

EDM, in its current form (POC - phase 1), provides a wrapper system to code. The code base is divided to modules, where user code can be put in Usercode directory.

In fact, EDM consists of 3 processes:

-   MPI Manager- which spawns 2 processes - Client and DMS.
-   Client - (with usercode)
-   DMS

DMS and Client should be compiled before manage, so manager could spawn the two and enable easy  communication between them.

**Compile:**
todo

**Run command:**

todo


The command run mpi manager, which spawns Client process and DMS process with their arguments and the necessary configuration to communicate.

**Configuration files:**

The are 2 configuration files.

-   Client_config.txt in Client side

Example:

```
start_addr = 0x1B58000 // starting address of the shared memory space

end_addr = 0x1F40000 // ending address of the shared memory space

low_threshold = 10 // low threshold for lpet eviction

high_threshold = 20
```

-   Dms_config.txt in DMS side :
-   Example:
```
start_addr = 0x1B58000
```

Note-  DMS stores pages in disc relatively to start_addr.

**Output and logging:**

EDM uses an open source project for thread-safe logger called [CPPLOGGER](https://github.com/samckittrick/CPPLogge)  

The logger contains 5 log levels (debug, info, warn, error, fatal).

all the events and the interactions between modules and processes in EDM are being reported to logger.

Each logging is composed as follows: [timestamp] : [logLevel] - [module] - [message].

For example:
```
[Tue Aug 30 2022 18:40:33.934]:[Info]-[DmHandler] - send request for the page in address 0x1d4e000 from DMS
```

**notes**:

-   We uses LD_PRELOAD to override the symbol 'mmap' in Client process. The usage of preload mmap and the motivation behind it is described here <link>
