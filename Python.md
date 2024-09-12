Right off the bat, when you create a python so it will generate these 2 functions.
node = hou.pwd()            # Get the Python SOP node itself
geo = node.geometry()        # Access the geometry of the node

The first allows you to look at the python sop itself, where as the second allows you to retrieve the geometry data associated with the python SOP node.

# Modules to import

**import os** Part of the standard python library allowing access to functions that interact with the operating system. Such as, file paths, creating, deleting or moving files, checking if files or directories exist.

**import re** Part of the standard python library that allows the ability to work with regular expressions, which allow you to search, match and manipulate strings

**import hou** Houdini's python API, this module provides function and classes to control and manipulate almost everything inside of Houdini

# Regex
If you need to include backslashes in a string, you need to either escape the backsplash by adding an addition on, so "//test" would read as "/test", or treat the string as raw by using r" before the string r"/test". Important to understand the difference between raw and regular strings as regular strings will interpret escape sequences. 


