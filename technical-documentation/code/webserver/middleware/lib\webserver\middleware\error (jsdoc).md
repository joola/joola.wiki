<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\webserver\middleware\error**

Error management middleware for Express/Connect.

 Catches processing issues raised by the HTTP server (Express/Connect) and handles them nicely.



####error_400(req, res, next)###
404 middleware. Catches errors of missing pages/resources and renders a pretty 404 page to the requestor.

The function calls on completion an optional `next` with:
- `err` if occured, an error object, else null.


---

####error_500(err, req, res, next)###
500 middleware. Catches exceptions and errors raised as the result of processing and shows a pretty 500 page.

The function calls on completion an optional `next` with:
- `err` if occured, an error object, else null.


---

