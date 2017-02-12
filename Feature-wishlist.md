Roughly in order of priority

- [ ] Wrappers around MPI_Reduce and MPI_Allreduce, including the ability to use lambdas as the reduce function.
- [ ] Wrappers around MPI_Scan.
- [ ] Could we use Boost.Serialize to serialize non-POD STL types to POD types, and then used these types in this library? We should at least support std::complex<double> (it is not a POD type)
- [x] Add std::vector and std::array overloads for functions that take a single POD as an input, i.e. allGather, asyncReceive, asyncSend, broadcast, gather, receiveAndBlock, sendAndBlock
- [x] Wrappers around MPI_Isend and MPI_Irecv.
- [x] Wrappers around MPI_Scatterv and MPI_Gatherv.
- [x] Handle MPI returned error codes.