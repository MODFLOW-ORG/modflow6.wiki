_(this needs updating)_

1. Model names in ims block (add LINEIN functionality) - **Issue 127**

2. Refactor gwf-gwf exchange to use exchange model - **Issue ???**

3. Implement XT3D across models; in doing so, follow the same order needed by parallelization (first determine connectivity for each half of exchange model and then merge them into the connectivity for the exchange model) - **Issue ???**

4. Implement XT3D in exchange model only for equivalent to ghost node corrections - **Issue ???**

5. Add get attribute method to MemoryManager using origin and name - **Issue ???**

6. Improve get_from_memorylist(name, origin, mt, found) performance - **Issue ???**
