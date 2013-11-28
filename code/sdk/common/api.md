joola.io/lib/sdk/common/api
===========================
Provides the SDK with a centralized management for consuming data from a joola.io
node. All API calls are routed through this interface.


fetch(endpoint, objOptions, callback)
-------------------------------------
Consumes an API endpoint based on options passed.


**Parameters**

**endpoint**:  *string*,  the endpoint to consume

**objOptions**:  *object*,  options for the actual endpoint parameters

**callback**:  *function*,  called when the result arrives/error

getJSON(options, objOptions, callback)
--------------------------------------
The actual worker for getting a json object from the API service based on the options passed.


**Parameters**

**options**:  *object*,  options relating to the connection and endpoint

**objOptions**:  *object*,  options for the actual endpoint parameters

**callback**:  *function*,  called when the result arrives/error

---

**License:** *GPL-3.0+ <http://spdx.org/licenses/GPL-3.0+>. Some rights reserved. See LICENSE, AUTHORS*

