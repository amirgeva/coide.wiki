Build settings uses a configurable script that allows changing the build setting dialog and makefile generation.
The script   [build_settings_cfg.py](../blob/master/build_settings_cfg.py)   contains a dictionary of tabs, where each tab contains a list of settings.
Each setting is always a tuple, where the first two members are 'name' and 'title'

The third member can be either:

1.  A string containing pipe delimited pull-down options
2.  'CB' for a check-box, followed by a boolean member for the default, and the flag that is used if true
3.  'STR' for a single-line string value, followed by the string default
4.  'EDIT' for a multi-line string value, followed by the string default

