# Settings

## Collapsed Stack Frames

When enabled long stack traces will reduced in pattern based group. This will reduce the length of a stack trace when there is a lot of activity within a specific group.

### Minimum Stack Size

The minimum number of entries a stack trace should have before it will try to collapse groups.

### Skip First Frames

Always skip this number of frames before collapsing. Often the first few lines are the most significant code. 

### Group Size

If a group reached this length it will be collapsed, otherwise it will be shown in full. Note that the first, skipped, frames will not be included.

### Patterns

Each line defines a group pattern. 