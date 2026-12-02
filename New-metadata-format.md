# New metadata format specification

This document aims to collect everything that is required in order to have proper metadata handling when loading an extern crate.

For now this is not really a "format specification" as we do not know what we really need. But it aims to become such document in the future.


## Past implementation

At the beginning we were dumping the HIR as a string into a document, properly formatted.

### Advantages

- We did not have to de-serialize the metadata information as the dumped information was valid rust code, we could reuse our rust parser.
- Easily readable.
- We may keep some location information as the code is *mostly* in the same place as the original file.

### Drawbacks

- We had to manually inject the macro definitions later.
- We changed to an AST dump because the HIR was missing re-export informations. Although this could have been solved by collecting those and injecting them again later like the macros.

## Current implementation

Right now we're dumping the AST and we get rid of every formatting modifiers.

### Advantages

- We can still leverage our rust parser.
- We're reusing the proc macro infrastructure to dump the AST. Code reuse means this should be easier to maintain and easier to make it correct.
- We no longer have to inject the macros manually, those are already contained within the AST.
- We no longer have that problem with re-exports.

### Drawbacks

- Files are not as easily readable for a human but they can be formatted.
- We lost line location information.
- We keep all information, we only need the type and values accessible from the outside of the crate. Not everything, and even less function body.


# Required bits

- **public** types
    - canonical path
    - source location ?
- **public** values
    - canonical path
    - we don't need body information for functions
    - source location ?
- macros (do we need canonical path ? `macro_use` prelude make their complete path useless but they are still reachable with complete path)