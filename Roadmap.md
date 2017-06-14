# Roadmap

## The Lamdu Development Plan

* Improve and extract the Lamdu GUI framework to its own package

* Create an advanced "choice" widget for the following new features
    * Jump to definition
    * Identifier "holes"

## Searchable help

* Allow opening a search prompt that shows all valid actions with matching documentation/key words

## Identifier holes

Lamdu should allow choosing existing tags to use in:
* Function parameters (whether vars or tags)
* Record field tags
* Case alternative tags
* Sum type injection tags

The UI for all of these AST constructs should allow replacing the identifiers with an existing identifier using a nice choice/completion widget.

## Multiple names

Lamdu internally uses UUIDs for definitions, and currently allows attaching one String name to each UUID.
Instead, we should allow multiple names/documentations to be attached to each UUID, allowing the same code to be presented in multiple languages, for example.

## New type system

We have a working [prototype](https://github.com/Peaker/AlgoWMutable) of a much faster type system engine, that can serve as the basis for further features.

We need to align the APIs with the existing type system exactly - so we can integrate it easily

## Native code generation

Replace the JS compiler with an LLVM-based compiler. For eager, purely functional code no reference cycles are possible, so reference counting can work well.

For mutable/IO code - reference cycles can leak memory - so weak ref support will be added to allow manually breaking such cycles.

## Incremental compilation

Currently Lamdu compiles the entire codebase after every keypress.

Lamdu should cache the type inference, semantic analysis (shadow types) and compilation results of all definitions, so that fast incremental compilation upon changes is possible.

## Searchable code

* We should allow incrementally searching the visible screen for text.

* We should allow searching the entire database for AST patterns

# Collaborative development

We need to build a roadmap and vision for exactly how the structural revision control will work. Currently the snapshot model is used, but we are considering a delta-based alternate model.
