# Learning how Export and imports work between WASM and JS

 Import gives input from javascript to web assembly
 Export is used to return the result from WebAssembly, of executed code which is imported from js. 
 Exports and Imports have them literal meaning:
 Imports: Represents the functions which are given access by JS to run in WebAssembly.
 Exports: Represents the functions which are given access by WASM to run in JS.

## Simple Wasm function
#### Example 1:
```
()
```
```
(module)
```
```
(module (1) (2) )
```
Place this **(1)** in previous code line---> (func "internal function name ($i)" (import "name of import to be used in js" "internal function witout $ sign") (arguments))
```
(module (func "internal function name ($i)" (import "name of import to be used in js" "internal function witout $ sign") (arguments)) (2) )
```
```
(2) ---> (func () i32.const 42 call $i)
```
```
(module (func "internal function name ($i)" (import "name of import to be used in js" "internal function witout $ sign") (arguments)) (func () i32.const 42 call $i) )
```
(module
  (func $i (import "imports" "i") (param i32)) 
  (func (export "e")
    i32.const 42
    call $i)
)

References:
[JS API](https://webassembly.org/getting-started/js-api)