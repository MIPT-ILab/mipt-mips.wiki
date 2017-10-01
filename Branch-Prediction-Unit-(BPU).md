## General description ##

The Branch Prediction Unit is a digital circuit that tries to guess which way a branch (e.g. an if-then-else structure) will go before this is known for sure, thus enabling the **fetch** unit to continue fetching instructions without stalling the pipeline.

For more detailed description please refer to the [lectures](https://github.com/MIPT-ILab/ca-lectures/blob/master/2016/Lecture_05__18_Mar__Branch_Prediction__Eng_text__No_audio.pptx).

## Implementation ##
The operation of this unit is simulated inside `BP` class.

### Examples ###
The idea is to start with a very simple model, developing it into more mature one.
The simplest examples are:
* Static predictor (tells that branch is always taken)
* "Smart" static predictor (backward branches are always taken, while forward ones are never taken)
* Dynamic predictor (keep statistics and remember last variant)
* Saturating predictor (the same as previous, but also keeps level of confidence)
* A lof of more complicated ones

| **Any** of above predictors have to remember the IP's (instruction pointers) of branches (both conditional & unconditional) to be able to retrieve address of next instruction without decoding the current one. |
|:---------------------------------------------------------------------------------------------------:|

Thus the basic class `BP` implements common **BTB** (branch target buffer, practically the cache keeping IP's), encapsulating all the differences of implementation of specific predictor inside `BPentry`.

### Interface ###
The `BaseBP` class provides very common interface of BPU as follows:

```cpp
class BaseBP
{
    virtual bool is_taken( Addr PC) = 0;
    virtual Addr get_target( Addr PC) = 0;
    virtual void update( bool is_taken,
                         Addr branch_ip,
                         Addr target) = 0;
}
```
* The first two methods are called by **fetch** stage, whenever it checks whether the next instruction is a branch to be taken. It uses `get_target()` to determine the IP to be fetched next cycle, and `is_taken` to store BPU prediction so that later **memory** stage could check if misprediction took place.
* As mentioned, on **memory** stage the BPU prediction is compared with condition calculated by ALU and in case of misprediction, updates BPU information by calling `update` method.

### BP implementation ###
The implementation of described interface is very straight-forward. We just create and serve the cache holding BP entries, passing all the requests to corresponding entries (thus the real logic of operation is comprised within BP entries, not the BP class itself). In hardware BPU has it's own independent cache (BTB) for storing data, but in simulator we are free to reuse existing generic `CacheTagArray` implementation:
```cpp
template<typename T>
class BP final: public BaseBP
{
    std::vector<std::vector<T>> data;
    CacheTagArray tags;

public:
    BP( uint32 size_in_entries,
        uint32 ways,
        uint32 branch_ip_size_in_bits) :

        data( ways, std::vector<T>( size_in_entries / ways)),
        tags( size_in_entries,
              ways,
              // we're reusing existing CacheTagArray functionality,
              // but here we don't split memory in blocks, storing
              // IP's only, so hardcoding here the granularity of 4 bytes:
              4, 
              branch_ip_size_in_bits)
        { }
    ...
}
``` 
Here `data` two-dimensional array (`[ way][ set]`) actually stores BP entries.

#### is_taken() ####
Just lookup the cache and if a **BP entry** holding info about requested IP is present, just retrieve that info from it. Otherwise we have nothing else but return `NOT TAKEN` (if we return `TAKEN`, we won't be able to return the target as well).
```cpp
bool is_taken( Addr PC) final
    {
        uint32 way;
        bool is_hit;
        // do not update LRU information on prediction,
        // so "no_touch" version of "tags.read" is used:
        std::tie( is_hit, way) = tags.read_no_touch( PC);
        if ( is_hit) // hit
            return data[ way][ tags.set(PC)].is_taken( PC);

        return false;
    }
```

#### get_target() ####
If the corresponding BP entry is present and returns `TAKEN` we should also retrieve the target by calling `get_target()` function of that BP entry. Otherwise we have nothing else but return `PC + 4`.
```cpp
Addr get_target( Addr PC) final
    {
        // return saved target only in case it is predicted taken
        if ( is_taken( PC)) {
            uint32 way;
            std::tie( std::ignore, way) = tags.read_no_touch( PC);

            return data[ way][ tags.set(PC)].getTarget();
        }

        return PC + 4;
    }
```

#### update() ####
To update the info, we have to touch the existing BP entry in cache or create a new one if it is not present (in the latter case we also have to reset the new entry with target to make it valid). Then simply call `update()` logic of that entry.

```cpp
    void update( bool is_taken,
                 Addr branch_ip,
                 Addr target) final
    {
        uint32 set = tags.set( branch_ip);
        uint32 way;
        bool is_hit;
        std::tie( is_hit, way) = tags.read( branch_ip);

        if ( !is_hit) { // miss
            way = tags.write( branch_ip); // add new entry to cache
            data[ way][ set].reset( target);
        }

        data[ way][ set].update( is_taken, target);
    }
```

| The described interface should not be altered, unless some major changes to **fetch** or **memory** stages logic are made (e.g. using ports instead of function calls). You are free to add new types of predictors by creating new types of PB entries (see details lower). |
|:---------------------------------------------------------------------------------------------------:|

### BP factory implementation ###
As you have likely mentioned, the `BP` class is a tempalted one, allowing for any type of BP entry. During initialization we have to create somehow to create the `BP` of specific class. One of the ways to do so is a separate `factory` class. For details regarding motivation for using factory class and it's structure, please refer to original [discussion](https://github.com/MIPT-ILab/mipt-mips/issues/19#issuecomment-294378174).

```cpp
class BPFactory {
    class BaseBPCreator {
    public:
        virtual std::unique_ptr<BaseBP> create(uint32 size_in_entries,
                                               uint32 ways,
                                               uint32 branch_ip_size_in_bits) const = 0;
        virtual ~BaseBPCreator() = default;
    };

    template<typename T>
    class BPCreator : public BaseBPCreator {
    public:
        std::unique_ptr<BaseBP> create(uint32 size_in_entries,
                                       uint32 ways,
                                       uint32 branch_ip_size_in_bits) const final
        {
            return std::make_unique<BP<T>>( size_in_entries,
                                            ways,
                                            branch_ip_size_in_bits);
        }
    };

    const std::map<std::string, BaseBPCreator*> map;

public:
    BPFactory() :
        map({ { "static_always_taken",   new BPCreator<BPEntryAlwaysTaken>},
              { "static_backward_jumps", new BPCreator<BPEntryBackwardJumps>},
              { "dynamic_one_bit",       new BPCreator<BPEntryOneBit>},
              { "dynamic_two_bit",       new BPCreator<BPEntryTwoBit>},
              { "adaptive_two_level",    new BPCreator<BPEntryAdaptive<2>>}})
    { }

    std::unique_ptr<BaseBP> create( const std::string& name,
                    uint32 size_in_entries,
                    uint32 ways,
                    uint32 branch_ip_size_in_bits = 32) const
    {
        if ( map.find(name) == map.end())
        {
             std::cerr << "ERROR. Invalid branch prediction mode " << name << std::endl
                       << "Supported modes:" << std::endl;
             for ( const auto& map_name : map)
                 std::cerr << "\t" << map_name.first << std::endl;

             std::exit( EXIT_FAILURE);
        }

        return map.at( name)->create( size_in_entries, ways, branch_ip_size_in_bits);
    }

    ~BPFactory()
    {
        for ( auto& elem : map)
            delete elem.second;
    }
};
```

### BP entry implementation ###

The BP entries do actually contain the main predictor's logic. Though as far as all preliminary actions are alresy taken by `BP` class, the code is very simple:

```cpp
class BPEntry
{
protected:
    Addr _target = NO_VAL32;

public:
    Addr getTarget() const { return _target; }
    void reset( Addr PC = NO_VAL32) { _target = PC; }
};
```
The entry stores the target and should provide following methods, as described above:

* bool is_taken( PC)
* void update( bool is_taken, Addr target)

For example, for static backward-jumps predictor, we should return `TAKEN` only on backward jumps and update target to keep it valid:

```cpp
class BPEntryStatic : public BPEntry
{
public:
    void update( bool is_taken, Addr target) {if (is_taken) _target = target; }
};


class BPEntryBackwardJumps final : public BPEntryStatic
{
public:
    /* prediction */
    bool is_taken( Addr PC) const { return _target < PC ; }
};
```

Please, look at bpu/bpentry.h to see how different types of basic predictors are implemented. Pay attention to how different types of predictors form hierarchy, and try to reuse the existing functionality in the same way when implementing the new types of predictors.

## Next steps ##
What might be done to improve current state of affairs:

* Split code into .h/.cpp
* Implement new types of predictors
* Study the perfomance gained from using different types of predictors (see next point as well)
* Current set of traces does not reflect the BPU influence on IPC. Try to find/generate/compile (the latter is a hard one since some instructions might not be implemented in simulator yet) representative traces to evaluate perfomance gains
* Switch to ports instead of fucntion calls (it's likely to be within more global changes than just BPU)
* Think over how to make current code more consize and clear (the possible problems are: 1) superfluous verboseness of `BP/BPFactory` pair; 2) tangled implemention of connection between target and state inside predictor)
