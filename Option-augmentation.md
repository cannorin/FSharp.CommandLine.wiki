**Module:** `FSharp.CommandLine.Commands`

**Source:** [src/commands.fs](https://github.com/cannorin/FSharp.CommandLine/blob/master/src/commands.fs)

----

When you [use command options within `command {}` computation expression](https://github.com/cannorin/FSharp.CommandLine/wiki/Commands), you may want to 

* restrict the number of occurrences to be only one
* allow multiple occurrences and treat the result as a `'a list`, not `'a option` 
* assign a default value to the bound variable, if missing

All of the above can be achieved by option augmentation.

### `interface ICommandOption<'a>`

When bound with `opt .. in ..` operator it assigns a value of type `'a`.

Note that `CommandOption<'b>` implements `ICommandOption<'a option>`, since it assigns an optional value when bound with that operator.

### `type AugmentedCommandOption<'a, 'b>`

Represents the 'augmented' command options that preserve specs of the original option but modify the parser's behaviour.

When bound with `opt .. in ..` operator it assigns a value of type `'b`, because it implements `ICommandOption<'b>`.

### `module CommandOption`

Extends the `CommandOption` module from `FSharp.CommandLine.Options`.

* `val map: (f: 'a -> 'b) -> (c: ICommandOption<'a>) -> AugmentedCommandOption<'a, 'b>` ... map the parsed result.

* `val zeroOrMore (co: ICommandOption<'a option>) -> AugmentedCommandOption<'a option, 'a list>` ... apply parser until no matches found, and return the result as a list.

* `val zeroOrExactlyOne (co: ICommandOption<'a option>) -> AugmentedCommandOption<'a list, 'a option>` ... apply parser once and immediately fail if there are one or more occurrences left.

* `val whenMissingUse: (v: 'a) -> (co: ICommandOption<'a option>) -> AugmentedCommandOption<'a option, 'a>` ... return a specified default value if there are no occurrences.

### Example

```fsharp
let forceOption descr =
  commandFlag {
    names ["f"; "force"]
    description descr
  }
// val forceOption: ICommandOption<bool option>

let mainCommand =
  command {
    opt force1 in forceOption // val force1: bool option
    opt force2 in forceOption |> CommandOption.zeroOrExactlyOne
                              |> CommandOption.whenMissingUse false
                              // val force2: bool
    if force2 then
      ..
    else
      ..
  }

let forceOption2 descr =
  commandFlag {
    names ["f"; "force"]
    description descr
  } |> CommandOption.zeroOrExactlyOne
    |> CommandOption.whenMissingUse false
// val forceOption: ICommandOption<bool>
```