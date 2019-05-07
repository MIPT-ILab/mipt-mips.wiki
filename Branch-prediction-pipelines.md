## Introduction ##

As it was mentioned in previous manual, [BPU model](https://github.com/MIPT-ILab/mipt-mips/wiki/BPU-model) tries to guess a direction of a branch. It enables the _Fetch stage_ to continue fetching instructions without stalling the pipeline. Predicted instructions are fetched and enter the pipeline. Of course, _BPU_ is not able to provide us with 100% legit information, that’s why there is a need in verifying its predictions. In case of detection of wrongly fetched instruction we have to flush from the pipeline this instruction and younger ones.

## Three branch types ##

_**pikryukov: You are talking about stages here, but you describe them in the next paragraph. Can you describe stages first, and then map branch types?**_

| Type                                        | When do we know the **direction** | When do we know the target |
|:--------------------------------------------|:---------------------------------:|:--------------------------:|
| Unconditional direct<br/>( _J_, _JAL_)      | Always taken                      | At _Decode stage_          |
| Conditional direct<br/>( _BEQ_, _BNE_ etc.) | At _Execute stage_                | At _Decode stage_          |
| Unconditional indirect<br/>( _JR_, _JALR_)  | Always taken                      | At _Execute stage_         |

Every thing, which is unknown at _Fetch stage_, is to be predicted. Failed predicting of direction is called _direction misprediction_, of target – _target misprediction_.

## General overview of stages ##

### _Fetch stage_ ###

_**pikryukov: I don't care what C++ function we obtain target. I want to know that happens here. What is "target"? What it defines? What is BPU doing here? You multiply a lot of confusion here and your story would not resolve 10% of it afterwards. Confuse people slowly, introduce complexity step by step and as much as it is needed.**_

In module **`fetch`** we obtain the **target** with `get_cached_target( cycle)` function. This function checks different sources ( **`core`**, _BPU_, **`decode`** etc.) with certain priority and transmits target if it is valid and available. Received target is used to fetch instruction and to predict next target using _BPU_.

### _Decode stage_ ###

Some mispredictions are detected in module **`decode`** with `is_misprediction()` function. It takes decoded instruction and prediction about the next instruction and checks correctness of this prediction. Uncovered at this stage mistake causes **short flush**, i.e., instruction at _Fetch stage_ has to be removed from the pipeline.

_**pikryukov: What are the "some mispredictions"? Again, everyone is confused even more! Would you attend lectures if topic was described like that?**_

## _Execute stage_ ##

At this stage, in module **`execute`**, we can catch remaining mispredictions. There is a special module **`branch`** with `is_misprediction()` function, which is used in similar way as `is_misprediction()` function in **`decode`** module. These mispredictions cause **flush** of instructions at _Fetch stage_ and _Decode stage_.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_1.png]]</p>

# Implementation #

## Unconditional direct jumps ##

### _Fetch stage_ ###

_**pikryukov: you are retelling the C++ code here. All the names of ports, methods, C++ types are irrelevant, we describe microarchitecture here.**_

Following ports are used:

* write side of port **"TARGET"** – to provide next cycle with **_BPU_ prediction**;
* read side of port **"TARGET"** – to get **_BPU_ prediction** from previous cycle;
* read side of port **"DECODE_2_FETCH"** – to get the true information to **update _BPU_**;
* read side of port **DECODE_2_FETCH_TARGET"** – to get **decoded target** and fetch the right instruction.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_3.png]]</p>

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_2.png]]</p>

### _Decode stage_ ###

At this stage we know for sure **direction** and **target** of the branch.<br/> Following ports are used:

* write side of port **"DECODE_2_FETCH"** – to send actual information to **update _BPU_**;
* write side of port **"DECODE_2_FETCH_TARGET"** – to send **valid decoded target** to **`fetch`** module in case of misprediction;
* write side of port **"DECODE_2_FETCH_FLUSH"** – to send, in case of misprediction, **flush** signal to instruction in **`fetch`** module ( which would be in **`decode`** module next cycle);
* read side of port **"DECODE_2_FETCH_FLUSH"** – to get **flush** signal from previous cycle and remove instruction from pipeline.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_4.png]]</p>

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_5.png]]</p>

## Conditional direct branches ##

### _Fetch stage_ ###

* write side of port **"TARGET"** – to provide next cycle with **_BPU_ prediction**;
* read side of port **"TARGET"** – to get **_BPU_ prediction** from previous cycle;
* read side of port **"DECODE_2_FETCH"** – to get the true information to **update _BPU_**;
* read side of port **"DECODE_2_FETCH_TARGET"** – to get **decoded target** and fetch the right instruction;
* read side of port **"BRANCH_2_FETCH"** – to get the true information to **update _BPU_**;
* read side of port **"BRANCH_2_FETCH_TARGET"** – to get **calculated target** and fetch the right instruction.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_6.png]]</p>

___

Processing...