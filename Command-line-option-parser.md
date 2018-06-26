**Module:** `FSharp.CommandLine.Options`

**Source:** [src/options.fs](https://github.com/cannorin/FSharp.CommandLine/blob/master/src/options.fs)

----

`FSharp.CommandLine.Options` provides a declarative and highly reusable command line option parser.

Capable of inputs like `-f a.txt`, `--file=a.txt`, `-Wall`, `--flag+`, and `/dosstyle`. Also treats `--` ("bare double dash") correctly.

Can be either used

1) with `parse: CommandOption<'a> -> string list -> ('a option * string list)` function.

2) with `| OptionParse <option> <result_deconstructor>` active pattern.

3) inside [`command {}` computation expression](https://github.com/cannorin/FSharp.CommandLine/wiki/Commands).

> You should *not* create your own `--help` option; this library handles them by itself.

## Types and Modules

* `type CommandOption<'a>` ... represents command options.

* `module CommandOption`
    - `val getRemainingOptions: (argv:string list) -> (found_options:string list)` ... finds occurrences of options.
    - `val parse: (opt: CommandOption<'a>) -> (argv: string list) -> (result:'a option * remaining_args:string list)`
    - `val parseMany: (opt: CommandOption<'a>) -> (argv: string list) -> (results:option list * remaining_args:string list)` ... parses all the occurrences of specified option.

## Extensions in other modules

* `module FSharp.CommandLine.Commands.CommandOption` ... See [Option augmentation](https://github.com/cannorin/FSharp.CommandLine/wiki/Option-augmentation).


## Computation Expression Syntax

`commandOption` can be used to define an option which takes an argument.

```fsharp
commandOption {
  names ["t"; "txt"] // no hyphens or slashes, please!
  description "Speficy text file."
  takes (format("%s").withNames["file"])
  suggests (fun _ -> [ CommandSuggestion.Files (Some "*.txt") ])
}
```

`commandFlag` can also be used to define a flag.

```fsharp
commandFlag {
  names ["f"; "force"]
  description "Use the --force, Luke!"
  style SingleHyphenStyle.SingleLong
}
```

Here are few notes about several operators.

### `defaultValue` operator

Specifies the value to use when the option is given without argument (e.g. used like a flag). 

Can only be used inside `commandOption {}`.

**Example:**

```fsharp
let backupOption =
  commandOption {
    names ["b"]
    description "Copy the original file to <file>."
    takes (format("%s").map(fun file _ -> file))
    defaultValue (fun s -> sprintf "%s.bak" s)
  }
```

### `takes` operator

```fsharp
takes (<parser>[<modifier>])
```

**Source:** [src/optionValues.fs](https://github.com/cannorin/FSharp.CommandLine/blob/master/src/optionValues.fs)

Specifies how to handle the argument. Can only be used inside `commandOption {}`.

Consists on two parts: the parser and the modifier.

#### Parsers

Specify how to parse the argument - the input string.

1. `format` parser

Uses [type-safe scanf format](https://github.com/cannorin/FSharp.CommandLine/wiki/Type-safe-Scanf).

The types of captured variables will be inferred from the format string.

2. `regex` parser

Uses .NET regex. Very similar to [the famous regex active pattern](http://www.fssnip.net/29/title/Regular-expression-active-pattern).

Captures variables as `string list`; no type inference here.

#### Modifiers

Constructs an another type of object from the captured variables, and/or name the captures for `--help`.

* `.map(fun .. -> ..)` modifier

An obvious function to create higher constructs.

The names of arguments are important here and will be respected when shown in `--help`; you don't have to use the `.withNames` modifier alongside this.

* `.withNames[..]` / `|> withNames[..]` modifier

A function to specify the names of the captures, used especially when `.map` is not needed but you want to make `--help` look better.

Comparison:

```fsharp
takes (format("%s:%i"))
//   -f, --file=<STRING_VALUE>:<INT_VALUE>
takes (format("%s:%i").withNames ["filename"; "index"]) 
//   -f, --file=<filename>:<index>
```

* `.asConst(..)` / `|> asConst ..` modifier

When there are no captures, you can use this to avoid writing `.map(fun _ -> ..)`.

**Examples:**

```fsharp
let fileOption =
  commandOption {
    names ["f"; "file"]
    description "Name of a file to use (Default index: 0)"
    takes (format("%s:%i").withNames ["filename"; "index"])
    takes (format("%s").map (fun filename -> (filename, 0)))
    suggests (fun _ -> [CommandSuggestion.Files None])
  }

type Verbosity = Quiet | Normal | Full | Custom of int

let verbosityOption =
  commandOption {
    names ["v"; "verbosity"]
    description "Display this amount of information in the log."
    takes (regex @"q(uiet)?$" |> asConst Quiet)
    takes (format "n" |> asConst Quiet)
    takes (format "normal" |> asConst Quiet)
    takes (regex @"f(ull)?$" |> asConst Full)
    takes (format("custom:%i").map (fun level -> Custom level))
    takes (format("c:%i").map (fun level -> Custom level))
  }
```

### `suggests` operator

Specifies the shell suggestions it generates. Can only be used inside `commandOption {}`.

See [Suggestion Generation System](https://github.com/cannorin/FSharp.CommandLine/wiki/Suggestion-Generation-System).

### `style` operator

Specifies how to handle inputs like `-abcd`.

* `SingleHyphenStyle.SingleLong`  ... treat ```-abcd``` as ```--abcd```.
* `SingleHyphenStyle.SingleShort` ... treat ```-abcd``` as ```-a bcd```.
* `SingleHyphenStyle.MergedShort` ... treat ```-abcd``` as ```-a -b -c -d```.

When not specified, `MergedShort` will be used (it's [the UNIX tradition](https://docs.python.org/2/library/optparse.html#background)).

If you want to be like gcc (`-Wall`), `SingleLong` is what you want.

## Short-hand definition

You can also use these methods to define new options/flags with fewer keystrokes:

* `Command.option(_names, _format, ?_descr, ?defVal, ?_style)`

* `Command.flag(_names, ?_descr, ?_style)`