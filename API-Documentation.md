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
    - Details: `core_providers` is an optional array that can be provided on API initialization. If not provided, this will default to [`netman.providers`](https://github.com/miversen33/netman.nvim/blob/main/lua/netman/providers/init.lua)
- Returns: nil
- Throws
    - Errors thrown by `load_provider` will be thrown from this as well
- Notes
    - Init is called **automatically** on import of `netman.api` and has a lock in place to prevent side effects of multiple imports of `api`. 
    - **This function _does not_ need to be called when importing `netman.api`**

```lua
function dump_info(output_path)
```
- Version Added: 0.1
- output_path
    - Type: [String](http://www.lua.org/pil/2.4.html)
    - Details: `output_path` is optional and defaults to `$HOME/*random string*` where `*random string*` is a randomly generated 10 character string
- Returns: nil
- Throws: nil
- Notes
    - `dump_info` can be called via the `:Nmlogs` vim command and will do the following 2 things
        - Dump session related logs into the file created at `output_path` (Note: if a file exists in `output_path`, it will be **overwritten** with the dump)
        - Open this file in a new `NetmanLogs` filetype buffer for viewing

```lua
function unload(buffer_index)
```
- Version Added: 0.1
- buffer_index
    - Type: [Integer](https://www.lua.org/pil/2.3.html)
    - Details: `buffer_index` is the index of the buffer to be unloaded from `netman.api`'s current state.
- Returns: nil
- Throws: nil
- Notes
    - This will be called automatically when a `Netman` managed buffer is closed by vim (due to the an autocommand that is registered to [`BufUnload`](https://neovim.io/doc/user/autocmd.html#BufUnload) for the specific protocol that the buffer was opened with)
    - Unload will cleanup the local file used for a remote file pull if the provider performed a remote file pull
    - Unload will call `close_connection` on the associated provider if the provider implemented `close_connection`
    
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