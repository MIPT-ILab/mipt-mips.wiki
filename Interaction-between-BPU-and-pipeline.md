# Introduction #

As it was mentioned in previous manual, [BPU model](https://github.com/MIPT-ILab/mipt-mips/wiki/BPU-model) tries to guess a direction of a branch. It enables the _Fetch stage_ to continue fetching instructions without stalling the pipeline. Of course, _BPU_ is not able to provide us with 100% legit information, that’s why there is a need in verifying its predictions.

# What are the 3 branch types? #

* Unconditional direct ( _J_, _JAL_) – always taken, target is known at _Decode stage_.
* Conditional direct ( _BEQ_, _BNE_ etc.) - direction is known at _Execute stage_, target – at _Decode stage_.
* Unconditional indirect ( _JR_, _JALR_) - direction and target are known at _Execute stage_.

**Target** should be predicted for all of these branch types. For conditional direct and unconditional indirect branches we also want to predict **direction**, i.e., should the branch be taken or not.

# Implementation #

## _Fetch stage_ ##

In module **`fetch`** we obtain the **target** from the following sources listed by their priority:

* **`core`** module.
* **`branch`** module – provides with target in case of detected misprediction.
* **`decode`** module – provides with target in case of detected misprediction; you might think that this situation has priority equal to the previous situation, but, as it will be shown later, they are not equal.
* _BPU_.
* _Cache_ or **`fetch`** module – those are situations, when we just **update validity** of the target; instruction continues to stay from previous cycle of _Fetch stage_ ( pipeline stall).

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_1.png]]</p>

`auto target = get_cached_target( cycle)`<br/>
Received target is used to fetch instruction and to predict next target using _BPU_.

## _Decode stage_ ##

Some mispredictions are detected in module **`decode`**:

* Unconditional jumps ( direct and indirect) which were considered as _not taken_ – **direction misprediction**.
* Unconditional direct jumps and conditional branches with wrongly predicted target – **target misprediction**.
* BTB misses on so called **likely branches** – we purposely assume this situation as misprediction, set the direction as _taken_ and transmit decoded target to the next _Fetch stage_.

` bool is_misprediction( const Instr& instr, const BPInterface& bp_data) const `

## _Execute stage_ ##

At this stage, in module **`execute`**, direction of conditional branches and target of unconditional indirect branches is known. There is a special module **`branch`**, which uncovers remaining mispredictions:

* Conditional branches which are _taken_ ( `instr.is_taken()`), but were considered as _not taken_ and vice versa <br/>( `bp_data.is_taken != instr.is_taken()`) – **direction misprediction**.
* Indirect unconditional jumps and conditional branches, which were properly _taken_, but with **target misprediction** <br/>( `bp_data.target != instr.get_new_PC()`).
* **Direction misprediction** due to BTB miss ( will have a more detailed look at this situation later).

` bool is_misprediction( const Instr& instr, const BPInterface& bp_data) const `

# In case of misprediction #

Pipeline flush is performed. If misprediction was detected at _Decode stage_, then we flush instruction which is at _Fetch stage_ now – **short flush**. If misprediction was uncovered at _Execute stage_, then we **flush** instructions from _Fetch stage_ and _Decode stage_. This **flush** delivers a more sufficient penalty than a **short flush**.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_2.png]]</p>

# Signals performed between modules #

## **`fetch`** to **`fetch`** ##

Port **TARGET** with both read and write sides in **`fetch`** is used to provide next instruction with _BPU_ result.<br/>
`std::unique_ptr<ReadPort<Target>> rp_target` – read side;<br/>
`std::unique_ptr<WritePort<Target>> wp_target` – write side.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_3.png]]</p>

## **`decode`** to **`fetch`** ##

Port **DECODE_2_FETCH** with read side in **`fetch`** and write side in **`decode`** exists to transmit freshly obtained information about instruction to update _BPU_.<br/>
`std::unique_ptr<ReadPort<BPInterface>> rp_bp_update_from_decode` – read side;<br/>
`std::unique_ptr<WritePort<BPInterface>> wp_bp_update` – write side.

Port **DECODE_2_FETCH_TARGET** with read side in **`fetch`** and write side in **`decode`** is to provide **`fetch`** module with decoded target in case of detected misprediction. As it was mentioned before, target from _Decode stage_ has higher priority than from _BPU_. So we avoid consequences of misprediction.<br/>
`std::unique_ptr<ReadPort<Target>> rp_flush_target_from_decode` – read side;<br/>
`std::unique_ptr<WritePort<Target>> wp_flush_target` – write side.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_4.png]]</p>

## **`decode`** to **`decode`** ##

Port **DECODE_2_FETCH_FLUSH** with both read and write sides in **`decode`** module is used to perform short flush. Instruction at _Fetch stage_ will be at _Decode stage_ in next cycle, that’s why we read from this port at the start of _Decode stage_. After the flush signal was caught, **`decode`** module doesn’t decode an instruction and doesn’t transmit it forward.<br/>
`std::unique_ptr<ReadPort<bool>> rp_flush_fetch` – read side;<br/>
`std::unique_ptr<WritePort<bool>> wp_flush_fetch` – write side.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_5.png]]</p>

## **`branch`** to **`fetch`** ##

Port **BRANCH_2_FETCH** with write side in **`branch`** and read side in **`fetch`** is similar to port **DECODE_2_FETCH**.<br/>
`std::unique_ptr<ReadPort<BPInterface>> rp_bp_update` – read side;<br/>
`std::unique_ptr<WritePort<BPInterface>> wp_bp_update` – write side.

Port **BRANCH_2_FETCH_TARGET** with write side in **`branch`** and read side in **`fetch`** is similar to port **DECODE_2_FETCH_TARGET**. The only difference is that target from **`branch`** has higher priority than target from **`decode`**. Because in case of misprediction, detected at _Execute stage_, we have to flush every instruction, followed before. So it means that instruction at _Decode stage_ would be flushed, that's why target from **`decode`** wouldn't ne valid.<br/>
`std::unique_ptr<ReadPort<Target>> rp_flush_target` – read side;<br/>
`std::unique_ptr<WritePort<Target>> wp_flush_target` – write side.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_6.png]]</p>

## **`branch`** to others ##

Port **BRANCH_2_ALL_FLUSH** with several read sides signals about flush to other modules. Other modules ( except of **`fetch`**) check this port in the beginning of their _`clock()`_.<br/>
`std::unique_ptr<WritePort<bool>> wp_flush_all` – write side;<br/>
`std::unique_ptr<ReadPort<bool>> rp_flush` – read sides.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_7.png]]</p>

# **Direction misprediction** due to BTB miss #

In case of BTB miss we perform some **default** action. Usually it’s just `PC = PC + 4`. But MIPS-II architecture allows to have **’likely’ branches**. The main idea is that **default** action for them is not `PC = PC + 4`, but `PC = ’decoded_target’`. That’s why we just do _short flush_ in order to obtain decoded target from _Decode stage_.

<p align="center">[[Interaction-between-BPU-and-pipeline-pictures/pic_8.png]]</p>

After BTB miss we have 3 situations which lead to misprediction detected in `branch` module:

* Common branch which we should take ( default action `PC = PC + 4`).
* ‘Likely’ branch which we shouldn’t take ( default action `PC = ’decoded_target’`).
* Unconditional indirect jump.

---

# Conclusion #

_Branch Prediction Unit_ tries to guess instruction which should be fetched next. This unit can have faults, and we need to detect them as soon as it’s possible. Some mispredictions are detected at _Execute stage_ and cause _flushes_, others – at _Decode stage_ and cause _short flushes_ with less penalty.