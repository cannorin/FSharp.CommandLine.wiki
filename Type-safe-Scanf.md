**Module:** `FSharp.CommandLine.Scanf`

**Source:** [src/scanf.fs](https://github.com/cannorin/FSharp.CommandLine/blob/master/src/scanf.fs)

----

`FSharp.CommandLine.Scanf` provides several functions to parse string into typed objects typesafely.

```fsharp
let (idNum, name, isDead) = scanf "#%d: %s (dead:%b)"
// input: "#1991: James Brown (dead:true)"
// val name : string = "James Brown"
// val idNum : int = 1991
// val isDead : bool = true
```

## functions

* `scanf: PrintfFormat<..> -> 'a`
* `tryScanf: PrintfFormat<..> -> Result<'a, exn>` ... reads from console

* `sscanf: PrintfFormat<..> -> string -> 'a`
* `trySscanf: PrintfFormat<..> -> string -> Result<'a, exn>` ... parses string value

* `kscanf: PrintfFormat<..> -> ('a -> 'b) -> string -> 'b`
* `tryKscanf: PrintfFormat<..> -> ('a -> 'b) -> string -> Result<'b, exn>` ... continuation

## active pattern

```fsharp
function
  | Sscanf "%i-%b" (num, flag) -> ...
```