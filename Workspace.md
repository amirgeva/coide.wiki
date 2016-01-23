In the interest of simplicity and to facilitate easier implementation of advanced functions,
the IDE dictates a semi-rigid structure for organization of files.

The core working environment unit is the Workspace.  The Workspace is a tree of folders, mentioned by its root, which has the following assumed sub-directories:
* include   - Global includes.  This directory will be added to the include path of all projects in the workspace
* src       - Sources tree.  This can (and should) contain sub-directories organizing projects into libraries and applications.

The IDE also creates and maintains the following folders:
* intr      - Intermediate files, such as .o files
* out       - Output files, such as libraries and executables of workspace projects

Each directory in the _src_ sub-tree is considered to be a project if it contains source files (*.cpp).  Note that currently all source files must reside in the project directory.
Each such project has an optional control file called:  `mk.cfg`

This is a properties file, making its structure look like a collection of   `NAME=VALUE` lines.
For more information (link to future wiki page).

If a [[mk.cfg|mk.cfg]] doesn't exist, or if it does not specify a `TYPE` variable, the project is assumed to be a library, unless at least one source file has the `main` function, in which case it would be generated as an application.
