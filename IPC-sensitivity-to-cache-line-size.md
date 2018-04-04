_This page is maintained by [Alexandr Misevich](https://github.com/alex19999)_

---

### Motivation

_What is cache line size, what are expected effects and drawbacks?_
A cache is a hardware or software component that stores data so future requests for that data can be served faster; the data stored in a cache might be the result of an earlier computation, or the duplicate of data stored elsewhere. A cache hit occurs when the requested data can be found in a cache, while a cache miss occurs when it cannot. Cache hits are served by reading data from the cache, which is faster than recomputing a result or reading from a slower data store; thus, the more requests can be served from the cache, the faster the system performs.

### Methodology

_What cache do we study, what trace do we use?_
_How can one reproduce your results?_

### Results

_Provide table and performance_
_You may also do one more study, varying cache miss latency as well_

### Conclusion

_Your summary on your study_