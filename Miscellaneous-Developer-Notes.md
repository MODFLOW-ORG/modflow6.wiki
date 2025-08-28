This page contains miscellaneous developer notes.

### `logical` size

MF6 currently uses a default `logical` size of [4 bytes](https://stackoverflow.com/a/22127020). Support has been considered for  smaller `logical` representations. [4 byte logicals are claimed to be faster to access for Intel compilers for alignment reasons](community.intel.com/t5/Intel-Fortran-Compiler/LOGICAL-size-choice/m-p/1245551#M153830).