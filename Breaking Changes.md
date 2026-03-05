## `0.1.1+0.1.1` to `0.2.0+0.2.0`

This update notably removes a lot of functions in the `time` library.

### `time`

- The following functions are no longer available:
  - `current_timing_accessor` or `cta`
  - `accessor_zero`
  - `accessor_or_zero`
  - `accessor_add`
  - `accessor_sub`

The goal is to avoid having component developers deal with timer information and accessors.

### Misc.

- Components and libraries tables no longer have their keys as strings, but rather as actual keys.
  - This means you may no longer be able to call `time["live_delta"]()`
