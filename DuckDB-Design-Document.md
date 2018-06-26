This is the DuckDB design document. DuckDB consists of the following major components:

1. API
2. Parser
3. Planner
4. Optimizer
5. Execution
6. Storage

Below, ideas for individual components are described.

## API
* C/C++ API, similar to https://github.com/hannesmuehleisen/MonetDBLite-C/blob/master/src/embedded/embedded.h
* Allows bulk access to values to support analytics tools (R/NumPy)
* Allows multiple databases instances in same process

## Parser
* Tokenizes query into strings (which may be quoted), then dispatches code that consumes tokens.
* Extensible through registrations of new tokens and code that consumes them.
* Input: Query
* Output: Parse tree (token-specific nodes, e.g. where node containing an expression)

## Planner
* Transform parse tree into basic, stupid, runnable plan. Pluggable so it can handle the new tokens from parser plugins.
* Knows database schema so it can select columns and validate etc.
* Input: Parse tree
* Output: Binary tree with operators (scan, project, join etc.). 


