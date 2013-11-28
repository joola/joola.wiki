joola.io/lib/common/cli
=======================
**Overview:** Provides CLI functionality and management for the runtime.

_message()
----------
Provides the usage template to return when using --help


**Returns**

*string*,  the usage message

usage()
-------
Prints to the console the runtime usage instructions.


**Returns**

*string*,  the usage message

process()
---------
Process the runtime arguments for different flags, for example `--version`.
The function returns a flag to indicate if execution should stop immediately after the function returns.


**Returns**

*bool*,  flag indicating if the runtime should stop execution

---

**License:** *GPL-3.0+ <http://spdx.org/licenses/GPL-3.0+>. Some rights reserved. See LICENSE, AUTHORS*

