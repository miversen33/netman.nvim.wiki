The "API" of Netman consists of 3 parts. Those parts are
- [API](#api) (Redundant I know but :man_shrugging:)
- [Provider](#provider)
- [Shim](#shim)

Each of these 3 pieces have their own specification which is laid out below. For more details on how these parts interact, as well as how Netman as whole works, please checkout the [Dev Guide](https://github.com/miversen33/netman.nvim/wiki/Developer-Guide)

## What to expect from this documentation
Each of the above parts will have their "public facing" items documented here. "Private" functions/variables will _not_ be documented in this documentation as they are _not_ meant to be used.

Private functions/variables will usually have a `_` leading them (so for example, `_my_private_variable` or `_my_private_function`).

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

# API
```lua
function init(core_providers)
```
- Version Added: 0.1
- core_providers
    - Type: [Array](https://www.lua.org/pil/11.1.html)
    - Details: Core providers is an optional array that can be provided on API initialization. If not provided, this will default to [`netman.providers`](https://github.com/miversen33/netman.nvim/blob/main/lua/netman/providers/init.lua)
- Returns
    - Init returns nothing (nil)
- Throws
    - Errors thrown by `load_provider` will be thrown from this as well
- Notes
    - Init is called **automatically** on import of `netman.api` and has a lock in place to prevent side effects of multiple imports of `api`. 
    - **This function _does not_ need to be called when importing `netman.api`**

```lua
function dump_info(output_path)
```

```lua
function unload(buffer_index)
```

```lua
function load_provider(provider_path)
```

```lua
function load_explorer(explorer_path, force)
```

```lua
function read(buffer_index, path)
```

```lua
function delete(delete_path)
```

```lua
function write(buffer_index, write_path)
```

```lua
version
```