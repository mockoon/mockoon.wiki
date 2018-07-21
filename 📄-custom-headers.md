`Content-Type` definition (since v1.0.0) is now a manual process in the **Headers** tab.  
The body text area formatter and linter will be automatically set to the correct type depending on the `Content-Type` header.

When serving a file the `Content-Type` will be automatically sent in the response with the detected mime type unless you set it in the **Headers** tab.
