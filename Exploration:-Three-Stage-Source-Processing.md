This is a proposal to divide processing into three distinct stages, each made distinct by the representation of the source code that it handles. This proposal is intended to make source transformations simpler and to decrease the complexity of the overall transformation process.

**Update:** A flavor of this proposal has been merged into the main codebase. BType now uses two tiers of source nodes (rather than the three defined here).


## Overview

Source code is read, and is converted to AST nodes. AST nodes are transformed into HLIR. HLIR is transformed into MIR.

- AST nodes have a 1:1 correspondence with syntax. AST nodes can (and will someday) be transformed back to raw source code.
- HLIR (High-Level Intermediate Representation) is a superset of AST nodes (using its own set of data structures) that includes functional concepts, like fetching a reference to a function. This cannot be transformed back to source code, but it allows metadata like type information to be captured and checked.
- MIR (Minimal Intermediate Representation) is a subset of HLIR nodes (using its own set of data structures) that restricts functionality to a set of logical primitives. This representation could be directly translated to any target type.
