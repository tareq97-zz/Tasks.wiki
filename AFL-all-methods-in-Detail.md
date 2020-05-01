# Bitmap in AFL 
Bitmap is a data structure which stores the coverage information of fuzzing. The bitmap size
of AFL is 64 Kilobytes. A byte in the bitmap indicates an edge, which connects two or more basic
blocks of the target program. The eight bits in a byte describe how many times this edge is covered.
We use a tuple to express an edge; for example, if there are basic blocks A and B, then a tuple (A, B)
means an edge from previous basic block A to the current basic block B. If a test case covers a new
edge, the bitmap will record this changed coverage information by updating the corresponding byte.
A mechanism to index the bitmap is shown as Equation (1). By simply reading the bitmap, AFL knows
whether an edge is newly covered and decides to store or discard a test case [5].
( A ⊕ B ) %BITMAP_SIZE
(1)
Moreover, AFL runs deterministic mutations and nondeterministic mutations. Deterministic
mutation strategies produce test cases and small differences between the non-crashing and crashing
inputs [19]. Nondeterministic mutation strategies can make fuzzing achieve high coverage rapidly by
random combining deterministic strategies. Roving [13] relies on the nondeterminism of AFL to cover
more edges faster. However, for fuzzing a target program in which the input files are in a complex
format, random mutations will destroy the format of files. Therefore, utilizing appropriate strategies
to fuzz different programs is necessary.

# debug.h
Defined methods in debug.h
SAYF - printf depends on MESSAGES_TO_STDOUT if yes then printf else fprintf

***

# list.h


***

# sharedmem.h
## Definitions in file sharedmem.h
#### Declared variable

Declared variable:
sharedmem type of struct typedef to sharedmem_t
sharedmem contains{

}
#### Declared Methods:
##### afl_shm_init
###### Arguments
1. sharedmem_t * 
2. size_t
3. unsigned char
###### Return types
1. u8 - type of uint8_t in include/types.h
##### afl_shm_deinit
###### Arguments
1. sharedmem_t *
###### Return types
1. void - nothing

***
# afl-common.c
##### All environmental variables mentioned in the code are defined in the file afl-common.c
```
"AFL_ALIGNED_ALLOC", "AFL_ALLOW_TMP", "AFL_ANALYZE_HEX", "AFL_AS",
    "AFL_AUTORESUME", "AFL_AS_FORCE_INSTRUMENT", "AFL_BENCH_JUST_ONE",
    "AFL_BENCH_UNTIL_CRASH", "AFL_CAL_FAST", "AFL_CC", "AFL_CMIN_ALLOW_ANY",
    "AFL_CMIN_CRASHES_ONLY", "AFL_CODE_END", "AFL_CODE_START",
    "AFL_COMPCOV_BINNAME", "AFL_COMPCOV_LEVEL", "AFL_CUSTOM_MUTATOR_LIBRARY",
    "AFL_CUSTOM_MUTATOR_ONLY", "AFL_CXX", "AFL_DEBUG", "AFL_DEBUG_CHILD_OUTPUT",
    //"AFL_DEFER_FORKSRV", // not implemented anymore, so warn additionally
    "AFL_DISABLE_TRIM", "AFL_DONT_OPTIMIZE", "AFL_DUMB_FORKSRV",
    "AFL_ENTRYPOINT", "AFL_EXIT_WHEN_DONE", "AFL_FAST_CAL", "AFL_FORCE_UI",
    "AFL_GCC_WHITELIST", "AFL_GCJ", "AFL_HANG_TMOUT", "AFL_HARDEN",
    "AFL_I_DONT_CARE_ABOUT_MISSING_CRASHES", "AFL_IMPORT_FIRST",
    "AFL_INST_LIBS", "AFL_INST_RATIO", "AFL_KEEP_TRACES", "AFL_KEEP_ASSEMBLY",
    "AFL_LD_HARD_FAIL", "AFL_LD_LIMIT_MB", "AFL_LD_NO_CALLOC_OVER",
    "AFL_LD_PRELOAD", "AFL_LD_VERBOSE", "AFL_LLVM_CMPLOG", "AFL_LLVM_INSTRIM",
    "AFL_LLVM_INSTRIM_LOOPHEAD", "AFL_LLVM_INSTRIM_SKIPSINGLEBLOCK",
    "AFL_LLVM_LAF_SPLIT_COMPARES", "AFL_LLVM_LAF_SPLIT_COMPARES_BITW",
    "AFL_LLVM_LAF_SPLIT_FLOATS", "AFL_LLVM_LAF_SPLIT_SWITCHES",
    "AFL_LLVM_LAF_TRANSFORM_COMPARES", "AFL_LLVM_NGRAM_SIZE", "AFL_NGRAM_SIZE",
    "AFL_LLVM_NOT_ZERO", "AFL_LLVM_WHITELIST", "AFL_NO_AFFINITY",
    "AFL_LLVM_LTO_STARTID", "AFL_LLVM_LTO_DONTWRITEID", "AFL_NO_ARITH",
    "AFL_NO_BUILTIN", "AFL_NO_CPU_RED", "AFL_NO_FORKSRV", "AFL_NO_UI",
    "AFL_NO_X86",  // not really an env but we dont want to warn on it
    "AFL_PATH", "AFL_PERFORMANCE_FILE",
    //"AFL_PERSISTENT", // not implemented anymore, so warn additionally
    "AFL_POST_LIBRARY", "AFL_PRELOAD", "AFL_PYTHON_MODULE", "AFL_QEMU_COMPCOV",
    "AFL_QEMU_COMPCOV_DEBUG", "AFL_QEMU_DEBUG_MAPS", "AFL_QEMU_DISABLE_CACHE",
    "AFL_QEMU_PERSISTENT_ADDR", "AFL_QEMU_PERSISTENT_CNT",
    "AFL_QEMU_PERSISTENT_GPR", "AFL_QEMU_PERSISTENT_HOOK",
    "AFL_QEMU_PERSISTENT_RET", "AFL_QEMU_PERSISTENT_RETADDR_OFFSET",
    "AFL_QUIET", "AFL_RANDOM_ALLOC_CANARY", "AFL_REAL_PATH",
    "AFL_SHUFFLE_QUEUE", "AFL_SKIP_BIN_CHECK", "AFL_SKIP_CPUFREQ",
    "AFL_SKIP_CRASHES", "AFL_TMIN_EXACT", "AFL_TMPDIR", "AFL_TOKEN_FILE",
    "AFL_TRACE_PC", "AFL_USE_ASAN", "AFL_USE_MSAN", "AFL_USE_TRACE_PC",
    "AFL_USE_UBSAN", "AFL_USE_CFISAN", "AFL_WINE_PATH"
```
***


afl-fuzz.h


afl-fuzz-run.c file:

Methods present:
@runt_target : 
Method Arguments (u32 timeout)

@write_to_testcase
@write_with_gap
@calibrate_case
@sync_fuzzers
@trim_case
@common_fuzz_stuff


afl-fuzz.c
Methods present:
get_libradamsa_path
usage
stricmp
main

