Adding libraries to your components is just a `require` away.

# `background.lua`

The background library allows components to quickly apply background images or colors to any widget of your liking.

First, load the settings factory plugin into your component.
Second, use the `apply` function to apply the background behind any widget.

# `sizing.lua`

The sizing library allows the user to resize and place their component however they wish.  
This allows layouts to be column-shaped, row-shaped, or anything shaped!

First, load the settings factory plugin into your component.
Second, use the `apply` function to apply the sizing for any widget.

# `text.lua`

The text library allows developer components to easily add new text kinds to their components, and at the same time to allow users to modify everything about text.

First, load the settings factory plugin for every type of text you want.
Second, you can use the `write` function to write new text, or the various setting getters available to build text yourself if you prefer to do so.

Note: `write` ignores aligns, since they are optional.

# `time.lua`

The time library handles timing method abstractions, formatting, information getters...

## Formatters

You can use `format` and `format_delta` to transform any number into a time/delta.

## Information

- `current_time`
- `live_delta`
- `live_segment_delta`
- `live_split_time`
- `love_segment_time`
- `sum_of_best`
- `sum_of_worst`
- `possible_time_save`
- `total_possible_time_save`

# `labeled.lua`

The labeled library is responsible for basic information components, reminiscent of LiveSplit's components.

First, load the settings factory plugin into your component.
Second, use the `apply` function to wrap any text into the two text component template.
