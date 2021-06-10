
# Stream Specialization Support
Stream specialization is perhaps the most important result of Gem-Forge framework. Here we provide a high-level documentation.

## Compiler Analysis
Stream specialization is implemented in `transform/src/stream`. These are the important files:

- `StaticStream.cpp`<br>
  This defines the root class for streams, and is derived by `StaticMemStream` and `StaticIndVarStream`, which stands for memory access streams (load, store, atomics) and induction variable streams respectively.
- `StaticStreamRegionAnalyzer.cpp`<br>
  This is the key analysis to recognize streams. It first instantiates a stream for every `phi` nodes in the loop header block and memory accesses in the loop. Then it analyzes the stream pattern and chooses qualified streams.
- `execution/StreamExecutionTransformer.cpp`<br>
  After streams are chosen, `StreamExecutionTransformer` is in charge of transforming the program to remove redundant address generation and insert new stream instructions. Stream instructions are implemented as intrinsics in LLVM IR (`llvm/llvm/include/llvm/IR/Intrinsics.td`) and the real x86 instructions are defined in `llvm/llvm/lib/Target/X86/X86InstrSSP.td`.
- `StreamPassOptions.cpp`<br>
  This file defines the key options to enable/disable features for stream analysis, e.g. configure streams at outer loops.
- `StreamMessage.proto`<br>
  This Protobuf file defines the stream configuration, which is used to configure the stream engine during simulation.

## Gem5 Simulation Support
We also implement stream specialization in Gem5. They are mostly located here (omitting the `gem5/src` prefix):

- `cpu/gem_forge/accelerator/stream`<br>
  This folder contains most of the stream implementation. The most important file is `stream_engine.cc`, which is the core stream engine.
- `cpu/gem_forge/accelerator/stream/cache`<br>
  This folder contains the implementation of stream engines in the cache, e.g. L2 and L3 stream engine. This is used for stream floating.
- `mem/protocol/stream`<br>
  This folder contains the MESI coherence protocol with stream support.