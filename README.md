# EvoPart: An Open, Lightweight, and Strong Hypergraph Partitioner Evolved with LLM Coder

**Project page:** <https://hkust-zhiyao.github.io/EvoPart/> presents our ICLR 2027 paper interactively:
how EvoPart was evolved, what the algorithm does, and the full results and ablations.

* `EvoPart/` - the evolved partitioner: one C++ file (1,186 lines excluding comments and blank lines), single-threaded, with a makefile.
* `OpenEvolve/` - the OpenEvolve framework (https://github.com/algorithmicsuperintelligence/openevolve)
  together with the example that produced EvoPart, `OpenEvolve/examples/hypergraph_partitioning/`. The ISPD98 and Titan23
  hypergraphs are not included; see `OpenEvolve/examples/hypergraph_partitioning/README.md`.

See the README in each directory.
