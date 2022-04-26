The "API" of Netman consists of 3 parts. Those parts are
- [API](#api) (Redundant I know but :man_shrugging:)
- [Provider](#provider)
- [Shim](#shim)

Each of these 3 pieces have their own specification which is laid out below. For more details on how these parts interact, as well as how Netman as whole works, please checkout the [Dev Guide](https://github.com/miversen33/netman.nvim/wiki/Developer-Guide)

Note, the specification for each function below is laid out in the follow example format
```lua
function_name(param1, param2, paramX)
```
- Version Added:
- Param1
    - Type: Expected Type
    - Details: (Optional)
- Param2
    - Type: Expected Type
    - Details: (Optional)
- ParamX
    - Type: Expected Type
    - Details: (Optional)
- Returns
    - Type: Expected Return Type
    - Details: (Optional)
- Throws
    - Details about potential errors that are thrown in this function
- Notes (Optional)