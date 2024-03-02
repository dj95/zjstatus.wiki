Configuration can be performed in the layout file, when importing the plugin. Here's a short example.

```javascript
layout {
    default_tab_template {
        children
        pane size=1 borderless=true {
            plugin location="https://github.com/dj95/zjstatus/releases/latest/download/zjstatus.wasm" {
                format_left   "{mode} #[fg=#89B4FA,bold]{session}"
                format_center "{tabs}"
                format_right  "{command_git_branch} {datetime}"
                format_space  ""

                border_enabled  "false"
                border_char     "─"
                border_format   "#[fg=#6C7086]{char}"
                border_position "top"

                hide_frame_for_single_pane "true"

                mode_normal  "#[bg=blue] "
                mode_tmux    "#[bg=#ffc387] "

                tab_normal   "#[fg=#6C7086] {name} "
                tab_active   "#[fg=#9399B2,bold,italic] {name} "

                command_git_branch_command     "git rev-parse --abbrev-ref HEAD"
                command_git_branch_format      "#[fg=blue] {stdout} "
                command_git_branch_interval    "10"
                command_git_branch_rendermode  "static"

                datetime        "#[fg=#6C7086,bold] {format} "
                datetime_format "%A, %d %b %Y %H:%M"
                datetime_timezone "Europe/Berlin"
            }
        }
    }
}
```

In order to start using zjstatus you need to specify the widgets you'd like to use under the `format_left` and/or `format_center` and/or `format_right`
configuration. Formatting can be done with `#[..]`, while widgets and properties are surrounded by `{..}`.
The blank space between the left and the right part can be colored with `format_space`.

## 🔧 General configuration

This section describes some general configuration for zjstatus.

### Hide pane frames for tabs single panes

The option `hide_frame_for_single_pane` will toggle the pane frames depending on how many panes (not plugin panes) are shown.
This will effectively hide the frame border, when only one pane, like an editor, is shown. Pane frames are toggled as soon
as there is another pane created.

### Border for the bar

When hiding the pane frames, zjstatus might blend in too well with the background and opened panes since zellij won't draw
the border for non-selectable plugins. Therefore zjstatus provides its own border, that can be activated and customized.
Most important, the pane height for the plugin **must be set to 2**. Otherwise zjstatus won't be able to draw it. For top
bar configurations the position of the border is also implemented.

```javascript
border_enabled  "true"           // "true" | "false" for activating the bar
border_char     "─"              // character used for drawing the bar
border_format   "#[fg=#6C7086]"  // format specifier for theming
border_position "top"            // "top" | "bottom" for the border position relative to the bar
```

## Formatting and theming

Text and modules can be themed with directives in `#[]`. These directives tell zjstatus to print the following
text in the specified format. It will reset the format on any new directives or after rendering a widget.
Options can be combined with a `,`, when they occur in the same bracket.

Possible formatting options are:

| name   | value                     | example       | description      |
|--------|---------------------------|---------------|------------------|
| fg     | hex or ansi color or name | `#[fg=#ffffff]` | foreground color |
| bg     | hex or ansi color or name | `#[bg=#ffffff]` | background color |
| bold   | none                      | `#[bold]`       | bold text        |
| italic | none                      | `#[italic]`     | italic text      |

Colors can be specified either by giving the hexadecimal rgb value or the ansi color (0..255). To simplify the specification
by ansi color codes, the color name can also be used. They refer to the configured color in the terminal.
