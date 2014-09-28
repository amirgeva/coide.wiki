In the interest of simplicity and to facilitate easier implementation of advanced functions,
the IDE dictates a semi-rigid structure for organization of files.

The core working environment unit is the Workspace.  The Workspace is a tree of folders, mentioned by its root, which has the following assumed sub-directories:
* include   - Global includes.  This directory will be added to the include path of all projects in the workspace
* src       - Sources tree.  This can (and should) contain sub-directories organizing projects into libraries and applications.

The IDE also creates and maintains the following folders:
* intr      - Intermediate files, such as .o files
* out       - Output files, such as libraries and executables of workspace projects


