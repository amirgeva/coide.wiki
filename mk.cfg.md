The make configuration contains meta information that indicates to the makefile generation routine what settings to apply to projects.  The information is inherited, so placing a file in a directory overrides settings in parent directories and apply to all child directories, unless overridden again.

The file is organized as a properties file, containing one setting per line, with a `NAME=VALUE` syntax.

The variables are defined according to the [[build settings configuration|Build Settings]], which also defines the appropriate build settings dialog in the IDE.

