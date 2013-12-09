Provides CLI functionality and management for the runtime.

 When joola.io is executed, it can be started with arguments, and it is required to parse them and combine
 with the runtime logic. The following module is designed for this purpose. It contains the usage message and a function
 to process the arguments passed (if anything is needed).
 Some arguments made cause the runtime to exit immediately after serving the response, for example --version which will
 cause the runtime to print out the version number and stop execution.


####_message()###
Provides the usage template to return when using --help


**Returns**

*string*,  the usage message

---

####usage()###
Prints to the console the runtime usage instructions.


**Returns**

*string*,  the usage message

---

####process()###
Process the runtime arguments for different flags, for example `--version`.
The function returns a flag to indicate if execution should stop immediately after the function returns.


**Returns**

*bool*,  flag indicating if the runtime should stop execution

---

---

---

**License:** *GPL-3.0+ <http://spdx.org/licenses/GPL-3.0+>. Some rights reserved. See LICENSE, AUTHORS*

