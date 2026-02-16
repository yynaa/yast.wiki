# Default Libraries

Adding libraries to your components is just a `require` away.

## `background.lua`

The background library allows components to quickly apply background images or colors to any widget of your liking.

First, load the settings factory plugin into your component.
Second, use the `apply` function to apply the background behind any widget.

## `sizing.lua`

The sizing library allows the user to resize and place their component however they wish.  
This allows layouts to be column-shaped, row-shaped, or anything shaped!

First, load the settings factory plugin into your component.
Second, use the `apply` function to apply the sizing for any widget.

## `text.lua`

The text library allows developer components to easily add new text kinds to their components, and at the same time to allow users to modify everything about text.

First, load the settings factory plugin for every type of text you want.
Second, you can use the `write` function to write new text, or the various setting getters available to build text yourself if you prefer to do so.

Note: `write` ignores aligns, since they are optional.

## `time.lua`

The time library handles timing method abstractions, formatting, information getters...

### Formatters

You can use `format` and `format_delta` to transform any number into a time/delta.

### Timing method abstractions

Accessors hold the real time and the game time. This library gives a few functions to quickly work with accessors:
- `current_timing_accessor` / `cta` outputs the time depending of the current timing method
- `accessor_zero` creates a zeroed accessor
- `accessor_or_zero` allows nullable accessors to have a default, which is zero
- `accessor_add` adds two accessors
- `accessor_sub` subs two accessors

### Information

- `live_delta` returns the live delta; it's really simple isn't it

## `labeled.lua`

The labeled library is responsible for basic information components, reminiscent of LiveSplit's components.

First, load the settings factory plugin into your component.
Second, use the `apply` function to wrap any text into the two text component template.
