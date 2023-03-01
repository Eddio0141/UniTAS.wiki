API for the extra methods availiable in the TAS movie scripts

# Invoking
If the method is contained in a category, the method exists in that namespace

## Example
- Category is in `concurrent` and the method you want is `register`
  - You invoke it by doing `concurrent.register`
  - You can also do `concurrent:register` as lua allows that


# Aliases
All aliases to something, usually alias method for another method

- `coroutine.yield()`
  - `adv()`

# Extra methods
## Concurrent
Contains methods used to register / unregister a concurrent method

### `register(method, pre_update, arg0, arg1, arg2, ...) -> register_uid`
Registers a method to concurrently run along with the main script coroutine
- method
  - The method to be ran
- pre_update
  - Boolean on running before the execution of the main script coroutine, or after
- arg0 - **OVERLOAD**
  - Default argument to pass to the method
  - Overload so you don't have to put anything in if no arguments are present
  - If you don't match the number of arguments as same as the function signature, it will throw an exception on most occasions
---
- Return
  - A unique identifier object to distinguish a registered concurrent method

### `unregister(register_uid)`
- Unregisters a concurrently running method
- NOTE: If the `pre_update` flag is set for a method, it will run for that frame if you try unregistering from the main coroutine

---

- register_uid
  - The unique identifier object that was returned from `register`