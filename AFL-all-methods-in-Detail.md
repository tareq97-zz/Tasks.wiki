# Definitions in file sharedmem.h
#### Declared variable

Declared variable:
sharedmem type of struct typedef to sharedmem_t
sharedmem contains{

}
#### Declared Methods:
##### afl_shm_init
A. ###### Arguments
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