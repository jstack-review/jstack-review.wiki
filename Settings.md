# Settings

Most settings will only take effect after performing a thread dump analysis. The settings are saved in the browser's local storage, so they will be used the next time you use it.

The _reset settings_ will reset all settings to the default value to clearing the stored settings. For this to take effect you need to reload the page.

## Collapsed Stack Frames

When enabled long stack traces will reduced in pattern based group. This will reduce the length of a stack trace when there is a lot of activity within a specific group.

### Minimum Stack Size

The minimum number of entries a stack trace should have before it will try to collapse groups.

### Skip First Frames

Always skip this number of frames before collapsing. Often the first few lines are the most significant code. 

### Group Size

If a group reached this length it will be collapsed, otherwise it will be shown in full. Note that the first, skipped, frames will not be included.

### Patterns

Each line defines a group pattern. These patterns are matched to the start of each line. The patterns are matched in order. The first pattern to match will be used to determine a group.

There is one special wildcard: `*`. This wildcard matches anything up to the next period. What is matched be used to match the following lines.

For example, the pattern `java.util.*.` will match any of the following lines:

1. `java.util.regex.Pattern`
1. `java.util.concurrent.ConcurrentHashMap`
1. `java.util.logging.Logger`

But they are not considered in the same group. Instead the following groups will be identified:

1. `java.util.regex.`
1. `java.util.concurrent.`
1. `java.util.logging.`
