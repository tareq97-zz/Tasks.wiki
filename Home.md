# Issue

Command Used for C code with main function:
```
tareq@tareq-Lenovo-Z50-70:~/emsdk$ emcc -s WASM=1 -s EXTRA_EXPORTED_RUNTIME_METHODS='["cwrap","ccall"]' 1_Demo_final_2**/with_main**/Leonardo_numbers.c -s NO_EXIT_RUNTIME=1 -o 1_Demo_final_2**/with_main/**ln.html
```

Command Used for C code with no main function:
```
tareq@tareq-Lenovo-Z50-70:~/emsdk$ emcc -s WASM=1 -s EXTRA_EXPORTED_RUNTIME_METHODS='["cwrap","ccall"]' 1_Demo_final_2**/with_nomain/**Leonardo_numbers.c -s NO_EXIT_RUNTIME=1 -o 1_Demo_final_2**/with_nomain/**ln.html
```
![Image containing result of execution of leonardo program with main and without main]("https://github.com/tareq97/Tasks/blob/master/fuzzer/Issue/Issue.png")

# Steps to use the code
* [Download all the files from the folder. It contains the code for C code with no main function](https://github.com/tareq97/Tasks/tree/master/fuzzer/Issue/with_nomain)
* [Download all the files from the folder. It contains the code for C code with the main function](https://github.com/tareq97/Tasks/tree/master/fuzzer/Issue/withmain)
* Execute analyze.js in both folders with command **"node analyze.js"** while being in the respective folders and the difference between two will be visible. Both should work in the same way because I am calling only "leonardo" function in both the cases but they are working indifferent to each other.







