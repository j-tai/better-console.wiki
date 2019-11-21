better-console looks for its configuration in the file `better-console.toml` in the server's root. If it cannot find this file, the default configuration is used.

The configuration is in [TOML](https://github.com/toml-lang/toml).

## Colors

A color is a string with any of the following formats:

* `"FG BG"` - FG and BG are integers from 0 to 255 which specify the foreground and background color to use, respectively. 0 means the default color.
* `"FG BG STY"` - As above, but with a style, which is a string of characters with each character adding a style:

    * `b` makes the text bold.
    * `u` makes the text underlined.
    * `r` makes the text colors reversed.

    For example, `"1 0 bu"` makes the text bold and underlined, with a red foreground and the default background.

## Configuration

Below is a list of configuration fields. If any are missing from your configuration, the default values will be used for those fields. If the configuration is malformed, better-console will not run.

* `trun_left` (string) - the string to display on the left side of the screen if the text got truncated on the left.
* `trun_right` (string) - the string to display on the right side of the screen if the text got truncated on the right.
* `default_status` (string) - the default status text to display at the bottom of the screen.
* `vertical_move` (integer) - how many lines to scroll when the up or down arrow keys are pressed.
* `horizontal_move` (integer) - how many characters to scroll when the left or right arrow keys are pressed.
* `colors` (table) - the color theme.
    * `command` (color) - the color of the command that was run. (Currently unused.)
    * `file_header` (color) - the color of the file header.
    * `time` (color) - the color of the time in a log entry.
    * `info` (color) - the color to use to draw the log level "INFO".
    * `warn` (color) - the color to use to draw the log level "WARN".
    * `error` (color) - the color to use to draw the log level "ERROR".
    * `severe` (color) - the color to use to draw the log level "SEVERE".
    * `fatal` (color) - the color to use to draw the log level "FATAL".
    * `other` (color) - the color to use to draw an unknown log level.
    * `text` (color) - the color of the body of each log entry.
    * `truncate` (color) - the color of the truncation indicators (`trun_left` and `trun_right` above).
    * `prompt` (color) - the color of the command prompt.
    * `status` (color) - the color of the status text at the bottom.