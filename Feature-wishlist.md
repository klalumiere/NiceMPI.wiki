Roughly in order of priority

- [ ] Wrappers around MPI_Reduce and MPI_Allreduce, including the ability to use lambdas as the reduce function.
- [x] Add std::vector and std::array overloads for functions that take a single POD as an input, i.e. allGather, asyncReceive, asyncSend, broadcast, gather, receiveAndBlock, sendAndBlock
- [x] Wrappers around MPI_Isend and MPI_Irecv.
- [x] Wrappers around MPI_Scatterv and MPI_Gatherv.
- [x] Handle MPI returned error codes.