## This wiki page is deprecated. Please check [this tutorial](https://mockoon.com/tutorial/define-response-headers/) on the official website.

---

## Setting the Content-Type

Starting with v1.0.0 `Content-Type` definition is now a manual process in the **Headers** tab.  
The body editor (formatter and linter) will be automatically set to the correct mode depending on the `Content-Type` header.

## File serving

When serving a file the `Content-Type` (mime type) will be automatically detected and sent in the response unless you set it explicitely in the **Headers** tab.
